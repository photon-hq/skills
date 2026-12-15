---
name: photon-template
description: >
  Package an existing agent or build a new one into a published Photon template on
  photon-comm/template-registry. Use whenever someone wants to turn an agent into a Photon
  template, write or debug photon.jsonc or @photon-ai/template check errors, configure template
  hosts (Railway, Vercel, or Run it yourself) for the catalog, or submit, update, or fix a
  templates/<name>.json registry pull request. Pair with the photon skill for Photon 2.0 API
  calls, webhooks, and event streams.
license: Apache-2.0
metadata:
  author: photon-hq
  version: '1.0.0'
---

# Photon Template

A **Photon template** is a public GitHub repository with a root `photon.jsonc` file. Once listed via
`photon-comm/template-registry`, Photon maintains a reviewed read-only mirror in `photon-comm` so
any user can deploy the agent to **Vercel**, **Railway**, or locally with **Run it yourself** from
`https://app.beta.photon.codes/project/new?template=<name>`.

**Pair with the `photon` skill for Photon 2.0 agent code** (API calls, webhook verification,
Socket.IO event streams, channels). If the `photon` skill is not installed, ask before installing it
with `npx skills add photon-hq/skills --skill photon`, or fall back to the Photon 2.0 docs index at
`https://photon.codes/docs/beta/llms.txt` (or Beta docs MCP `https://photon.codes/docs/beta/mcp`).

## Route by job

| The user wants to | Do |
| --- | --- |
| Package an existing agent into a Photon template and list it | Follow **Workflow** below (start at Step 1; keep their existing agent logic) |
| Build a brand-new Photon template from scratch | Follow **Workflow** below (Steps 1–5) |
| Write, edit, or debug `photon.jsonc` (fields, examples, artwork, errors) | Read [references/manifest.md](references/manifest.md) |
| Submit a template, release a new version, fix Registry CI, move, or delist | Read [references/publishing.md](references/publishing.md) |

## Workflow

Do local inspection, file creation, and validation yourself. Don't hand the user a tutorial or
lecture them on schema rules.

### 1. Inspect the repo first (look before asking)

Before asking questions, run read-only checks on the workspace: directory layout, language and
package manager, lockfiles, `Dockerfile`, HTTP server vs Socket.IO entry point, env vars read by the
code, `.gitignore`, `LICENSE`, `git remote -v`, and any existing `photon.jsonc`.

Infer sensible defaults from what is already there, and ask **only** for decisions the repo cannot
answer, in plain language:

1. **Template `title` and permanent `name`** (3–63 lowercase alphanumeric + hyphens; warn once that
   `name` cannot be changed after listing). Wait to finalize `name` until publishing if they are
   still prototyping.
2. **Channels to support**: default to `imessage` (`shared` + `dedicated` lines). Also supported:
   `whatsapp_business`, `telegram`, `sms`, `email`, and `whatsapp_personal`. `whatsapp_personal` is
   not enabled on all projects yet (the `photon` skill treats it as not released), so add it only
   when the user asks for it.
3. **Where users should run it**:
   - **Webhook delivery** → **Vercel**, **Railway**, or **both** (`hosts` key order sets the default).
   - **Stream delivery** (Socket.IO, no public URL) → **Railway**.
   - **Local only** → omit `hosts`. Every template also offers **Run it yourself** automatically.
4. **User-supplied settings (`vars`) and open-source `license`** (such as `MIT` or `Apache-2.0`), if
   not already obvious from the repo.

### 2. Package the repo and write `photon.jsonc`

Read [references/manifest.md](references/manifest.md) for examples and exact rules. Start minimal:
only include required fields, `license`, `hosts` (if cloud-hosted), `bindings`, needed `vars`, and
`selfRun` (`links.source` is optional: omit it, point to this repo, or credit an upstream
open-source project). Do not pile on optional fields unless useful.

Ensure the agent and repository satisfy these contracts:

