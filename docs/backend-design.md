# aule-api: design and implementation plan

**Status:** draft for review by PoliNetwork's IT team. No code has been written yet.

**Supersedes** [backend-migration.md](./backend-migration.md). That guide moves PoliAule's Cloudflare backend over as it is. This document replaces it with a new service on PoliNetwork's own infrastructure.

**What changes for the IT team:**

- **A new service** called `aule-api`, at `https://aule-api.polinetwork.org`.
- **A new database**, `aule`, on the shared Postgres.
- **A new app** registered on `auth.polinetwork.org`, and two new permissions.
- **A new namespace**, `aule`, in `polinetwork-cd`.

[§10](#10-what-we-need-from-it) lists everything we need from you, and [§13](#13-questions-for-the-reviewers) the questions we'd like answered.

## 1. Summary

Aule finds free classrooms at Politecnico di Milano. Today everything is done in two places:

- **GitHub Actions** runs Python scripts on a schedule. They scrape PoliMi and upload JSON files to Cloudflare R2. A Cloudflare Worker serves the files, and another Worker starts the hourly scrape, because GitHub's own schedules run late or not at all.
- **The browser** downloads every day's full occupancy (7 files) and works out which rooms are free.

Aule has never deployed that backend. The live site still reads PoliAule's API (`api.poliaule.com`).

The new design is one service, `aule-api`, which:

1. **Stores everything in Postgres:** campuses, buildings, rooms, occupations, opening hours, closures, graduation days and photos.
2. **Runs the scrapers itself**, on in-process schedules, writing to Postgres. GitHub Actions and Cloudflare Workers are no longer needed.
3. **Answers "which rooms are free?"** with one public, cacheable endpoint, for Aule and for any student who wants the data.
4. **Looks ahead a whole semester.** At the start of each semester it fetches every remaining day, a little at a time, then keeps that data fresh: the current week hourly, as today, and later weeks less often ([§7.2](#72-semester-prefetch)).
5. **Indexes courses and professors** under stable identities linked to every booking, so anyone can find where and when a course or a professor has lessons ([§4.3](#43-courses-and-professors)).
6. **Has an admin area** behind PoliNetwork login, to read the fetch logs, start a fetch and correct the data.

It follows what the org already runs: a container on GHCR, deployed by Flux, reached through Cloudflare Tunnel and Traefik, with its own database on the shared Postgres. polinet.cc is the closest model: a public service with an admin area behind login.

## 2. Goals and non-goals

**Goals**

- **Public read API, no auth,** documented with OpenAPI. Other students can use it.
- **Free-room logic on the server.** Today's frontend rules are moved there with their tests, so results don't change.
- **Reliable schedules:** fetches start on time, overlapping runs are impossible, and every run leaves a log the admin area can show.
- **Hand edits survive the next fetch.**
- **No new infrastructure kinds:** Postgres, Traefik, Key Vault and GHCR are already there. No Redis, R2 or Azure Blob.

**Non-goals**

- **Accounts for students.** Favourites stay in the browser.
- **Being a module of `PoliNetworkOrg/backend`.** That backend refuses anonymous calls by design, and this API must be public. The backend's maintainers agreed to a separate service.
- **Replacing PoliAule's API (`api.poliaule.com`).** It belongs to PoliAule and stays as it is.
- **A new frontend.** It stays on GitHub Pages at `aule.polinetwork.org`. Only its data layer changes ([§9](#9-frontend-changes)).

## 3. Architecture

```mermaid
graph LR
    classDef ext fill:#f3f4f6,stroke:#9ca3af,color:#374151
    classDef svc fill:#dbeafe,stroke:#3b82f6,color:#1e3a8a
    classDef db fill:#dcfce7,stroke:#22c55e,color:#14532d
    classDef cf fill:#ffedd5,stroke:#f97316,color:#7c2d12
    classDef user fill:#ede9fe,stroke:#8b5cf6,color:#2e1065

    POLIMI["PoliMi<br/>onlineservices + polimi.it"]:::ext
    IDP["auth.polinetwork.org"]:::ext
    TG["Telegram"]:::ext

    subgraph K3s ["K3s cluster (k3s01)"]
        API["aule-api pod<br/>Hono · jobs · admin"]:::svc
        PG[("Postgres 17<br/>database: aule")]:::db
        TRAEFIK["Traefik"]:::svc
    end

    CF["Cloudflare<br/>Tunnel + edge cache"]:::cf
    SITE["aule.polinetwork.org<br/>GitHub Pages"]:::cf
    USERS["Students · other apps"]:::user
    ADMIN["Aule admins"]:::user

    API -->|scheduled scrapes| POLIMI
    API <-->|SQL| PG
    API -->|alerts| TG
    API <-->|OIDC| IDP
    USERS --> SITE
    SITE -->|"GET /v1/*"| CF
    USERS -->|"GET /v1/*"| CF
    ADMIN -->|"/admin"| CF
    CF --> TRAEFIK --> API
```

**One process, one replica.** It serves the public API under `/v1`, the admin area under `/admin`, the docs under `/docs`, and health checks. It also runs the scheduled jobs. The org's backend uses the same layout, and it's enough here: traffic is small and the jobs take seconds.

**Postgres holds everything.** The API keeps a copy of the current week in memory for the free-room query, rebuilt after each fetch ([§6.3](#63-read-model)).

### 3.1 Stack

| Concern        | Choice                                                  | Notes                                                                                                                               |
| -------------- | ------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------- |
| Language       | TypeScript                                              | Same as the frontend and most of the org                                                                                            |
| Runtime        | Node 24                                                 | The repository already uses Node and pnpm. Bun, the backend's runtime, would also work; Node keeps one toolchain in this repository |
| HTTP           | Hono with `@hono/zod-openapi`                           | Same as the backend. Zod schemas validate input and produce the OpenAPI document; Scalar renders it at `/docs`                      |
| Database       | Postgres 17 with Drizzle ORM and drizzle-kit migrations | Same as the backend and Auth                                                                                                        |
| Schedules      | `croner`, plus a Postgres advisory lock per job         | Same as the backend                                                                                                                 |
| HTML parsing   | `node-html-parser`                                      | Replaces BeautifulSoup. The backend uses it for PoliMi pages                                                                        |
| PDF parsing    | `unpdf` (pdf.js)                                        | Replaces pdfplumber. The riskiest part of the port ([§7.5](#75-graduation-sessions))                                                |
| Images         | `sharp`                                                 | Replaces Pillow. The backend uses it, and it ships ARM64 builds                                                                     |
| Login          | `openid-client`                                         | polinet.cc uses it with the same login server                                                                                       |
| Logs           | `pino`, JSON to stdout                                  |                                                                                                                                     |
| Lint and tests | The repository's `vp` (Vite+) setup                     |                                                                                                                                     |

### 3.2 Repository layout

The frontend stays at the root, to avoid moving every file. pnpm workspace packages are added:

```
/                  frontend (unchanged location)
api/               aule-api: server, jobs, database schema, migrations
  src/domain/      free-room logic, pure functions, ported from src/app/state/availability.ts
  src/jobs/        occupancy, opening-hours, graduation, photos, retention
  src/sources/     PoliMi parsers (pure, tested on saved HTML and PDF fixtures)
  src/routes/      public /v1 routes and admin routes
  src/db/          Drizzle schema
  drizzle/         generated migrations
  fixtures/        saved PoliMi pages for parser tests
admin/             admin UI (Vite + React), built into api's image
packages/contract/ Zod schemas and types shared by api, admin and the frontend
```

`workers/`, `scripts/*.py`, `requirements.txt` and the `fetch-*.yml` workflows are deleted at cutover ([§11](#11-implementation-plan), phase 7).

## 4. Data model

One Postgres database, `aule`, owned by the user `aule`. Times are Europe/Rome wall-clock time, as on PoliMi's pages. A lesson never crosses midnight, so occupations are stored as a date and two `time` values rather than timestamps. That sidesteps daylight saving.

```mermaid
erDiagram
    campuses ||--o{ buildings : has
    buildings ||--o{ rooms : has
    rooms }o--o{ features : room_features
    rooms ||--o{ room_days : "schedule known?"
    rooms ||--o{ occupations : booked
    rooms ||--o{ occupation_overrides : corrected
    rooms ||--o| photos : has
    courses ||--o{ occupations : taught
    occupations }o--o{ professors : occupation_professors
    professors ||--o{ professor_aliases : "also written as"
    campuses ||--o{ opening_hours : default
    buildings ||--o{ opening_hours : own
    campuses ||--o{ graduation_sessions : holds
```

### 4.1 Directory (edited by hand)

Today this is `data/classrooms.json`, edited by hand. It's imported once, then edited in the admin area.

**`campuses`**

| Column                 | Type               | Notes                                                                                                            |
| ---------------------- | ------------------ | ---------------------------------------------------------------------------------------------------------------- |
| `id`                   | `text` PK          | PoliMi code, e.g. `MIA01`                                                                                        |
| `name`, `slug`, `city` | `text`             | `slug` is unique; frontend URLs use it                                                                           |
| `group_name`           | `text` null        | `Città Studi`, `Bovisa`, …                                                                                       |
| `lat`, `lng`           | `double precision` | Map centre                                                                                                       |
| `zoom`                 | `real` null        |                                                                                                                  |
| `secondary`            | `boolean`          | Nothing to book here                                                                                             |
| `page_code`            | `text`             | Code of PoliMi's occupancy page covering this campus (`MIA` for Leonardo and Colombo). Replaces `CSIC_OVERRIDES` |
| `sort_order`           | `int`              | Directory order, which the frontend relies on                                                                    |

**`buildings`**

| Column                        | Type               | Notes                                                                                                            |
| ----------------------------- | ------------------ | ---------------------------------------------------------------------------------------------------------------- |
| `id`                          | `serial` PK        | New. Today buildings have no id, and names repeat across campuses: Leonardo and Lecco both have an "8"           |
| `campus_id`                   | FK                 |                                                                                                                  |
| `name`, `alt_name`, `address` | `text`             | `unique (campus_id, name)`                                                                                       |
| `lat`, `lng`                  | `double precision` |                                                                                                                  |
| `polimi_id`                   | `text` null        | Today's `idEdificio`                                                                                             |
| `hours_key`                   | `text` null        | The building's label on the opening-hours page (`"21"`, `"B12"`). Filled in when importing, and editable by hand |
| `secondary`                   | `boolean`          |                                                                                                                  |
| `sort_order`                  | `int`              |                                                                                                                  |

**`rooms`**

| Column                                               | Type          | Notes                                                                                 |
| ---------------------------------------------------- | ------------- | ------------------------------------------------------------------------------------- |
| `id`                                                 | `int` PK      | PoliMi's `idaula`, the same id as today, so photos, favourites and links keep working |
| `building_id`                                        | FK            |                                                                                       |
| `name`                                               | `text`        |                                                                                       |
| `floor`, `seats`, `accessible_seats`, `workstations` | `int` null    |                                                                                       |
| `polimi_photo_id`                                    | `bigint` null | Today's `idfoto`                                                                      |
| `events_only`, `no_schedule`                         | `boolean`     |                                                                                       |
| `hidden`                                             | `boolean`     | New. An admin can remove a room from every public answer without deleting it          |

**Features:** `features(id int PK, name_it, name_en)` uses PoliMi's feature ids. `room_features(room_id, feature_id)` links them to rooms.

**Room URL names are checked on import.** A room's URL is its campus slug plus its name, so names must be unique within a campus. That rule spans two tables, so the import and the admin edit form check it; the database doesn't.

### 4.2 Schedules (written by the fetch jobs)

**`room_days`** records whether a room's schedule is known on a day. This is the `null` versus `[]` distinction of today's files, made explicit.

| Column           | Type                     | Notes |
| ---------------- | ------------------------ | ----- |
| `room_id`, `day` | PK                       |       |
| `status`         | `known` or `unknown`     |       |
| `source`         | `page`, `rest` or `none` |       |
| `fetched_at`     | `timestamptz`            |       |

A `known` day with no `occupations` rows means the room is free all day. An `unknown` day is never shown as free.

**`occupations`**

| Column              | Type                              | Notes                                                                                                      |
| ------------------- | --------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| `id`                | `bigserial` PK                    |                                                                                                            |
| `room_id`, `day`    |                                   |                                                                                                            |
| `starts`, `ends`    | `time`                            | `check (starts < ends)`                                                                                    |
| `source`            | `page` or `rest`                  |                                                                                                            |
| `category`          | `COURSE`, `EXAM`, `OTHER` or null |                                                                                                            |
| `course_code`       | `text` null                       | References `courses`. Six digits with the leading zero ([§4.3](#43-courses-and-professors))                |
| `course`, `section` | `text` null                       | `course` is the title as the page wrote it that day                                                        |
| `raw`               | `text` null                       | The whole scraped text of the cell, kept for every booking, so the index can be rebuilt after a parser fix |
| `professors`        | `text[]`                          | Names as the page wrote them. The linked identities are in `occupation_professors`                         |
| `polimi_request_id` | `bigint` null                     | Today's `idrichiesta`                                                                                      |
| `run_id`            | FK                                | The fetch run that wrote the row                                                                           |

Indexed on `(day, room_id)`.

**`fetch_days(day PK, content_hash, changed_at, fetched_at, tier, pages_failed)`** keeps today's behaviour where a day's timestamp moves only when its data changes; caching uses it. `fetched_at` and `tier` tell the semester prefetch which days are due again ([§7.2](#72-semester-prefetch)). The API returns `fetched_at`, so data for a day months away can be read for what it is.

### 4.3 Courses and professors

Today a booking's course and professors are plain text, split out of the page's cell by `parse_occupation_name` (`scripts/fetch_occupation_names.py`). The frontend's search groups bookings by that text, over the 7 days it has loaded. The new service gives courses and professors stable identities and links every booking to them.

**`courses`**

| Column                    | Type      | Notes                                                                                                                                                                                                                |
| ------------------------- | --------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `code`                    | `text` PK | PoliMi's course code, six digits with the leading zero (`057919`). Today's scraper turns it into a number and drops the zero. The org backend's manifesti tables also use six digits, so the two can be joined later |
| `title`                   | `text`    | The title seen most often in the last 90 days                                                                                                                                                                        |
| `first_seen`, `last_seen` | `date`    |                                                                                                                                                                                                                      |

**`course_titles(code, title, first_seen, last_seen)`** keeps every title seen for a code. Integrated and renamed courses show different titles under one code; search matches all of them.

**`professors`**

| Column                    | Type          | Notes                                                                                               |
| ------------------------- | ------------- | --------------------------------------------------------------------------------------------------- |
| `id`                      | `serial` PK   |                                                                                                     |
| `display_name`            | `text`        | As shown, e.g. "Mario Rossi". Editable                                                              |
| `name_key`                | `text` unique | The name in upper case, without accents, punctuation or repeated spaces. Bookings are matched on it |
| `merged_into`             | FK null       | Set when an admin merges two identities                                                             |
| `first_seen`, `last_seen` | `date`        |                                                                                                     |

**`professor_aliases(name_key PK, professor_id)`** maps other spellings of the same person to them, e.g. "ROSSI M." for "ROSSI MARIO". An admin adds them, and a merge adds them too.

**`occupation_professors(occupation_id, professor_id, position)`** links a booking to its professors, in the order the page lists them.

Who teaches a course, and when, isn't stored separately: it's a query over the bookings.

**How it's filled.** Every occupancy run, hourly or prefetch, parses each booking and upserts its course and professors in the same transaction as the day's bookings. So the semester prefetch fills almost the whole index at the start of each semester, and the hourly runs add what appears later, such as exams and changes. A rebuild job re-parses the stored `raw` text of every kept booking, for when the parser improves.

**Limits of the identities**

- **Courses** use PoliMi's own codes, which are stable.
- **Professors** appear on the page only as names, with no ID. Two people with the same name would share an identity, and one person written two ways has two until an admin merges them. Phase 0 checks whether the booking detail page, linked by `idrichiesta`, shows more.
- **Nothing is merged automatically.** The admin area lists likely duplicates (same surname, compatible first names, same courses) for an admin to merge or keep apart.

**Personal data.** Professor names and teaching timetables are already public on PoliMi's page. Nothing else about them is stored.

### 4.4 Hand corrections

The fetch jobs only replace rows they wrote. Corrections live in their own tables, so the next fetch never undoes them.

**`occupation_overrides`**

| Column                     | Notes                                                                                                              |
| -------------------------- | ------------------------------------------------------------------------------------------------------------------ |
| `id`                       |                                                                                                                    |
| `room_id`, `day`           |                                                                                                                    |
| `starts`, `ends`           |                                                                                                                    |
| `action`                   | `block` adds a booking PoliMi doesn't list. `hide` removes a scraped booking with exactly this room, day and times |
| `label`, `note`            |                                                                                                                    |
| `created_by`               | The admin's login subject                                                                                          |
| `created_at`, `expires_on` |                                                                                                                    |

Corrections to the directory (seats, flags, coordinates, `hidden`) are edits to the rows themselves, because no job writes those tables.

### 4.5 Opening hours, terms, closures and graduation days

**`opening_hours`**

| Column                                                                                  | Notes                                          |
| --------------------------------------------------------------------------------------- | ---------------------------------------------- |
| `id`                                                                                    |                                                |
| `building_id` or `campus_id`                                                            | Exactly one is set, or neither for the default |
| `mon_fri_opens`, `mon_fri_closes`, `sat_opens`, `sat_closes`, `sun_opens`, `sun_closes` | `time` null; null means closed that day        |
| `source`                                                                                | `scraped` or `manual`                          |
| `updated_at`                                                                            |                                                |

A building's hours are resolved in this order:

1. A `manual` row for the building.
2. A `scraped` row for the building.
3. The same two for its campus.
4. The default.

That is today's rule (explicit building, then campus, then default), with hand-entered hours added on top.

**This fixes a known bug.** Today a building's hours are found by its number alone, so Leonardo's "8" and Lecco's "8" share an entry ([technical-spec.md](./technical-spec.md), risks). Storing hours per building id ends that. Where the page's building labels can't be told apart by campus, the import leaves them unmatched and the run log reports them.

**`closures(id, starts_on, ends_on, reason, source)`** holds the holiday periods, from the same page or entered by hand.

**`terms(id, name, kind, starts_on, ends_on, source)`** holds the lesson periods and exam sessions (`kind` is `lessons` or `exams`). The PDF the graduation job reads ("Periodi di lezione e sessioni di laurea") lists them next to the graduation dates, so that job fills them; an admin can enter or correct them. The semester prefetch uses them to know how far ahead to go.

**`graduation_sessions`**

| Column                      | Notes                              |
| --------------------------- | ---------------------------------- |
| `id`                        |                                    |
| `day`, `campus_id`          | One row per campus and day         |
| `academic_year`, `session`  |                                    |
| `levels`                    | `text[]`                           |
| `level_text`, `campus_text` | The source text, kept for checking |
| `document_url`              |                                    |
| `source`                    | `scraped` or `manual`              |
| `hidden`                    |                                    |

### 4.6 Photos

**`photos(room_id PK, full bytea, thumb bytea, sha256, polimi_photo_id, fetched_at)`**

- Photos are stored as PoliMi serves them, and the 640 px thumbnail is made as today.
- Every photo and thumbnail together takes 58 MB in PoliAule's R2 bucket today. That fits comfortably in Postgres, which is backed up with everything else, so no storage account or bucket is needed.

### 4.7 Operations

**`fetch_runs`**

| Column                      | Notes                                                                                                                         |
| --------------------------- | ----------------------------------------------------------------------------------------------------------------------------- |
| `id`                        |                                                                                                                               |
| `job`                       | `occupancy`, `opening_hours`, `graduation`, `photos` or `retention`                                                           |
| `trigger`                   | `schedule` or `manual`, plus `triggered_by`                                                                                   |
| `started_at`, `finished_at` |                                                                                                                               |
| `status`                    | `running`, `ok`, `warning`, `failed` or `crashed`                                                                             |
| `summary`                   | `jsonb`. Same content as today's `logs/run.json`: per-day and per-page counts, REST calls, missing rows, failures, slot drops |
| `message`                   | The alert text, if any                                                                                                        |

**`audit_events(id, at, actor_sub, actor_name, action, target_type, target_id, before jsonb, after jsonb)`** records every admin change.

**`admin_sessions`** holds login sessions ([§8](#8-admin-area)).

### 4.8 Retention

A daily job deletes:

- `occupations` and `room_days` older than 12 months, about a million small rows. Course and professor pages can then show a whole past term.
- `fetch_runs` older than 90 days.
- `audit_events` older than 24 months, as in the backend.
- Expired sessions and overrides.

## 5. Public API

**Base URL:** `https://aule-api.polinetwork.org`.

**Formats**

- Dates are `YYYY-MM-DD` and times `HH:MM`, all in Europe/Rome.
- Errors are RFC 9457 `application/problem+json`.
- Flags are always present (`false` rather than missing). This differs from PoliAule's files, which leave flags out when false.

**Compatibility rule.** Within `/v1`, changes only add things: new endpoints, new optional parameters, new response fields. This is the org backend's rule for its own clients.

| Endpoint                                    | Replaces                                   | Purpose                                                                                                                 |
| ------------------------------------------- | ------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------- |
| `GET /v1/directory`                         | `/v1/classrooms`                           | Campuses, then buildings, then rooms, with features and flags. Hidden rooms are left out                                |
| `GET /v1/days`                              | `/v1/occupations`                          | Dates with data, up to the end of the term, with `changedAt`, `fetchedAt` and `tier` per date, and `lastFetchedAt`      |
| `GET /v1/free-rooms`                        | Browser-side `findAvailability`            | **The new query** ([§5.1](#51-get-v1free-rooms))                                                                        |
| `GET /v1/rooms/{id}/schedule?date=`         | Searching a day file                       | One room's bookings and its building's hours that day, with `schedule: known/unknown`                                   |
| `GET /v1/rooms/status?ids=&date=&from=&to=` | Favourites logic                           | Free/partial/occupied/closed/unknown/eventsOnly for up to 100 rooms                                                     |
| `GET /v1/days/{date}/occupations?campus=`   | `/v1/occupations/{date}`                   | Bulk export of one day for other developers, flat and with explicit `schedule`                                          |
| `GET /v1/opening-hours?date=`               | `/v1/opening-hours`                        | Each building's resolved hours, and the closures                                                                        |
| `GET /v1/courses?q=`                        | Search over the loaded day files           | Courses matching a title or code, with their professors this term                                                       |
| `GET /v1/courses/{code}?start=&end=`        | New                                        | A course's titles and professors, and its lessons and exams between two dates: day, time, room, section                 |
| `GET /v1/professors?q=`                     | Professor search over the loaded day files | Professors matching a name                                                                                              |
| `GET /v1/professors/{id}?start=&end=`       | New                                        | A professor's courses, and their lessons and exams between two dates                                                    |
| `GET /v1/terms`                             | New                                        | Lesson periods and exam sessions                                                                                        |
| `GET /v1/graduation-sessions`               | Same                                       | Upcoming graduation days by campus                                                                                      |
| `GET /v1/photos/{roomId}` and `/thumb`      | Same                                       | JPEG                                                                                                                    |
| `GET /v1/status`                            | New                                        | Last successful run of each job, and whether the data is fresh. Used by Gatus and by the frontend's "stale data" notice |
| `GET /docs`, `GET /openapi.json`            | New                                        | API reference                                                                                                           |

### 5.1 `GET /v1/free-rooms`

**Parameters**

| Parameter    | Required | Meaning                                                                                                    |
| ------------ | -------- | ---------------------------------------------------------------------------------------------------------- |
| `date`       | Yes      | A date with data, from `/v1/days`                                                                          |
| `from`, `to` | Yes      | `HH:MM`, with `from` before `to`                                                                           |
| `campus`     | Yes      | Repeatable, at most 14. Results come in the directory's campus order                                       |
| `building`   | No       | Building id                                                                                                |
| `partial`    | No       | Also list rooms free for only part of the window. Default `false`                                          |
| `minSeats`   | No       |                                                                                                            |
| `features`   | No       | Comma-separated feature ids, all required. The frontend's "sockets" filter is `142` and "network" is `143` |
| `accessible` | No       | At least one accessible seat                                                                               |
| `explain`    | No       | Adds `relaxations`: how many more rooms each active filter hides. Replaces `filterImpact`                  |

**Response**

```json
{
  "date": "2026-12-21",
  "from": "10:00",
  "to": "12:00",
  "dataChangedAt": "2026-12-21T08:00:41Z",
  "campuses": [
    {
      "id": "MIA01",
      "closed": false,
      "graduation": false,
      "buildings": [
        {
          "id": 12,
          "name": "2",
          "closed": false,
          "opening": { "opens": "07:30", "closes": "20:30" },
          "bookableRooms": 14,
          "rooms": [
            {
              "id": 32,
              "name": "2.0.1",
              "floor": 0,
              "seats": 307,
              "status": "free",
              "freeMinutes": 120,
              "freeUntil": "14:15",
              "slots": [{ "start": "10:00", "end": "12:00" }]
            }
          ]
        }
      ]
    }
  ],
  "relaxations": [{ "filter": "features:142", "gain": 12 }]
}
```

**Semantics.** These are today's rules, moved from `src/app/state/availability.ts` with their tests:

- **Never listed:** secondary campuses and buildings, `eventsOnly` rooms, `hidden` rooms, and rooms whose schedule is `unknown`. They don't count in `bookableRooms` either.
- **Free time counts only while the building is open.** A window that runs past opening or closing time is at best `partial`.
- **Sort order within a building:** free before partial, then most free minutes, then room name in natural order.
- **`freeUntil`** is the next booking, closing time or 20:15, whichever comes first.
- **A building is closed** when it's shut for the whole window. Such buildings are listed with `closed: true` and no rooms, so the map can grey them out.
- **A campus is closed** only when all its bookable buildings are closed.
- **Graduation days.** `graduation: true` means the campus holds graduation ceremonies that day, so some free rooms may in fact be in use. The frontend shows its existing notice.
- **Overrides** are applied before computing: a `block` is a booking, and a `hide` removes one.

### 5.2 Courses and professors

- **`start` and `end`** default to today and 14 days later, and may span at most 120 days.
- **Search** matches every word of `q`, in any order, ignoring case and accents, as today's frontend search does. It runs over the in-memory index ([§6.3](#63-read-model)), so Postgres needs no search extensions.
- **A merged professor's old id** answers with a redirect to the new one, so saved links keep working.
- **Calendar feeds** (`/v1/courses/{code}.ics`, for students to subscribe to a course's timetable) are a later addition if wanted. They need nothing new in the data.

### 5.3 Caching, limits and CORS

**Cache-Control headers**

| What                                | Header                               | ETag                                                                      |
| ----------------------------------- | ------------------------------------ | ------------------------------------------------------------------------- |
| Directory                           | `public, max-age=3600`               | Yes                                                                       |
| Days, schedules, free rooms, status | `public, max-age=60, s-maxage=120`   | Built from the data revision, so a repeat request gets `304 Not Modified` |
| Photos                              | `public, max-age=2592000, immutable` | Changes when the photo does                                               |

`s-maxage` lets Cloudflare's edge cache answer repeat queries. Times move in 15-minute steps, so popular queries repeat often.

**Rate limits.** Traefik limits each client IP (`Cf-Connecting-Ip`), as on the backend's public route, but looser: 10 requests per second on average, bursts of 100. A page load makes 3 to 5 requests plus photos, and photos come from the cache. The API also refuses expensive queries (more than 14 campuses, more than 100 rooms in a status call) with `400`.

**CORS.** `Access-Control-Allow-Origin: *` on `/v1` and `/docs`. `/admin` has no CORS headers.

## 6. Domain logic

### 6.1 One implementation

The rules live in `api/src/domain/` as pure functions:

- `freeSlots`, `windowStatus`, `freeUntil`
- opening-hours resolution
- `roomNowStatus`
- the filters
- the sort order

Today's frontend unit tests move with them:

- `bookable-rooms.test.ts`
- `closed-buildings.test.ts`
- `unknown-schedule.test.ts`
- `multi-campus.test.ts`
- `graduation.test.ts`

Once the frontend switches ([§9](#9-frontend-changes)), it no longer has a copy of these rules. That ends today's duplication between `scripts/fetch.py` and `available-rooms-script.ts`.

### 6.2 Why not compute it in SQL

"Free rooms" could be a single SQL query, but the rules aren't simple overlap tests:

- free time is clipped to opening hours;
- a window can be partly free;
- `freeUntil` looks past the window;
- the sort order has three levels;
- the filters need relaxation counts.

Writing them twice, once in SQL and once in TypeScript for the room page, would bring back the duplication. The data a query needs is small: one day is about 3,500 bookings (350 rooms × about 10), and a week about 25,000. TypeScript over memory is simpler and fast enough.

### 6.3 Read model

On startup, and after every fetch run that changes data, the API loads the following from Postgres into an immutable snapshot:

- the directory;
- the resolved opening hours and closures;
- the graduation days;
- the next 14 days of `room_days`, `occupations` and overrides;
- the course and professor index (a few thousand rows).

**Days further away** are loaded from Postgres the first time they're asked for, one day at a time, and kept in a small cache of recently used days. The cache drops a day as soon as a fetch changes it. A whole semester in memory could cost a few hundred megabytes, which the 512 Mi limit can't spare.

**Revision.** Each snapshot has a revision number, which the ETags are built from.

**Cost.** Rebuilding takes milliseconds. Requests already running keep the old snapshot until they finish.

**Edits by hand.** An admin edit triggers a rebuild too.

**With more replicas.** If there's ever more than one, each pod also checks for a new revision every 30 seconds. The revision is the latest `fetch_days.changed_at` and the latest admin edit.

## 7. Scheduled jobs

Jobs run in the API process with `croner`, timezone `Europe/Rome`.

**Two guards against overlap**

1. **Inside the pod:** `croner`'s `protect: true` stops a job overlapping itself.
2. **Across pods:** a Postgres advisory lock per job. A rollout briefly runs two pods (`maxSurge: 1`), and a manual run can coincide with a scheduled one. Whoever doesn't get the lock records nothing and exits.

**Every run** writes a `fetch_runs` row before it starts and updates it in a `finally` block, so a crash still leaves a log. That's today's `run.json` behaviour.

| Job               | Schedule (Europe/Rome)                       | Today                                                                             |
| ----------------- | -------------------------------------------- | --------------------------------------------------------------------------------- |
| occupancy         | 05:00, then hourly 07:00–21:00               | 03:00 UTC, then hourly 05–19 UTC, through the cron Worker and `workflow_dispatch` |
| opening-hours     | Sunday 08:00                                 | Sunday 06:00 UTC                                                                  |
| photos            | 1st of the month, 07:00                      | 1st, 05:00 UTC                                                                    |
| graduation        | 1st of the month, 08:30                      | 1st, 06:30 UTC                                                                    |
| semester prefetch | Nightly 22:00–05:00, within a request budget | (none)                                                                            |
| retention         | Daily 04:30                                  | (none)                                                                            |

The new times are the old ones moved to Rome time, so they no longer shift by an hour with daylight saving.

### 7.1 Occupancy

This is a port of `scripts/fetch.py` and `fetch_occupation_names.py`.

**Which days.** It fetches the next 7 days that have data, using the same `fetch_days` rules:

- a day is skipped when every building is closed;
- **the first holiday stops the window.** That's today's behaviour; we keep it and note it.

**For each day:**

1. **Scrape each page once.** `OccupazioniGiornoEsatto.do` is fetched once per distinct `page_code` (MIA, MIB, CRG, LCF, MNI, PCL, …), skipping campuses with no rooms. Each request gets 3 attempts, 2 seconds apart, and a 60-second timeout. Requests are 0.5 seconds apart. A page that fails every attempt isn't requested again for the rest of the run.
2. **Parse the page** on its 15-minute grid starting at 08:00. Course names go through `parse_occupation_name`. Tags are stripped, as today.
3. **Fill the gaps from the REST endpoint** (`maps_rest/.../occupazione/{id}/{date}`), only for rooms:
   - whose page failed, or
   - with no row on a page that loaded, unless the room is `no_schedule`.

   The REST times are merged with the room's existing rows for that day, using today's `merge_rest` rule.

4. **Write one transaction per day:**
   - Replace that day's `occupations` for each room a source answered for, and set `room_days` to `known`.
   - A room whose REST call failed **keeps its previous rows**. Its `room_days` becomes `unknown` only if it had none.
   - A `no_schedule` room with no row on its page is `unknown`, as today.
   - Recompute `content_hash`, and move `changed_at` only if the hash changed.
5. **Look for anomalies**, as today:
   - a page error;
   - a REST failure;
   - more than 5 rooms missing from a page that loaded;
   - a page's booking count dropping below half of the previous run's for the same day, when that was at least 20.

   Each sets the run to `warning` and sends a Telegram alert.

6. **Delete past days** from the window. `fetch_days` keeps the history for retention.

**User-Agent.** Requests keep today's browser-like User-Agent: `fetch.py` notes that PoliMi's firewall blocks script-like clients. **Phase 0 checks that requests from the cluster's Azure IP get through** ([§12](#12-risks)).

### 7.2 Semester prefetch

The hourly job (§7.1) keeps covering the next 7 days with data, unchanged. A second job fills and refreshes everything after that, up to the end of the term.

**Horizon.** From the end of the hourly window to the end of the current term in `terms` (lessons or exam session), or 120 days, whichever comes first. Once the next term's dates are known and it starts inside that range, its days are included too. Days are skipped when every building is closed or a closure covers them. Unlike the hourly window, the prefetch doesn't stop at the first holiday: it skips it and goes on.

**Refresh tiers.** Bookings change most close to the day: exams are scheduled weeks ahead, events days ahead. So days are refreshed less often the further away they are.

| Tier       | Days                             | Refreshed                      | By                   |
| ---------- | -------------------------------- | ------------------------------ | -------------------- |
| hot        | The next 7 days with data        | 05:00, then hourly 07:00–21:00 | Occupancy job (§7.1) |
| near       | Days 8 to 28                     | Daily                          | Prefetch             |
| far        | Day 29 to the end of the horizon | Weekly                         | Prefetch             |
| first fill | Any day never fetched            | As soon as the budget allows   | Prefetch             |

**Budget.** The job runs at night, 22:00 to 05:00 Rome time, away from the hourly runs. Each night it:

1. Lists the due days: never-fetched days first, in date order, then the days whose `fetched_at` is oldest for their tier.
2. Fetches one page per page code per day, about 7 requests per day.
3. Waits 5 seconds between requests. That's the delay PoliMi's `robots.txt` asks for on the manifesti, which the org backend's scraper also uses. Retries and timeouts are the same as the hourly job's.
4. Stops at the night's request budget, 600 by default and changeable in the admin area, or when the night window ends.

**What that costs PoliMi**

- **First fill:** a 14-week term with lessons Monday to Saturday is about 85 days, so about 600 requests. That's one night, about an hour of requests.
- **Steady state:** 21 near days a night (about 150 requests) plus a seventh of the far days (about 60 requests), so about 210 requests a night, about 20 minutes.

**No REST fallback for prefetched days.** The fallback costs one request per room, about 350 per day. A room missing from a page on a prefetched day stays `unknown` until the day enters the hourly window, which uses REST as today.

**It backs off by itself.** A night's run stops with status `warning` after 3 page failures in a row, or on HTTP 429, a 403 or a firewall challenge, and leaves the rest for the next night. The hourly job never waits for it:

- the two jobs never write the same days;
- all requests to PoliMi go through one in-process queue, one at a time, so the two never send requests together;
- the prefetch can be switched off in the admin area without touching the hourly window.

**Manual start.** When a term's dates are published, an admin can start its first fill from the admin area and follow its progress: days fetched, due and failed.

**Phase 0 checks** how far ahead PoliMi's page lists bookings, and whether it answers for dates months away at all. If it lists nothing beyond some point, the horizon stops there.

### 7.3 Opening hours

A port of `fetch_opening_hours.py`. The same checks apply: at least 6 buildings, 1 campus default and 1 holiday period. A page that fails them is rejected and the stored hours are kept.

The page's labels are matched to buildings through `buildings.hours_key`, per campus. Labels that match nothing go in the run summary for an admin to fix.

### 7.4 Photos

A port of `fetch_photos.py`:

1. Resolve each room's photo through `maps_rest/.../syncro/rooms/foto`.
2. Download it, only from `docmanager.polimi.it`.
3. Compare its hash with `photos.sha256`, and write only the photos that changed.

**Today's purge step goes away.** It cleared Cloudflare's cache by hand. Here the ETag changes with the photo, and the cache expiry is long.

### 7.5 Graduation sessions

A port of `fetch_graduation_sessions.py`, which reads a PDF.

**Why it's the riskiest port.** pdfplumber rebuilds tables from text positions, and pdf.js only gives the positions.

**Plan:**

1. Port the plain-text parser (`rows_from_text`) first. It's the existing fallback.
2. Add a small table builder that groups pdf.js text by line and column.
3. Keep every current check: the weekday printed next to each date, the academic year, at least 6 rows, and every campus resolved.
4. Keep the carry-over of last year's sessions.

**Acceptance:** the TypeScript output equals the Python output on the current and previous year's PDFs, saved as fixtures.

**Fallback:** if parity isn't reached, graduation days are entered by hand in the admin area. There are a few dozen a year, and the frontend only uses them for a notice.

### 7.6 Alerts and monitoring

**Phase 1, parity with today:**

- The service sends the same Telegram messages as the scripts do now, with `TELEGRAM_BOT_TOKEN` and `TELEGRAM_CHAT_ID` from Key Vault.
- Gatus checks `GET /readyz`. It also checks that `GET /v1/status` reports `"occupancyFresh": true`, meaning the last successful occupancy run is under 3 hours old between 07:00 and 21:00.

**Phase 2, optional:**

- `/internal/metrics` for the cluster's Prometheus: `aule_job_last_success_timestamp_seconds{job}`, `aule_job_runs_total{job,status}`, request counts and durations.
- An alert rule that sends to the existing Telegram receiver.

The backend's `deployment-proposal.md` shows how. It needs changes in `apps/monitoring`, so it's optional.

## 8. Admin area

**Where:** `https://aule-api.polinetwork.org/admin`, served by the same process. The UI is a Vite + React app; its server routes are under `/admin/api/*`.

**Why on the API's host:**

- the login session is a first-party cookie;
- the public frontend has no login code;
- no token ever reaches the browser.

### 8.1 Login (login server, level 1)

The service is a level 1 integration, as in Auth's `docs/service-integration-guide.md` §2: it signs people in and reads their permissions, but doesn't call the backend or check access tokens. **No code change is needed in Auth.**

**Client registration**

- Registered at `auth.polinetwork.org/applications/new` as "Signs people in".
- Authenticated with **`private_key_jwt`**. The private key goes in Key Vault, mounted only into `aule`.
- Redirect URI: `https://aule-api.polinetwork.org/admin/auth/callback`. A second client with a localhost redirect for development, if the IT team prefers.
- Scopes: `openid profile email offline_access polinetwork:identity`.

**Flow:** authorization code with PKCE, using `openid-client`. The ID token is checked for signature, `iss`, `aud` and `exp`.

**Permissions** come from the `polinetwork_permissions` claim, checked against two new permissions:

- **`aule:read`:** see runs, data, overrides and the audit log.
- **`aule:write`:** edit data, add overrides, start a run. Implies read.

### 8.2 Sessions

**Storage.** The session is a server-side row in `admin_sessions`. Its ID is random and stored only as a hash. The row holds:

- the subject, name, email and permissions;
- the encrypted refresh token;
- `checked_at` and `expires_at`.

**Cookie:** `__Host-aule_admin`, with `HttpOnly`, `Secure`, `SameSite=Lax` and `Path=/`.

**Freshness.** Permissions are re-read every 5 minutes, with the refresh token and UserInfo, as the integration guide asks. A failed refresh or a lost `aule:read` ends the session at once.

This differs from polinet.cc, which keeps permissions for 7 days.

**Absolute lifetime:** 12 hours.

**CSRF.** Every change is a `POST`, `PATCH` or `DELETE` with JSON, and must carry an `Origin` header equal to the API's origin. `SameSite=Lax` covers older browsers.

**Account merges.** The service stores no links to people, only who did what. Per the integration guide's section on account merges, such columns can keep the old subject, so `account-merged` events need no handling.

### 8.3 Pages

| Page                       | Permission   | Content                                                                                                                                           |
| -------------------------- | ------------ | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| Runs                       | read         | `fetch_runs` by job and status; one run's summary in full (pages, counts, REST calls, missing rows, errors); **Run now** needs write              |
| Status                     | read         | Last success per job, data freshness, rooms with an unknown schedule today                                                                        |
| Directory                  | read / write | Campuses, buildings, rooms: fields, flags, features, coordinates on a small map, `hidden`, `hours_key`. Add a room by its PoliMi id               |
| Schedule                   | read / write | One room and one day: bookings with their source (page, REST, override); add a `block` or `hide`                                                  |
| Opening hours and closures | read / write | Resolved hours per building, labels that matched no building, hand-entered rows                                                                   |
| Graduation days            | read / write | Scraped rows, hide one, add by hand                                                                                                               |
| Terms and prefetch         | read / write | Term dates; prefetch progress per term (days fetched, due, failed); nightly budget; switch the prefetch on or off; start a first fill             |
| Courses and professors     | read / write | Search; a course's titles and professors; likely duplicate professors to merge or keep apart; split a wrong merge; edit display names and aliases |
| Audit log                  | read         | Every admin change, with the values before and after                                                                                              |
| Export                     | read         | The directory as JSON in today's `classrooms.json` shape, for backups and for the development seed                                                |

**Audit.** Every write records an `audit_events` row in the same transaction as the change.

## 9. Frontend changes

The frontend keeps its UI and moves its data layer to the new API:

| Area                                     | Today                                                                                          | After                                                                                                                  |
| ---------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------- |
| Directory                                | `/v1/classrooms`                                                                               | `/v1/directory`. Building keys become building ids                                                                     |
| Results, map, closed state, filter hints | 7 day files + `findAvailability` / `closedBuildings` / `campusClosed` / `filterImpact`         | One `/v1/free-rooms` call per change of date, time, campuses or filters, cached by TanStack Query                      |
| Room page timeline                       | Searches the day files                                                                         | `/v1/rooms/{id}/schedule`                                                                                              |
| Favourites                               | `roomWindowStatus` over day files                                                              | `/v1/rooms/status`                                                                                                     |
| "Now" status                             | `roomNowStatus`                                                                                | Stays in the browser, since it depends on the browser's clock. It reads the schedule endpoint's data                   |
| Opening hours, graduation days, photos   | Three endpoints                                                                                | Same, on the new host                                                                                                  |
| Stale-data notice                        | `/v1/occupations` `generated_at`                                                               | `/v1/status`                                                                                                           |
| Course and professor search              | Matches booking text over the 7 loaded days (`classroom-search-data.ts`, `search-results.tsx`) | `/v1/courses` and `/v1/professors`, covering the whole term. A professor link searches by identity rather than by name |

Letting students pick days beyond the next week, now that the data exists, is a product decision for later. The API is ready for it.

`src/app/config.ts` points `API_BASE` at `https://aule-api.polinetwork.org`. The switch can ship in steps ([§11](#11-implementation-plan), phase 6), and each step can be reverted on its own.

**Trade-off.** Today results update instantly as the time slider moves, because everything is local. With the API, each new window is a request: about 50–150 ms through Cloudflare, less when cached.

**Plan:**

1. Debounce the slider.
2. Keep the previous result on screen while the next one loads.
3. Prefetch the next 15-minute steps.

If that still feels slow, `/v1/days/{date}/occupations` lets the browser compute the current window locally as a fallback, using `packages/contract` and the same domain functions shipped as a package.

## 10. What we need from IT

| #   | Item                              | Details                                                                                                                                                |
| --- | --------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------ |
| 1   | Database                          | Database `aule` and user `aule` on `postgres-service.postgres`. Extensions: none                                                                       |
| 2   | Key Vault secrets in `kv-pn-apps` | `postgres-aule-password`, `aule-oidc-private-jwk`, `aule-session-secret` (encrypts refresh tokens), `aule-telegram-bot-token`, `aule-telegram-chat-id` |
| 3   | Login app                         | Registered as in [§8.1](#81-login-login-server-level-1); its client id sent to us                                                                      |
| 4   | Permissions                       | `aule:read` and `aule:write`, attached to a role for Aule's admins                                                                                     |
| 5   | DNS                               | `aule-api.polinetwork.org` routed through the `k3s01` tunnel to Traefik                                                                                |
| 6   | Secret store                      | Namespace `aule` added to `kv-pn-apps`'s allowed namespaces (`infrastructure/secret-stores/cluster-secret-stores.yaml`)                                |
| 7   | Review of our `polinetwork-cd` PR | Described below                                                                                                                                        |
| 8   | GHCR                              | `ghcr.io/polinetworkorg/aule-api` published by this repository's workflow, which needs `packages: write`                                               |

**The `polinetwork-cd` PR** (we write it; you review it):

- **`apps/aule/`:**
  - `namespace.yaml`
  - `external-secret.yaml`
  - `deployment.yaml`: one replica, `RollingUpdate` with `maxSurge: 1` and `maxUnavailable: 0`, requests of 20m CPU and 192 Mi memory, limit of 512 Mi, probes on `/livez` and `/readyz`, `TZ=Europe/Rome`
  - `service.yaml`
  - `ingress.yaml` for `aule-api.polinetwork.org`
  - `middleware.yaml`: rate limits and a 64 KiB body limit
  - `network-policy.yaml`: ingress from Traefik and Gatus only
  - `kustomization.yaml`
- **`clusters/k3s/apps/aule.yaml`:** a `ResourceSet` modelled on `polinetcc.yaml`, depending on `postgres`, the secret stores, storage and Traefik. Plus its entry in `clusters/k3s/apps/kustomization.yaml`.
- **Image automation:** an `aule-api-image` `ResourceSetInputProvider` in `infrastructure/image-automation/image-providers.yaml`, and the GHCR package webhook.
- **Gatus:**
  - `aule-api.polinetwork.org/readyz` and `/v1/status` in `endpoints-public.yaml`;
  - `aule.polinetwork.org` too, if you want the frontend on the status page.

**Database migrations.** They run at startup under an advisory lock, before the pod reports ready. During a rollout the old pod keeps serving, so every migration must work with the previous release (add first, remove in a later release). This is the approach in the backend's `migrations.md`, simplified because this database is small and has one writer.

## 11. Implementation plan

Each phase ends with something working and reviewable. The live site keeps using `api.poliaule.com` until phase 6.

| Phase                              | Work                                                                                                                                                                                                                                                                                                                                                                                                                                    | Done when                                                                                                                                                                                      | Size |
| ---------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---- |
| **0. Approvals and checks**        | IT review of this document. Provisioning from §10. **From a pod in the cluster:** fetch one occupancy page, one REST call, the opening-hours page and one photo, with today's headers. Check how far ahead PoliMi's occupancy page lists bookings, and what the booking detail page (`idrichiesta`) shows about professors. Save fixtures: one occupancy page per page code, the opening-hours page, the graduation PDFs                | Review answered; PoliMi reachable from the cluster (or a decision on what to do if not); fixtures committed                                                                                    | S    |
| **1. Skeleton**                    | `api/` package: Hono app, config validated with Zod, pino, `/livez` and `/readyz`, Drizzle schema for §4, first migration, `db:seed` from `data/classrooms.json`, Dockerfile (Node 24 Alpine, amd64 + arm64), GitHub workflow building and pushing to GHCR, `compose.yaml` with Postgres 17 for local work and tests                                                                                                                    | `docker compose up` + `pnpm --dir api dev` serves `/v1/directory` from a seeded database; image builds for both architectures                                                                  | M    |
| **2. Occupancy job and index**     | Parsers in `api/src/sources/` with tests on fixtures; the job ([§7.1](#71-occupancy)); the course and professor index filled during each run, with the rebuild job ([§4.3](#43-courses-and-professors)); `fetch_runs`; Telegram alerts; advisory locks; the shared PoliMi request queue. **Parity:** a script runs `scripts/fetch.py` and the new job for the same days and compares bookings per room (same times, same course fields) | Parity on 5 weekdays across all page codes, or every difference explained                                                                                                                      | L    |
| **3. Other jobs and prefetch**     | Opening hours (with `hours_key` matching), photos, graduation days and terms (parity on the PDF fixtures, or the manual fallback), retention. The semester prefetch with its tiers, budget and back-off ([§7.2](#72-semester-prefetch))                                                                                                                                                                                                 | Each job's output matches today's file, apart from the deliberate building-id fix. A first fill of the current term completes within one night's budget on the fixtures' request timings       | L    |
| **4. Public API**                  | `api/src/domain/` with the moved tests, read model with the day cache, every `/v1` endpoint (courses and professors included), ETags and cache headers, problem+json, OpenAPI and `/docs`, `/v1/status`. Tests comparing `/v1/free-rooms` with today's `findAvailability` on the same data                                                                                                                                              | Same rooms, order and statuses as the current frontend for a grid of windows on the fixture data                                                                                               | M    |
| **5. First deploy and admin area** | The `polinetwork-cd` PR; deploy; jobs run in production, in parallel with nothing depending on them yet. Admin login, sessions, the §8.3 pages, audit. The prefetch starts in production only after a week of clean hourly runs, at a low budget first                                                                                                                                                                                  | A week of production runs with no unexplained warnings; one term prefetched; an admin can sign in, see runs, start one, edit a room and add an override; a user without `aule:read` is refused | L    |
| **6. Frontend switch**             | (a) Directory, opening hours, graduation days, photos and status from the new host. (b) Results, map and filter hints from `/v1/free-rooms`. (c) Room page and favourites from the schedule and status endpoints. (d) Course and professor search from `/v1/courses` and `/v1/professors`. Then remove the frontend's copy of the rules                                                                                                 | Each step shipped and checked in the browser (desktop and 390 px, it and en); `pnpm test`, `lint` and `build` pass                                                                             | M    |
| **7. Cleanup**                     | Delete `workers/`, the Python scripts, `requirements.txt`, the `fetch-*.yml` workflows and `data/opening-hours.json`. Keep `data/classrooms.json` only as the development seed (refreshed from the admin export), or drop it. Update `README.md` and mark `backend-migration.md` and `docs/upstream/` as historical. Publish the API docs for students                                                                                  | Nothing in the repository points at `api.poliaule.com` or R2                                                                                                                                   | S    |

**What can run in parallel:**

- 2 and 3 can be developed side by side once 1 is done.
- 4 needs only the schema from 1, since it can test on seeded data, so it can run alongside 2 and 3.
- 5 needs 1 to 4.
- 6 needs 5.

**Testing at every phase**

- **Unit tests:** parsers on fixtures, and the domain functions.
- **Integration tests:** against a real Postgres from `compose.yaml`, covering migrations from empty, a job writing a day, overrides, and the read-model rebuild.
- **CI:** the GitHub workflow runs lint, type checks, both test suites and the image build on every PR.

## 12. Risks

| Risk                                                                                        | Impact                                                | Mitigation                                                                                                                                                                                                                                           |
| ------------------------------------------------------------------------------------------- | ----------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| PoliMi's firewall (AWS WAF) treats the cluster's Azure IP differently from GitHub's runners | No occupancy data                                     | Checked in phase 0, before writing code. Fallbacks, in order: different headers or a lower rate; routing PoliMi requests through a different egress; Playwright as in the backend's `scripts/polimi-courses` (heavy on a 2-vCPU node, a last resort) |
| The graduation PDF can't be parsed reliably without pdfplumber                              | No graduation notices                                 | Enter them by hand in the admin area ([§7.5](#75-graduation-sessions))                                                                                                                                                                               |
| One node: a cluster outage takes the API down                                               | The site shows no data                                | The same applies to every PoliNetwork service. Cloudflare can serve cached responses during short outages (`stale-if-error`); the frontend already keeps the last data it loaded                                                                     |
| Shared Postgres: a slow query from Aule affects other apps                                  | Org-wide slowness                                     | Small dataset, read model in memory, a statement timeout on the `aule` role (e.g. 5 s), jobs write in small transactions                                                                                                                             |
| PoliMi notices or limits the nightly prefetch                                               | Prefetch blocked; at worst the hourly job blocked too | 5 seconds between requests, a nightly budget, automatic stop on 429, 403 or a challenge, one request at a time across jobs; the prefetch can be switched off on its own, leaving the hourly window as today                                          |
| Far-off days change after we fetched them                                                   | Stale bookings weeks ahead                            | Refresh tiers; `fetchedAt` returned with every day; the hourly window stays as fresh as today                                                                                                                                                        |
| Professors with the same name, or one name written two ways                                 | Wrong or split timetables                             | No automatic merges; the admin area lists likely duplicates; merges are reversible                                                                                                                                                                   |
| A query per slider move feels slower than today                                             | Worse UX                                              | Debounce, prefetch, keep the previous result, edge caching; local computation from the bulk endpoint as a fallback ([§9](#9-frontend-changes))                                                                                                       |
| Parser port changes results in small ways                                                   | Rooms wrongly free or busy                            | Parity checks in phases 2–4 against the Python scripts and today's frontend logic                                                                                                                                                                    |
| Hand edits drift from PoliMi over time (a room renamed or removed at PoliMi)                | Stale directory                                       | The occupancy run reports page rows for room ids not in the directory, and directory rooms missing from every page. The admin Status page lists both                                                                                                 |

## 13. Questions for the reviewers

1. **Hostname:** is `aule-api.polinetwork.org` fine?
2. **Egress:** does the cluster have a stable egress IP, and does anything (NSG, a policy) restrict pods' outbound HTTPS? Is there an existing pattern for third-party sites that rate-limit or block datacenter IPs?
3. **Photos:** is storing the photos (58 MB today) as `bytea` in the shared Postgres fine?
4. **Database:** do you allow a per-role `statement_timeout`? Should migrations run at startup (as proposed), or as a separate pre-deploy step like the backend's `db:deploy`?
5. **Login:** `private_key_jwt` or a client secret? One client with a localhost redirect, or a separate development client?
6. **Monitoring:** are Telegram messages from the service plus Gatus enough for now, or do you want Prometheus metrics from the start?
7. **Rate limits:** do 10 requests per second per IP, with bursts of 100, fit the rest of the cluster's limits?
8. **Telegram:** should Aule's alerts go to the same chat as the cluster's alerts, or to their own?
9. **Prefetch:** is a nightly job of 200 to 600 requests to PoliMi, 5 seconds apart, acceptable from the cluster's IP? Is there an agreement with PoliMi, or a contact there, we should tell about it?
