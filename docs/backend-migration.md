# Backend migration guide

> [!NOTE]
> Superseded by [backend-design.md](./backend-design.md): Aule's backend will be a new service on PoliNetwork's infrastructure instead of this Cloudflare setup. Kept for reference until that design is approved.

How to give this site its own backend, using the code ported from [PoliAule](https://github.com/SummaCristian/PoliAule), and stop depending on PoliAule's API.

**Where things stand.** Only the frontend is live. It reads everything from `api.poliaule.com`, which PoliAule runs. This repository also contains a copy of PoliAule's backend (`workers/`, `scripts/` and the `fetch-*.yml` workflows), but it has never been deployed and still has PoliAule's hostnames and IDs in it. Its scheduled workflows run and fail, because the repository has no Cloudflare credentials.

**The plan:**

1. Change the backend's configuration in the code ([step 2](#2-change-the-backend-code)).
2. Create the Cloudflare resources and secrets, deploy, and fill the bucket (steps 3 to 9). Users see no change.
3. Check the new API against the old one ([step 10](#10-check-the-backend)).
4. Point the frontend at it ([step 11](#11-switch-the-frontend)).

There's no data to copy from PoliAule. Everything is fetched again from PoliMi, except the list of rooms, which is in this repository.

## Values you need to choose or find

The guide uses these placeholders throughout:

| Placeholder    | What it is                                                                                                             |
| -------------- | ---------------------------------------------------------------------------------------------------------------------- |
| `<API_HOST>`   | Hostname of the API, without `https://`. Your choice, but it must be in a DNS zone on PoliNetwork's Cloudflare account |
| `<ACCOUNT_ID>` | PoliNetwork's Cloudflare account ID                                                                                    |
| `<ZONE_ID>`    | ID of the zone that contains `<API_HOST>`, from its Overview page in the Cloudflare dashboard                          |

None of them is a secret. The commands read them from environment variables, so set them once, and again in every new terminal:

```bash
export API_HOST="<API_HOST>" ACCOUNT_ID="<ACCOUNT_ID>" ZONE_ID="<ZONE_ID>"
```

The bucket and the Workers are called `aule-*` here instead of PoliAule's `poliaule-*`. Those names are internal and never reach users. If you prefer others, change them everywhere in this guide.

## What the code expects

If you set the backend up as below, the Workers' code and the scripts run as they are; only configuration changes.

| Piece       | Name                            | Where                        | Job                                  |
| ----------- | ------------------------------- | ---------------------------- | ------------------------------------ |
| R2 bucket   | `aule-data`                     | Cloudflare                   | All the data                         |
| API Worker  | `aule-api`                      | `<API_HOST>`                 | Serves the bucket                    |
| Cron Worker | `aule-cron`                     | `workers.dev`                | Starts the occupancy fetch on GitHub |
| 4 workflows | `.github/workflows/fetch-*.yml` | GitHub Actions               | Scrape PoliMi, upload to R2          |
| Frontend    |                                 | GitHub Pages, already online | The site                             |

The data moves in one direction: a workflow scrapes PoliMi and writes files to R2, the API Worker serves those files, and the frontend reads them. The API has no logic of its own beyond caching.

| Route                                                | R2 object                                            | Written by                                                |
| ---------------------------------------------------- | ---------------------------------------------------- | --------------------------------------------------------- |
| `/v1/classrooms`                                     | `classrooms.json`                                    | You, by hand ([step 4](#4-upload-classroomsjson))         |
| `/v1/occupations`                                    | `occupancy/list.json`                                | `fetch-occupancy.yml`, hourly, started by the cron Worker |
| `/v1/occupations/YYYY-MM-DD`                         | `occupancy/occupation_YYYYMMDD.json`                 | Same                                                      |
| `/v1/opening-hours`                                  | `opening-hours.json`                                 | `fetch-opening-hours.yml`, weekly                         |
| `/v1/graduation-sessions`                            | `graduation-sessions.json`                           | `fetch-graduation-sessions.yml`, monthly                  |
| `/v1/photos/<room id>`, `/v1/photos/<room id>/thumb` | `photos/<room id>.jpg`, `photos/<room id>_thumb.jpg` | `fetch-photos.yml`, monthly                               |

The workflows also keep their own state in the bucket: run logs under `logs/`, and `photos/manifest.json`.

- **You don't need S3 access keys.** The Workers read R2 through a binding called `DATA_BUCKET`, and the workflows write with `wrangler` and a Cloudflare API token.
- **Nothing deploys the Workers automatically.** You run `pnpm run deploy` by hand. Always include the `run`: `pnpm deploy` is a different, built-in pnpm command.

PoliAule's [architecture.md](./upstream/architecture.md) and [api.md](./upstream/api.md) describe the pipeline and the response formats in more detail. Their hostnames and names are PoliAule's, and so is the beta environment they mention: Aule doesn't have one.

## Secrets

You set these during steps 6, 7 and 9:

| Name                                     | Lives in              | Required | What it is                                                               |
| ---------------------------------------- | --------------------- | -------- | ------------------------------------------------------------------------ |
| `CLOUDFLARE_API_TOKEN`                   | GitHub Actions secret | Yes      | Writes to R2 and purges the cache                                        |
| `CLOUDFLARE_ACCOUNT_ID`                  | GitHub Actions secret | Yes      | Same value as `<ACCOUNT_ID>`                                             |
| `TELEGRAM_BOT_TOKEN`                     | GitHub Actions secret | No       | Bot that sends the alerts                                                |
| `TELEGRAM_CHAT_ID`                       | GitHub Actions secret | No       | Chat that receives them                                                  |
| `GITHUB_TOKEN`                           | Cron Worker secret    | Yes      | Fine-grained GitHub token that can start workflows                       |
| `TRIGGER_SECRET`                         | Cron Worker secret    | No       | Password for starting a fetch over HTTP                                  |
| `TELEGRAM_BOT_TOKEN`, `TELEGRAM_CHAT_ID` | Cron Worker secrets   | No       | Same values as on GitHub; alert when the Worker can't start the workflow |

The API Worker and the frontend have none.

## 1. Before you start

You need:

- Access to PoliNetwork's Cloudflare account, with permission to manage Workers, R2 and DNS.
- R2 enabled on that account: dashboard → **R2** → complete the checkout. It's a subscription even if you stay in the free tier (10 GB of storage, 1 million writes and 10 million reads a month).
- Write access to this GitHub repository, and membership of the PoliNetworkOrg organization.
- Node 22.18 or newer, pnpm, `jq`, `perl`, and the GitHub CLI (`gh`) signed in with `gh auth login`.
- An up-to-date `main`. If it doesn't contain `scripts/r2-put.sh`, it's missing fixes from PoliAule that the backend needs to be as reliable as theirs.

Workers' free plan allows 5 cron triggers and 100,000 requests a day, **shared by every Worker in the account**. This uses 2 cron triggers. Each page load makes about 11 requests plus one per room photo not already in the browser's cache, and answers from Cloudflare's cache count too. If that gets close to the limit, move the account to the paid plan.

Install the dependencies, from the repository root:

```bash
pnpm install --frozen-lockfile && pnpm --dir workers/api install --frozen-lockfile && pnpm --dir workers/cron install --frozen-lockfile
```

Sign in to Cloudflare, then check that PoliNetwork's account is listed with the ID you noted:

```bash
pnpm --dir workers/api exec wrangler login
```

```bash
pnpm --dir workers/api exec wrangler whoami
```

## 2. Change the backend code

Do this on a new branch. The edits are listed by file first, then as commands that make all of them.

**Don't deploy before making them.** With the original names, a deploy from an account that can also reach PoliAule's would overwrite its live Workers.

### Required edits

**`workers/api/wrangler.toml`**: the hostname, the names, and the account to deploy to.

```diff
-name = "poliaule-api"
+name = "aule-api"
 main = "src/index.ts"
 compatibility_date = "2026-08-01"
-routes = [{ pattern = "api.poliaule.com", custom_domain = true }]
+account_id = "<ACCOUNT_ID>"
+routes = [{ pattern = "<API_HOST>", custom_domain = true }]

 [[r2_buckets]]
 binding = "DATA_BUCKET"
-bucket_name = "poliaule-data"
+bucket_name = "aule-data"
```

Keep the binding name `DATA_BUCKET`: the code uses it. `account_id` isn't strictly needed, but it stops `wrangler` from deploying to another account you have access to.

**`workers/cron/wrangler.toml`**: the name and the account. The `[vars]` already point to `PoliNetworkOrg/aule` and `main`.

```diff
-name = "poliaule-cron"
+name = "aule-cron"
 main = "src/index.ts"
 compatibility_date = "2026-08-01"
+account_id = "<ACCOUNT_ID>"
```

**All four `.github/workflows/fetch-*.yml`**: each uploads to the bucket, then asks Cloudflare to drop the old copies from its cache. Replace every occurrence of:

| Find                               | Replace with | Used for                      |
| ---------------------------------- | ------------ | ----------------------------- |
| `poliaule-data`                    | `aule-data`  | R2 downloads and uploads      |
| `api.poliaule.com`                 | `<API_HOST>` | URLs to drop from the cache   |
| `7ba55951cabeecf5f38d0c35762ea451` | `<ZONE_ID>`  | The zone whose cache to clear |

### Edits that don't affect the running backend

| File                                               | Change                                                                                                        |
| -------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- |
| `scripts/read_logs.py`                             | Default bucket: `poliaule-data` → `aule-data`                                                                 |
| `scripts/compare_scrape_vs_api.py`                 | `DEFAULT_API_BASE`: `api.poliaule.com` → `<API_HOST>`                                                         |
| `workers/*/package.json`, `workers/cron/README.md` | Package names and example URLs: `poliaule-` → `aule-`                                                         |
| `workers/cron/src/index.ts`                        | The `User-Agent` sent to GitHub, and the name in the Telegram alert                                           |
| `fetch-*.yml`                                      | The Telegram messages start with "PoliAule". Change it if both projects' alerts could end up in the same chat |

### Leave as they are

- The rest of `workers/*/src` and `scripts/`. The API already accepts requests from any site (CORS `*`).
- `index.html` and `src/app/config.ts`. They're the frontend's, and changing them now would break the site. They come in step 11.

### Or make all the edits with commands

From the repository root, with the variables from [above](#values-you-need-to-choose-or-find) set. The hostname, the bucket and the names:

```bash
git ls-files '.github/workflows/fetch-*.yml' workers scripts | grep -v pnpm-lock | xargs perl -pi -e 's/api\.poliaule\.com/$ENV{API_HOST}/g; s/poliaule-(data|api|cron)/aule-$1/g'
```

The zone ID:

```bash
perl -pi -e 's/7ba55951cabeecf5f38d0c35762ea451/$ENV{ZONE_ID}/g' .github/workflows/fetch-*.yml
```

The account ID. Run this one only once, because it adds a line:

```bash
perl -pi -e 's/^(compatibility_date.*)$/$1\naccount_id = "$ENV{ACCOUNT_ID}"/' workers/*/wrangler.toml
```

The name in the Telegram alerts:

```bash
perl -pi -e 's/PoliAule/Aule/g' .github/workflows/fetch-*.yml workers/cron/src/index.ts
```

### Check and merge

This should print nothing:

```bash
git grep -nE 'poliaule\.com|poliaule-(data|api|cron)|7ba55951' -- .github workers scripts
```

This should list `aule-data` as an R2 bucket, without deploying anything:

```bash
pnpm --dir workers/api exec wrangler deploy --dry-run
```

Read the diff, open a pull request and **merge it into `main` before step 8**: the workflows and the cron Worker use `main`.

**Run the commands in steps 3 to 5 from `workers/api`**, so `wrangler` picks up the account ID.

## 3. Create the R2 bucket

```bash
pnpm exec wrangler r2 bucket create aule-data
```

If wrangler offers to add the bucket to your config file, say no: `wrangler.toml` already has it.

Leave public access off. Only the API Worker needs to read the bucket.

### Expire old files

Nothing deletes old objects from the bucket, so lifecycle rules have to. Occupancy files go after 7 days and run logs after 90:

```bash
pnpm exec wrangler r2 bucket lifecycle add aule-data expire-occupancy occupancy/occupation_ --expire-days 7
```

```bash
pnpm exec wrangler r2 bucket lifecycle add aule-data expire-logs logs/ --expire-days 90
```

The days count from an object's last upload, and the hourly run uploads every current day again, so live days never expire while fetching works. Keep the prefix `occupancy/occupation_`, not `occupancy/`, or `occupancy/list.json` would expire too.

Check with:

```bash
pnpm exec wrangler r2 bucket lifecycle list aule-data
```

## 4. Upload classrooms.json

`data/classrooms.json`, the list of campuses, buildings and rooms, is edited by hand and **no workflow uploads it**. Upload it yourself:

```bash
pnpm exec wrangler r2 object put aule-data/classrooms.json --file ../../data/classrooms.json --content-type application/json --remote
```

Don't forget `--remote`. Without it, wrangler writes to a local simulation on your computer and still reports success.

Everything else in the bucket comes from the workflows in step 8.

## 5. Deploy the API Worker

Don't create any DNS records: the deploy adds the record and the certificate itself. Only check that the zone has no record with exactly that hostname, which would block it. A wildcard record, like the one `polinetwork.org` has, is fine.

```bash
pnpm run deploy
```

### Check

```bash
curl -s "https://$API_HOST/v1/classrooms" | head -c 200
```

It should print the start of the classroom list. A new hostname can take a few minutes before it works.

**Look at the body, not just the status code.** If the hostname is under `polinetwork.org`, its wildcard record makes every unused name answer `404` from PoliNetwork's own servers:

| Answer                       | Meaning                                                                                 |
| ---------------------------- | --------------------------------------------------------------------------------------- |
| `404 page not found`         | Not our Worker: the custom domain isn't active yet                                      |
| `{"error":"Not found: ..."}` | Our Worker, but that file isn't in the bucket. Normal for the other routes until step 8 |

## 6. Cloudflare API token

This is what lets GitHub Actions write to R2. In the Cloudflare dashboard: **My Profile → API Tokens → Create Token → Create Custom Token**.

| Type    | Permission         | Access | Limited to            |
| ------- | ------------------ | ------ | --------------------- |
| Account | Workers R2 Storage | Edit   | PoliNetwork's account |
| Zone    | Cache Purge        | Purge  | The API's zone only   |

It doesn't need permission to edit Workers, since the workflows never deploy them. Copy the token now; Cloudflare shows it only once.

The token belongs to whoever creates it and stops working if they lose access to the account.

## 7. GitHub secrets

**Optional, for alerts:** create a bot by messaging [@BotFather](https://t.me/BotFather) on Telegram, which gives you the bot token. Send your bot any message, then open `https://api.telegram.org/bot<TOKEN>/getUpdates` in a browser: the number in `message.chat.id` is the chat ID. Without these two, the workflows still run, but nobody is told when one fails.

From anywhere in the repository, set each one; `gh` asks for the value:

```bash
gh secret set CLOUDFLARE_API_TOKEN
```

```bash
gh secret set CLOUDFLARE_ACCOUNT_ID
```

```bash
gh secret set TELEGRAM_BOT_TOKEN
```

```bash
gh secret set TELEGRAM_CHAT_ID
```

Check the names with `gh secret list`. Or do the same on GitHub, under **Settings → Secrets and variables → Actions**.

## 8. Fill the bucket

The pull request from step 2 must be in `main`. Run the workflows by hand once. These contact PoliMi's servers, so leave the `no_delay` option off.

Opening hours go first, because the occupancy fetch uses them to decide which days to skip:

```bash
gh workflow run fetch-opening-hours.yml --ref main
```

Wait for it to finish (`gh run watch`), then start the others:

```bash
gh workflow run fetch-occupancy.yml --ref main
```

```bash
gh workflow run fetch-graduation-sessions.yml --ref main
```

```bash
gh workflow run fetch-photos.yml --ref main
```

Occupancy takes a few minutes. The first photo run uploads every photo and its thumbnail, one at a time, so it can take half an hour or more. Later runs upload only what changed.

Messages saying that a previous run log, occupancy, `graduation-sessions.json` or photo manifest wasn't found are normal on a first run.

**Open one run's "Purge API cache" step and look for `"success": true`.** A failed purge doesn't fail the job, so a wrong zone ID or a missing permission shows up only there.

## 9. Deploy the cron Worker

GitHub's own scheduler ran hours late, so this Worker starts the occupancy workflow instead. The other three workflows still use GitHub's `schedule:`.

### Create the GitHub token

On GitHub: **Settings → Developer settings → Personal access tokens → Fine-grained tokens → Generate new token**.

- **Resource owner:** `PoliNetworkOrg`. If it isn't in the list, an organization owner has to allow fine-grained tokens first.
- **Repository access:** only `aule`
- **Repository permissions:** **Actions → Read and write**
- **Expiration:** the default is 30 days. Pick a longer one and put the date in a calendar the team shares: **when this token expires, the hourly fetch stops.**

If the organization requires approval, the token stays **pending** and doesn't work until an owner approves it. It also stops working if the person who created it leaves the organization.

### Deploy

Run these from `workers/cron`:

```bash
pnpm run deploy
```

If this is the account's first Worker on `workers.dev`, wrangler asks you to choose a subdomain. Then set the token:

```bash
pnpm exec wrangler secret put GITHUB_TOKEN
```

Recommended, because it's the only alert you get if the GitHub token expires:

```bash
pnpm exec wrangler secret put TELEGRAM_BOT_TOKEN
```

```bash
pnpm exec wrangler secret put TELEGRAM_CHAT_ID
```

Optional, to start a fetch over HTTP. Use a long random value, such as the output of `openssl rand -hex 32`. Without it, the endpoint answers `403` to everyone.

```bash
pnpm exec wrangler secret put TRIGGER_SECRET
```

### Check

With `TRIGGER_SECRET` set, start a run using the URL the deploy printed:

```bash
curl -X POST -H "Authorization: Bearer <TRIGGER_SECRET>" https://aule-cron.<subdomain>.workers.dev/
```

It should answer `dispatched`, and a new run should appear in:

```bash
gh run list --workflow fetch-occupancy.yml --limit 3
```

Without it, wait for the next scheduled hour and run the same `gh` command. Cron triggers fire at 03:00 UTC and hourly from 05:00 to 19:00 UTC, and a new one can take up to 15 minutes to become active.

## 10. Check the backend

Every route should answer `200` (room 32 is just an example of one with a photo):

```bash
for route in classrooms opening-hours graduation-sessions occupations photos/32 photos/32/thumb; do echo "$route $(curl -s -o /dev/null -w '%{http_code}' "https://$API_HOST/v1/$route")"; done
```

Compare with the API the site uses today. Both commands should print nothing, meaning the rooms and the available days are the same:

```bash
diff <(curl -s https://api.poliaule.com/v1/classrooms | jq -S .) <(curl -s "https://$API_HOST/v1/classrooms" | jq -S .)
```

```bash
diff <(curl -s https://api.poliaule.com/v1/occupations | jq .dates) <(curl -s "https://$API_HOST/v1/occupations" | jq .dates)
```

If the rooms differ, PoliAule has updated its `data/classrooms.json` since ours was copied. Bring over the changes you want, then repeat step 4.

Before going on:

- [ ] The bucket has its lifecycle rules
- [ ] A "Purge API cache" step says `"success": true`
- [ ] Runs started by the cron Worker have succeeded for a full day
- [ ] The GitHub token's expiry date is in a shared calendar

## 11. Switch the frontend

Only once step 10 passes, and in a separate pull request, so it can be undone on its own.

### The edits

**`src/app/config.ts`**: the API the site calls.

```diff
-export const API_BASE = "https://api.poliaule.com";
+export const API_BASE = "https://<API_HOST>";
```

**`index.html`**: the Content-Security-Policy, which lists the API under `img-src` **and** `connect-src`, and the preconnect. If the policy misses the new host, the browser blocks every request to it.

```diff
-img-src 'self' data: blob: https://api.poliaule.com;
+img-src 'self' data: blob: https://<API_HOST>;

-connect-src 'self' https://api.poliaule.com https://tiles.openfreemap.org;
+connect-src 'self' https://<API_HOST> https://tiles.openfreemap.org;

-<link rel="preconnect" href="https://api.poliaule.com" crossorigin />
+<link rel="preconnect" href="https://<API_HOST>" crossorigin />
```

Or make all of them with one command, from the repository root:

```bash
perl -pi -e 's/api\.poliaule\.com/$ENV{API_HOST}/g' index.html src/app/config.ts
```

Also update the README, which says the site uses PoliAule's API.

### Test and merge

```bash
pnpm dev
```

Free rooms, opening hours, room photos and the info page's last update should all load, with no Content-Security-Policy errors in the browser's console. Then:

```bash
pnpm lint && pnpm test && pnpm build
```

Merging into `main` deploys the site to GitHub Pages. Afterwards, open <https://aule.polinetwork.org> and check in the browser's network panel that requests go to `<API_HOST>` and none to `poliaule.com`.

**To go back,** revert that pull request. `api.poliaule.com` belongs to PoliAule and doesn't depend on any of this.

From here on, PoliAule's changes to rooms, scrapers and opening hours no longer reach this site. Port the ones you want by hand.

## After the migration

| You changed                            | Do this                                                                                                                                                                                      |
| -------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `workers/api`                          | In `workers/api`: `pnpm run typecheck`, `node --test tests/`, then `pnpm run deploy`                                                                                                         |
| `workers/cron`, including the schedule | In `workers/cron`: `pnpm run typecheck`, then `pnpm run deploy`                                                                                                                              |
| `data/classrooms.json`                 | The command in [step 4](#4-upload-classroomsjson), **and** merge into `main`: the fetch scripts read the repository's copy, the site reads the bucket's. Live within 3 minutes of the upload |
| `scripts/fetch*.py` or a workflow      | Merge into `main`. The cron Worker and GitHub's schedules run `main` only                                                                                                                    |

Deploying a Worker keeps its secrets. Setting a secret takes effect immediately, with no deploy needed.

**To undo a Worker deploy,** run `pnpm exec wrangler rollback` in its folder. This restores code only, not what's in R2.

**To replace a secret,** create the new token, run the same `secret put` or `gh secret set` command again, check that a run works, and only then revoke the old one.

## When something breaks

| Symptom                                                            | Likely cause                                                                                                                                                                                                           |
| ------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Workflows fail with "it's necessary to set a CLOUDFLARE_API_TOKEN" | The secrets from step 7 aren't set                                                                                                                                                                                     |
| Upload steps fail with an authentication error                     | `CLOUDFLARE_API_TOKEN` is expired, revoked or lacks R2 Edit, or `CLOUDFLARE_ACCOUNT_ID` is wrong                                                                                                                       |
| Deploy fails on the custom domain                                  | There's already a DNS record with that exact name, or the zone isn't in the `account_id` account                                                                                                                       |
| An API route answers `404 page not found`                          | The request isn't reaching the Worker: its custom domain is missing. Deploy it again                                                                                                                                   |
| An API route answers `{"error":"Not found: ..."}`                  | The file isn't in the bucket: run its workflow, or step 4 for classrooms                                                                                                                                               |
| The API works with `curl` but the site loads no data               | The Content-Security-Policy in `index.html` doesn't list the API's host                                                                                                                                                |
| The API fails for everyone until 00:00 UTC                         | The account used up its free Workers requests for the day                                                                                                                                                              |
| Hourly runs stopped, no new runs on GitHub                         | The cron Worker's `GITHUB_TOKEN` expired. Run `pnpm exec wrangler tail` in `workers/cron` at the next hour: `401` means expired or wrong, `403` or `404` means missing permission, repository access or owner approval |
| Opening hours, photos and graduation stopped, occupancy fine       | GitHub turns off `schedule:` workflows in public repositories after 60 days without activity. Re-enable each with `gh workflow enable <file>`                                                                          |
| Uploads work but a changed photo still looks old                   | The purge failed; check the step's output. Photos are cached for 30 days, also in each visitor's browser, which a purge can't reach. JSON recovers by itself in 3 minutes                                              |

`python scripts/read_logs.py`, from the repository root, prints a table of recent occupancy runs.