- **Webhook templates (Vercel and/or Railway):**
  - Handle `POST` at `delivery.path` with **no redirects**.
  - Bind `photon.webhook.secret` (required for **both** Vercel and Railway: Photon only creates the
    webhook when this is bound) and set `"signature": "standard-webhooks"`.
  - Verify Standard Webhooks signatures on the **raw** body (`verifyWebhook` from `@photon-ai/api`
    or `verify_webhook` from Python package `photonhq-api`, imported as `photon_api`). Never require
    legacy `x-spectrum-*` headers.
  - Answer `webhook.ping` (and unrecognized event types) with `2xx` within **5 seconds**.
  - **On Railway**, bind the HTTP server to `0.0.0.0` and read `PORT` from the environment (do not
    declare `PORT` in `bindings` or `vars`).
- **Stream templates (Railway):**
  - Bind `photon.project.id` and `photon.project.secret`, and connect to Photon's Socket.IO stream
    within 10 minutes of startup.
  - If a stream template also runs an HTTP server (for `/health` or a framework/admin API),
    authenticate all non-health routes (for example with a generated secret using
    `generate: { "type": "random" }`) and default local binds to `127.0.0.1` so HTTP callers cannot
    bypass `photon.owner.phones` or conversation isolation.
- **Photon 2.0 & env defaults:**
  - Send `Photon-Version: 2026-07-01`, use idempotency key `reply:<message id>`, and treat inbound
    content as untrusted data. By default, answer only `sentBy.kind === "human"` to prevent
    self-echo and accidental loops (on `email`, `sentBy.kind` is always `human`, so it does not
    catch autoresponders: add recipient rules, a narrow trigger, and rate limits).
  - If intentionally building same-project agent-to-agent messaging, still skip self: after
    narrowing the message's `platform` and `sentBy.platform`, compare `sentBy.id` with
    `receivedBy.id` when `receivedBy` is present (narrow its `platform` too), and `sentBy.id` or
    `sentBy.handle` with your own agent's identity when `receivedBy` is omitted, such as in group
    chats. Enforce an explicit peer allowlist plus turn or rate limits. When more than one of your
    agents can answer the same message, put the answering agent's ID in the idempotency key (e.g.
    `reply:<agent id>:<message id>`): keys are scoped to the project, so a second agent sending
    `reply:<message id>` with its own `senderId` gets `422 IDEMPOTENCY_KEY_REUSED`.
  - Verify sender authorization or allowlist checks **before** inbound side effects such as
    marking messages read, mutating conversation state, or downloading attachments.
  - Default `photon.api.url` (root origin, **no `/v1`**) to `https://api.photon.codes`, and accept
    plain/CSV handles locally if you use `format: "json"`. When `photon.owner.phones` is empty
    (dedicated line or lineless channel), general-purpose assistants may answer everyone, whereas
    privileged or personal agents (such as local/container-running agents) should fall back to
    runtime pairing or require explicit local owner configuration rather than silently dropping
    messages.
