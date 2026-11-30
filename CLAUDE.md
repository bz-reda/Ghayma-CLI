# CLAUDE.md — CLI (Ghayma-CLI)

> **Source of truth — Ghayma-Architect.** Before changing platform behavior, read the relevant page in the Ghayma-Architect repo (sibling folder `Ghayma-Architect/`); update it in the same work-cycle after merging a behavior change. Every PR here carries the `Ghayma-Architect updated / not needed` checkbox.

## Project

The Ghayma CLI (`ghayma`): a Go CLI for deploying and managing apps on Ghayma. Cobra for commands, promptui for prompts. Go module `paas-cli`. **The repo is public**: nothing internal (hosts of private systems, tokens, incident detail) goes into code, comments, tests or PRs.

## Rules that always apply

The workspace root `CLAUDE.md` holds the full version. In short:
- Customers run this binary against production. Discovery → plan → the maintainer's approval → phased commits; small copy fixes skip the ceremony.
- Work in a worktree cut from a fresh `origin/main`, one session per worktree. One PR for the change; the maintainer merges. Never push to `main`, never merge, **never push a `v*` tag** (a tag is a public release; the maintainer cuts them, and often tags himself: check the releases before assuming a version is free).
- A command that ships needs its page in `../Docs/content/cli/` in the same cycle.
- No `Co-Authored-By` or AI attribution in commits, PRs or repo content.

## Build and test

```bash
make build              # ./ghayma with version/commit/date ldflags
go build -o ghayma .    # quick build without ldflags
gofmt -l .              # must print nothing
go vet ./...
go test ./...
make release-all        # cross-compile into dist/ (linux, darwin: amd64 + arm64; windows: amd64)
```

CI (`test.yml`, GitHub-hosted): gofmt and `go vet` on Linux, `go test ./...` on ubuntu, macos and windows. `go.mod` says Go 1.25 while the workflows pin `go-version: '1.24'` and rely on the toolchain download.

**Release**: pushing a `v*` tag runs `release.yml`, which builds `dist/ghayma-<os>-<arch>[.exe]` and attaches them to a GitHub release. The install scripts are served by the Dashboard (`dash.ghayma.cloud/install.sh`, `install.ps1`, in `../Dashboard/src/app/`).

**Test conventions**
- Exit goes through `failf` / `exitFn`, and prompts through `*Fn` variables, so a test runs without a TTY. Ctrl-C and Ctrl-D must abort (`isCancel`).
- A test that needs a home directory sets `HOME` **and** `USERPROFILE`, and clears `GHAYMA_CONFIG` and `GHAYMA_API_HOST` (`cmd/home_fixture_pin_test.go`).
- `cmd/branding_test.go` scans the non-test source for names that must not appear.
- Windows: any path that leaves the OS (tar entries, manifest `root_directory`) goes through `filepath.ToSlash`.

## Architecture

**Entry point:** `main.go` calls `cmd.Execute()`. Each file in **`cmd/`** registers a top-level command or a subcommand group on `rootCmd`:

- `root.go` — root, `version`, the ldflags vars
- `login.go`, `logout.go`, `register.go`, `whoami.go`, `token.go` (`token create|list|revoke|rotate`)
- `init.go` (writes `.ghayma.json`; `--no-site` makes a project with no site yet), `link.go` / `link_manifest.go` (attach a directory, or a whole workspace, to an existing project), `project.go` (ownership transfer), `delete.go`, `status.go`
- `deploy.go` (+ `deploy_builder.go`, `deploy_connect.go`) — tarball upload and the polling loop; `--site`, `--image`, `--no-connect`; `docker.go` — `docker push` for `deploy --image`; `promote.go` — ship the image one site runs onto another; `rollback.go`, `logs.go`
- `site.go` — `site create|list|use|scale`; `site_environment.go` — `site environment|inherit-env`; `site_protection.go` — `site protection|visitors|bypass` (a bypass token is printed once)
- `env.go`, `env_pull.go`, `env_delete.go` — `env list|set|delete|import|pull`
- `db.go` (+ `db_resize.go`, `db_logs.go`, `db_mode.go`, `db_sites.go`) — `db create|resize|list|info|credentials|stop|start|delete|logs|mode|sites`; Valkey is a db type (`valkey_refusals.go`)
- `storage.go` — `storage create|list|info|credentials|expose|unexpose|delete`
- `auth.go` — `auth create|list|info|config|users|stats|rotate-keys|delete`
- `connections.go`, `connections_rotate.go`, `connect.go` — `connections`, `connections rotate`, `connect` / `disconnect <database|bucket|auth> <name>`; `connect_local.go` — `connect --local`: a tunnel with loopback listeners in front of each database, and the site's env vars written with those addresses
- `access.go` / `access_render.go` — `access <kind> <name>` plus `add|rotate|allow|revoke`: named principals that reach a database or bucket from outside Ghayma; the credential is printed once
- `cron.go` — `cron list|runs|trigger`; `domain.go`; `points.go` (+ `*_points.go`) — the points meter and per-resource costs
- Helpers: `manifest.go`, `projectconfig.go`, `nosite.go`, `site_choice.go`, `attach.go`, `deprecation.go` (warnings throttled to once a week), `marketplace_errors.go`

