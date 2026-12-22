# Agent instructions

See [README.md](README.md) for setup, commands and structure.

## Pull requests

- Never make a PR unless the developer explicitly asks you to do so.
- Conventional commit titles, plain language: `fix(web): new threads no longer spike CPU`.
- Body: the problem in a sentence or two, then how you fixed it. In Verification, list your proof (including ephemeral repro output or captures); End with the model and harness that did the work.
- UI changes need before/after images; motion or timing needs a short video. Upload PR evidence to GitHub—never commit PR-only screenshots or assets.
- One request is one PR. Split only when asked.
- When babysitting: in T3code, call `watch_pull_request` and end your turn. Do not poll or sleep. Verify each bot finding against the source, fix real ones, dismiss false positives with a written reason. Stay quiet when nothing is new; stop when bots are green on the latest commit.

## Docs

- [docs/product-spec.md](docs/product-spec.md): multiple campuses: product spec
- [docs/technical-spec.md](docs/technical-spec.md): multiple campuses: technical approach
- [docs/roadmap.md](docs/roadmap.md): multiple campuses: roadmap
- [docs/migration.md](docs/migration.md): migration notes
- [docs/upstream/architecture.md](docs/upstream/architecture.md): PoliAule upstream: architecture
- [docs/upstream/api.md](docs/upstream/api.md): PoliAule upstream: public data API
- [docs/upstream/frontend.md](docs/upstream/frontend.md): PoliAule upstream: frontend