- **Thin, reproducible, auditable repo:**
  - You do **not** need to clone an upstream open-source project's source code into the template repo.
    Use `hosts.railway.build: { "type": "image", "image": "<image>@sha256:<64-hex>" }` (just
    `photon.jsonc` and a `README.md`) **only** when that prebuilt, auditable public image already
    connects to Photon (stream or webhook `delivery.path`) and reads your `bindings` env vars. If
    the upstream image does not speak Photon yet, wrap it in a thin `Dockerfile` that installs the
    Photon integration or plugin (like `photon-comm/openclaw-photon`).
  - Pin every Railway container image (`hosts.railway.build.image`, or every pulled `Dockerfile`
    `FROM` line directly on `FROM`, never via `ARG`) with a **multi-arch** lowercase
    `@sha256:<64-hex>` digest that includes `linux/amd64` (see
    [references/publishing.md](references/publishing.md#multi-arch-docker-digests)).
  - Commit lockfiles for every recognized dependency manifest in deploy scope (for Railway
    `dockerfile` builds, inside `rootDirectory`; thin image-only repos with no manifests need none).
  - Ignore `.env`, `.env.*`, and `.photon/` while keeping `.env.example` tracked (`!.env.example`),
    avoid opaque black-box images/packages whose source and build cannot be audited, and never
    download or execute unpinned external code in builds (`Dockerfile`, cloud deploys) or agent
    runtime (`curl ... | sh`, cloning repos, unverified binary downloads). Local **Run it yourself**
    setup scripts may offer to install well-known official host prerequisites (such as Claude Code,
    Homebrew, Docker, or Node) only after showing the source and command and getting explicit user
    confirmation, never silently by default, and never from unknown third-party domains.

### 3. Write the Run it yourself guide

Every template offers **Run it yourself**, where Photon gives the user's coding agent the mirror
URL, `selfRun.guide` (default `README.md`), `selfRun.envFile` (default `.env`), non-secret `vars`
values, and Photon CLI commands.

- Point `selfRun.guide` to a committed local `./` file (never an `https://` URL). For a short
  standalone template, `"./README.md#run-it-yourself"` is fine; when wrapping or forking a large
  upstream project, use a dedicated file (such as `"./docs/photon-setup.md"`) so coding agents
  reading the full file aren't sidetracked by upstream `Quick Start` instructions.
- **Never instruct coding agents to clone your repository or an upstream repository**: Photon's
  prompt already names the reviewed `photon-comm` mirror. Check `README.md`, `AGENTS.md`,
  `CLAUDE.md`, and `.cursor/rules` for this too.
- Keep `selfRun.envFile` consistent across `photon.jsonc`, `.gitignore`, the guide, and the start
  command. Document required secrets, how to generate any `generate` variables locally (e.g.
  `openssl rand -hex 32`), lockfile-based install/start commands, and `delivery.path` for webhooks.

### 4. Validate and preflight locally

1. Validate `photon.jsonc` with both `@latest` and the registry's pinned `@photon-ai/template`
   version, then run every preflight check (name availability, committed files, clean working tree,
   lockfiles, and Railway digests) in
   [references/publishing.md](references/publishing.md#preflight-checks).
2. Smoke-test the template locally:
   - **Code / Dockerfile builds:** verify dependencies install from the lockfile and the project
     builds and starts cleanly.
   - **Thin Railway `image` templates:** confirm `linux/amd64` on the pinned digest and smoke-test
     with `docker run --rm --env-file .env <image>@sha256:...` when Docker is available.
   - **Webhooks:** verify unsigned `POST`s are rejected and a signed `webhook.ping` returns `2xx`
     quickly (see [Local webhook ping test](references/publishing.md#local-webhook-ping-test)).

### 5. Publish to `photon-comm/template-registry`

Do not stop after writing `photon.jsonc`. Once local validation passes, **proactively offer to
submit the template to `photon-comm/template-registry` now** so it goes live in the catalog. Briefly
note what listing gives them: their repo and stars stay theirs, users get one-click deploys and a
direct link (`https://app.beta.photon.codes/project/new?template=<name>`), and merged authors appear
in the registry's Contributors.

When they confirm, follow [references/publishing.md](references/publishing.md#submit-the-pr) to tag,
push, fork the registry, add `templates/<name>.json`, open the PR with `gh`, and inspect the
**Registry** check run's **Job Summary** (falling back to exact manual instructions if `gh` is
unavailable).

## Confirm before public or irreversible actions

- Perform read-only repo inspection, local edits, and local checks without asking at every step.
- Get **one explicit yes** before external or irreversible actions: making a repo public, locking a
  permanent template `name`, pushing commits/tags, forking `photon-comm/template-registry`, or
  opening a public PR. The yes covers the repository, tag and registry PR you named when asking;
  ask again before any new push, tag or PR, such as a fix after a failed Registry check.
- If testing live against a Photon project, follow the `photon` skill's rules before creating keys,
  webhooks, or sending test messages.

## Done and final report

Writing `photon.jsonc` alone is not finished: local validation and preflight must pass, and the user
should either have an open registry PR (with check status inspected) or one clear next step to
submit. End with a concise report:

- **Status:** ready to submit, PR opened (with check result), or blocked (and why).
- **Template:** `name`, `version`, channels, delivery, hosts, and `selfRun.guide`.
- **Checks run:** `@photon-ai/template check`, preflight checks, build/local test results.
- **Links:** repo tag/commit, registry PR URL (if opened), and future catalog URL
  (`https://app.beta.photon.codes/project/new?template=<name>`).
- **Next:** one concrete action for the user.

## Keeping current

- If a manifest field, check error, or registry rule here disagrees with live tools, the live
  `@photon-ai/template` check output, `photon-comm/template-registry`'s `README.md`, and its
  `.github/check/check.mjs` win. Update this skill with `npx skills update photon-template`.
