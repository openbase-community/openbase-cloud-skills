---
name: openbase-deploy
description: Use this skill when deploying an app to Openbase Cloud (the PaaS): connecting a GitHub repository, push-to-deploy for backend and frontend, managing config vars and secrets, adding hostnames/domains, or inspecting apps, logs, releases, usage, and spend with the `openbase` CLI or the web dashboard.
version: 1.0.0
---

# Deploy with Openbase Cloud

Openbase Cloud is a Heroku-style platform (PaaS). You connect a GitHub repository to an app; pushing to the connected branch builds and deploys it. You manage everything from the web dashboard at [app.openbase.cloud](https://app.openbase.cloud) or from the terminal with the `openbase` CLI. Both talk only to the Openbase Cloud API over HTTPS — there is no infrastructure to run yourself.

## Mental model

- **App** — a deployed backend and/or frontend, addressed by name.
- **Deploy (release)** — one build+release of an app. Triggered by a push to the connected GitHub branch (or re-run from the dashboard). Each deploy produces a numbered release you can inspect or roll back to.
- **Config vars / secrets** — environment variables for the app. Secret values are write-only: you can set them, but they are never displayed back.
- **Collaborator** — a user invited to an app. A Django app is shared with its whole server pool: collaborators can deploy and manage config vars/secrets for the pool's apps. A Next.js or static site app is shared on its own: collaborators can deploy it, read its logs and manage its config vars, while its settings, repository and domains stay with the owner. Only the owner manages collaborator access (`openbase access`, or the pool page in the dashboard).
- **Hostname** — a domain the app serves on (an Openbase subdomain by default; custom domains can be added).
- **Usage / spend** — deployments accrue metered spend against your account's monthly limit; see `openbase usage` or the dashboard.

## Deploy an app

1. **Create the app and connect GitHub** from the dashboard: choose the repository and the branch to deploy from (commonly `main`).
2. **Set config vars and secrets** for the app before the first deploy if the app needs them (database URL, API keys, etc.).
3. **Push to the connected branch.** Openbase builds the backend and, if the app has a frontend, builds and publishes the frontend assets, then releases.
4. **Wait for the exact commit to finish** using `openbase releases wait`. The authoritative syntax and rollout semantics live in the [user-facing releases command documentation](https://docs-cloud.openbase.cloud/commands/releases/); do not duplicate them in this skill.
5. **Add a custom hostname** from the dashboard if you don't want the default Openbase subdomain.

Backend and frontend both deploy from the same GitHub push — there is no separate manual publish step and nothing to build or upload from your laptop.

## Shared server pools (several Django apps on one server)

A server pool hosts several Django apps. They do not deploy separately: every deploy of any app rebuilds one shared image containing every app on the pool, re-resolves all of their dependencies, runs `manage.py migrate` once, and restarts the whole pool. Each run takes roughly ten minutes, and a failure blocks every app on the pool, not only the one you deployed. Read this before adding an app to a pool or deploying to one.

- **Pin dependency upper bounds in every app package** (`"somelib>=1.4,<2"`). The image re-resolves on every build, so an unpinned dependency picks up a new major release the next time anyone deploys anything to the pool, and one app's import error then fails the deploy for all of them.
- **A failing deploy is usually not your app.** When the run fails at the deploy (migrate) step, read the traceback with `openbase logs -a <app> --errors -n 60` before doing anything else. The failing import is often another app's package. Fix it in that app's own repository (pin the dependency it drifted on), then redeploy. Never just retry: the same build fails the same way, and every failure sends failure emails and error-tracker alerts.
- **Queue one run at a time.** Connecting a repository or adding a hostname already queues a config sync. Wait for its outcome with `openbase releases -a <app>` instead of queuing a manual deploy behind it.
- **Django apps get no default hostname.** Add one in the dashboard. On a pool whose DNS Openbase manages, only the generated Openbase names are accepted (the dashboard offers them); use a custom domain only on a pool with manual DNS. Until a run applies the hostname, requests to it return HTTP 400 (the host is not yet in `ALLOWED_HOSTS`).
- **Config vars and secrets are shared by every app on the pool.** Before adding an API key, check whether the pool already has one (`openbase config get -a <another app on the pool> KEY`), and prefix keys that must differ per app with the app's name.
- **Each app's URLs mount under `/api/<package name>/`**, and `/` on a hostname serves only a frontend attached to the app. A Django-only app is reached at `https://<hostname>/api/<package name>/`.

## `openbase` CLI

Install and sign in:

```bash
pip install openbase-cli        # provides the `openbase` command
# or: uv tool install openbase-cli
openbase login                  # shared login with openbase-coder
openbase whoami                 # signed-in email
```

Login is shared with the `openbase-coder` CLI — signing in with either signs you in for both, storing credentials in `~/.openbase/auth.json`.

Address an app with `-a/--app <name>`, or set `OPENBASE_APP` in your environment.

```bash
openbase apps                   # list your apps
openbase ps -a my-app           # current status (alias: status)
openbase logs -a my-app         # recent logs
openbase logs -a my-app --tail  # stream new lines (Ctrl-C to stop)
openbase config get -a my-app KEY           # one var's value (ALWAYS prefer this)
openbase config -a my-app --confirm         # ALL config vars (secret values hidden)
openbase config set -a my-app K=V           # set plaintext vars, redeploys
openbase config set --secret -a my-app K=V  # set write-only secrets
openbase access -a my-app                   # pool owner + collaborators
openbase access add -a my-app a@b.com       # invite a collaborator (owner)
openbase access remove -a my-app a@b.com    # remove/revoke (owner)
openbase releases -a my-app     # recent deploys
openbase open -a my-app         # open the app in your browser
```

Account, projects, and workspaces:

```bash
openbase account                # balance, subscription
openbase usage                  # this month's spend and limits
openbase projects               # your Openbase Cloud projects
openbase workspaces             # your cloud dev workspaces (devspaces) and status
```

Add `--json` to most commands for scripting. Anything not covered by a first-class command can be run against the Coder CLI via `openbase coder <args>`.

## Configuration

| Variable | Purpose | Default |
| --- | --- | --- |
| `OPENBASE_APP` | Default app for `-a` | — |
| `OPENBASE_API_URL` | Override the Openbase Cloud base URL | `https://app.openbase.cloud` |
| `OPENBASE_HOST` | Alias for `OPENBASE_API_URL` | — |

## Troubleshooting a deploy

- **Deploy didn't start after a push** — confirm the app is connected to the right repository and branch, and that the push landed on that branch.
- **Build failed** — on a shared server pool, see "Shared server pools" above first. Otherwise inspect `openbase releases -a <app>` or wait for the exact commit with `openbase releases wait`; its failure summary reports the release error. For a Django app, `openbase logs` contains application runtime logs, not build progress. For a Next.js app, a failed release names its build number and `openbase logs -a <app> --build latest` (or `--build <number>`) prints that build's log. Backend build failures are usually a missing dependency; frontend failures are usually a wrong build command, app root, or output directory in the frontend settings.
- **App runs but returns errors** — check `openbase config get -a <app> KEY...` for the config vars you expect (missing keys are reported and exit non-zero), and the runtime logs.
- **Frontend loads but can't reach the API / CORS errors** — the frontend is pointed at the wrong API origin or a hostname isn't attached; check the app's hostnames in the dashboard.
- **Deploy blocked or throttled** — check `openbase usage`; you may have hit the monthly spend limit.

## Safety

- Never paste secret values into shared logs or chat. `openbase config` hides secret values by design; keep it that way.
- Fetch config vars by key with `openbase config get KEY...` instead of listing everything. The full listing dumps every plaintext value in one output and therefore prompts for confirmation (`--confirm` skips it; non-interactive runs without it currently emit a deprecation warning and will become an error); an accidental paste or shell substitution of a `get` bounds the exposure to the keys you asked for.
- Never compose an outbound message (Slack, PR comment, email, webhook) as an inline double-quoted shell string containing command output or backticks — Markdown backticks execute as command substitution. Write the body to a file first and send from the file.
- Rolling back or re-deploying is safe and reversible. Deleting an app or its data is not — confirm before destructive dashboard actions.