Hidden, kept for old scripts: `site add`, `domain add|remove`, `env remove`, and `db rotate` / `storage rotate`, which only point at `connections rotate`. Linking a database or bucket to a project is removed on purpose and pinned by `cmd/db_storage_link_removed_test.go`.

**`internal/api/`**
- `client.go` — the API client; every call goes through `authRequest()`. **Every 401 maps to `ErrUnauthorized`** ("session expired or revoked — run: ghayma login").
- `transport.go` — dials all the host's addresses at once with a short timeout; when every one fails it re-resolves over DNS-over-HTTPS and caches the address that worked for a day. Some ISPs cannot reach part of Cloudflare's edge: keep this path working.
- `tar.go` — the deploy tarball. Always skipped: `node_modules`, `.next`, `.git`, `.turbo`, `dist`, `.env*.local`. User rules come from `.ghaymaignore`, then the legacy ignore file, then `.dockerignore`; a rule cannot bring a skipped name back, and build-critical files (`alwaysUploaded`) are sent even when ignored.
- `tunnel*.go` — the WebSocket tunnel behind `connect --local`.

**`internal/config/config.go`** — the CLI's own config at `config.Path()`: `GHAYMA_CONFIG` when set, else `~/.paas-cli.json` (token, api_host, user_id, email). API host: `GHAYMA_API_HOST`, then the file, then `https://api.ghayma.tech`.

## Key patterns

- **Login stores a long-lived `gh_` personal access token**, one per machine, exchanged for the 7-day dashboard session; a new login replaces it. If minting fails, the CLI keeps the 7-day session.
- **Two files are both named `.ghayma.json`**: the per-app project config, and a **workspace manifest** at a monorepo root with `sites[]` (`site_id`, `site_slug`, `root_directory`, `upload: app|workspace`, `builder: auto|dockerfile`, `crons`). `isManifest` tells them apart by shape.
- **Deploy resolves its target** (`resolveSiteContextLive`) in this order: the app's `.ghayma.json` in the current directory, then a root manifest (`--site`, the only site, or a prompt), then this directory's entry in an ancestor manifest. The old turbo scan runs only when none of those is found.
- **A workspace root must declare its packages**: `turbo.json`, a `pnpm-workspace.yaml` with `packages:`, or a `package.json` with `workspaces`. A bare `pnpm-workspace.yaml` is not a monorepo.
- **A project can have no site.** `init --no-site` and `link --no-site` are valid, and the first deploy creates `main`. Before refusing for a missing site, confirm against the API: a config file alone can be out of date.
- **`--prod` is a warned no-op.** A deployment is production when its target site is a production site.
- **Env vars** can be inherited from the project's default site: the listing's `env_vars` are the site's own rows (what the replace-all PUT takes), `vars` is the resolved ladder. `env delete` uses the per-key DELETE and falls back to read-modify-write.
- **Legacy file names are read, never written**: an existing project's old config and ignore files still work as a fallback. Remove a legacy fallback when you come across it, once nothing still uses it, and say in the PR how you know. What cannot be checked from here counts as possible use (the old config file may still sit in a customer's project folder): leave that one and say so.
- Version info is injected with `-ldflags` (`Makefile`).
- `docs/superpowers/plans/` holds dated plans, not the current design.
