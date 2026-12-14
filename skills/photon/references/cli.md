# Photon CLI 3.x

Every command and flag on this page was checked against `photon <command> --help` of `@photon-ai/cli`
3.3.0. For anything not listed, run `photon <command> --help` before you use it. Docs:
[Photon CLI](https://photon.codes/docs/beta/cli/index.md),
[command reference](https://photon.codes/docs/beta/cli/reference/index.md) (generated, can lag the CLI).

## Contents

- Install and update
- Global options
- Sign in
- Select the organization and project
- Commands: projects, platform resources, API keys, webhooks, other groups
- Commands that print a secret
- Recoverable operations
- JSON output, errors and exit codes
- Environment variables

What the CLI can't do: send, list or read messages (there is no `photon message` command), upload
attachments, retry webhook deliveries, or read developer logs. Use MCP or the API for those
([SKILL.md](../SKILL.md#what-each-surface-can-do)).

## Install and update

```sh
npm install --global @photon-ai/cli   # Node.js 22 or newer; pnpm and Bun work too
photon --version                      # expect 3.x
photon update --check --json          # is a newer version out?
photon update --json                  # update a global npm, pnpm, Yarn or Bun install, or the binary
```

- Standalone binary (no Node.js), macOS and Linux:
  `curl -fsSL https://github.com/photon-hq/cli/releases/latest/download/install.sh | sh`. It installs into
  `~/.local/bin` and edits shell profiles unless `PHOTON_NO_MODIFY_PATH` is set; `PHOTON_BIN_DIR` picks
  another folder. [Installation](https://photon.codes/docs/beta/cli/installation.md)
- Photon CLI 1.0 was `@photon-ai/cli` up to 2.3.0 and is now on the `legacy` tag. Both install `photon`, so
  a global 3.x install with the same package manager replaces 1.0
  ([migrate-from-1.md](migrate-from-1.md)).
- If `photon --version` shows an older version than you installed, another copy is first on `PATH`:
  `type -a photon` lists them.

## Global options

| Option | Effect |
| --- | --- |
| `--json` | Print one JSON object on stdout: the result, or `{"error": {...}}` |
| `--no-input` | Never ask a question; fail and name the flag that supplies the answer |
| `--project <project>` | Project for this command (or `PHOTON_PROJECT_ID`) |
| `--org <org>` | Organization for this command (or `PHOTON_ORGANIZATION_ID`) |
| `--photon-version <date>` | API version (`Photon-Version`) for this command's requests (or `PHOTON_API_VERSION`) |
| `--debug` | Sanitized HTTP and error diagnostics |
| `--no-color` | Plain output |

Each CLI release sends the newest API version in Photon's catalog (`latest`, or the newest `preview` while
there is no `latest`); an API version is a date such as `2026-07-01`. Upgrade the CLI to move to a newer
one. `--photon-version` overrides it, then `PHOTON_API_VERSION`; `photon auth status` (without `--json`)
prints the date and its source (`default`, `flag` or `env`). A `400 INVALID_API_VERSION` or
`410 RETIRED_API_VERSION` names the date sent and the supported ones: without an override, upgrade the
CLI; with one, pick a supported date.
This only sets the request format: a webhook destination's `--api-version` is its event API version.

## Sign in

[Authentication](https://photon.codes/docs/beta/cli/authentication.md),
[Service keys](https://photon.codes/docs/beta/cli/service-keys.md)

```sh
photon login                 # device code: prints a link and a code on stderr, waits for approval
photon login --no-browser    # print the link without opening a browser
photon whoami --json         # the signed-in account; use it to verify
photon auth status --json    # where the credential comes from ("source": "environment" = PHOTON_API_TOKEN)
photon logout                # deletes the local sign-in only
```

- An agent runs `photon login`, passes the printed link and code to the person, and the person approves
  in a browser. It exits 0 after approval, 4 when the code expires, 130 on Ctrl-C.
- `photon login` does nothing when the session is healthy; `--force` replaces it. `--insecure-storage`
  stores the sign-in in a protected file instead of the OS keychain.
- Where no person can approve a sign-in (CI, scheduled jobs), put a key in `PHOTON_API_TOKEN`: a service
  identity API key (`pho_scred_...`) with only the permissions the job needs, or an account service key
  (`pho_ask_...`) for work that must act as the account. The CLI uses it for every command and saves no
  credential. It doesn't pick a project, so pass `--project`. While it is set, `photon login` refuses with
  `AUTH_ENVIRONMENT_KEY_SET`.
- `photon login --service-key` reads an account service key from non-interactive stdin and stores it, for
  a long-lived server: `printf '%s' "$PHOTON_SERVICE_KEY" | photon login --service-key`.

## Select the organization and project

[Projects](https://photon.codes/docs/beta/cli/projects.md),
[Organizations](https://photon.codes/docs/beta/cli/organizations.md)

- Project commands take the project from `--project`, then `PHOTON_PROJECT_ID`, then the nearest
  `.photon/project.json` (written by `photon link`). Agents pass `--project` on every command.
  `photon project current --json` shows which project a command would use and why.
- `project list`, `project count`, `project create` and the `org member|invitation|oauth-client|billing`
  commands take the organization from `--org`, `PHOTON_ORGANIZATION_ID`, the folder's project,
  `photon org use`, or the only organization the account has; with several and none selected they exit 2
  with `ORGANIZATION_NOT_SELECTED`. `photon org list --json` lists them.
- Before a command changes a project or organization you didn't name with a flag, it prints which one
  and where it came from on stderr. Read that line.

## Commands

Read-only commands need no confirmation. Everything else changes the account: ask the user first.

### Projects

```sh
photon project list --org <pho_org_...> [--search <text>] [--limit 30] [--page-token <token>] --json
photon project view --project <pho_prj_...> --json
photon project create --name "Support line" --slug support-line --org <pho_org_...> \
  --idempotency-key <key> [--link] --json                                              # change
photon project edit --name "New name" --project <pho_prj_...>                         # change
photon link --project <pho_prj_...>    # writes .photon/project.json, adds .photon/ to .gitignore
```

The person deletes a project in the dashboard after reviewing its impact. The agent does not run a
project-delete command.

### Platform resources

[Platform resources](https://photon.codes/docs/beta/cli/projects/platform.md). Add `--project <pho_prj_...>`
and `--json` to each command.

```sh
photon project platform list                                    # platforms available to the project
photon project platform sms list                                # also: imessage, email, voice list (not telegram)
photon project platform imessage view                           # shared or dedicated mode, assignment limit
photon project platform imessage assignment list|view <id>
photon project platform email dns <pho_opr_...>                 # read-only after the person connects
photon project platform telegram view <pho_res_...>             # read-only after the person connects
```

- The person connects email domains and Telegram bots, adds WhatsApp Business numbers and iMessage phone or
  email assignments, and handles purchases, releases, disconnects and cancellations in the dashboard or their
  own terminal. The agent may inspect the resulting resource after the person confirms it is ready (never
  list pending Telegram setups because they can include the secret link).
- Voice routing: after explicit approval, the agent may create a default profile, set an inbound SIP
  destination, or run `voice profile outbound enable` piped into `store-secret.mjs` ([channels/voice.md](channels/voice.md)).
  Deleting profiles, clearing assignments, and revoking or rotating outbound SIP credentials remain person-only.

### API keys

[API keys](https://photon.codes/docs/beta/cli/projects/api-keys.md)

```sh
photon project api-key list --project <pho_prj_...> --json
photon project api-key create --name <name> --permission project:read --permission project:write \
  (--expires-at <RFC 3339> | --no-expiry) [--idempotency-key <key>] --project <pho_prj_...> --json   # secret once
```

A key's ID is `pho_sk_` plus 26 characters, the first part of the full key; it is safe to log. The person
handles key rotation and revocation in the dashboard after deploying and verifying any replacement.

### Webhooks

[Webhooks](https://photon.codes/docs/beta/cli/projects/webhooks.md)

```sh
photon project webhook api-version list --project <pho_prj_...> --json     # "selectable": true, status
photon event-type list --api-version 2026-07-01 --json                     # no sign-in needed
photon project webhook list|view <pho_whd_...> --project <pho_prj_...> --json
photon project webhook create --name <name> --url https://... --api-version 2026-07-01 \
  --event message.received [--status disabled] [--idempotency-key <key>] --project <pho_prj_...> --yes --json   # secret once
photon project webhook edit <pho_whd_...> --status enabled|disabled --project <pho_prj_...> --yes
# Create it disabled while the receiver isn't deployed yet, so failed deliveries don't pile up; enable it once
# an unsigned POST to the public URL returns 400.
```

`--all-events` subscribes to every event type in the destination's API version. A destination keeps its
API version until someone changes it, which is allowed only while it is disabled; a retired version disables it
([events.md](events.md#change-a-destinations-api-version)). To upgrade without a gap, run a second
destination on the new version with its own route and secret key, verify it, then ask the person to
remove the old one in the dashboard.
`edit --event` is person-managed because it replaces the whole subscription; so is an in-place version
change that also changes the event list.

### Other groups

`photon project agent-profile view|edit|avatar`, `photon project billing overview|invoice|plan|subscription|operation`,
`photon org member|invitation|oauth-client|billing`, `photon account service-key list|create|revoke`,
`photon account oauth`. Plan purchases, subscription changes, member changes, OAuth client secrets and
account service keys are person-only (the person performs them in the dashboard or their own terminal;
the agent must not run them). Read each `--help` first for read-only inspection.

`photon org 10dlc brand|campaign` (CLI 3.5 and later) follows
[channels/sms.md](channels/sms.md#10dlc-registration): the agent may run only `list`, `view`,
`review-history` and `use-case list`. Creating, editing, verifying (`brand otp`) and resubmitting are
person-only.

## Commands that print a secret

These agent-permitted creation commands print a secret exactly once on stdout. Run one only after the user
says yes to that exact change, and always pipe stdout straight into [store-secret.mjs](../scripts/store-secret.mjs),
with `set -o pipefail` and `--json`:

| Command | `--field` | Typical `--key` |
| --- | --- | --- |
| `photon project api-key create ... --json` | `secret` | `PHOTON_API_KEY` |
| `photon project webhook create ... --json` | `signingSecret` | `PHOTON_WEBHOOK_SECRET` |
| `photon project platform voice profile outbound enable <profile> --json` | `password` | `PHOTON_SIP_PASSWORD` |

OAuth client secret creation and all secret rotation commands are person-only; the agent must not run them.

```sh
set -o pipefail
photon project webhook create --project <pho_prj_...> --name my-agent --url https://example.com/photon \
  --api-version 2026-07-01 --event message.received --yes --json \
  | node <this skill>/scripts/store-secret.mjs --field signingSecret --key PHOTON_WEBHOOK_SECRET --file .env.local
```

Before the command, run `node <this skill>/scripts/store-secret.mjs --check --file .env.local` and go on only
if it succeeds (chain them with `&&`): a refusal
after the command has printed would lose the secret. The script prints only `stored KEY in FILE` and
refuses a file that is a symbolic link, tracked by Git, or not ignored by Git, or when Git can't tell.

PowerShell has no `set -o pipefail`: write the same pipe on one line (or end lines with a backtick
instead of `\`). Windows PowerShell 5.1 has no `&&` either: run the `--check` first and start the pipe
only if `$LASTEXITCODE` is `0` (`if ($LASTEXITCODE -eq 0) { ... }`). The script still writes nothing and exits 1 when the command printed an error or no
JSON, so success is its `stored KEY in FILE` line. Read the ID you need afterwards with `list` (keys, webhooks) or `view` (voice
profiles), never from the secret. When the secret belongs in a deployed secret manager, the person moves
it there from the env file; don't print it to do so.

## Recoverable operations

[Recoverable operations](https://photon.codes/docs/beta/cli/operations.md). Most writes are journaled
locally. When a write's result was lost, don't guess and don't repeat it with a new key:

```sh
photon operation list [--status awaiting-output-ack|failed|outcome-unknown] --json
photon operation view <local-id> --json
photon operation replay <local-id> --yes --json    # finish or re-read the same operation
```

Never replay a purchase, assignment or resource change. Tell the person to complete it in the dashboard.

For an agent-permitted API-key, webhook-destination or voice-outbound creation whose secret output never
reached the file, look for its record with
`photon operation list --status awaiting-output-ack --json`. Its replay prints the secret again, under
`result`: pipe it into the same `store-secret.mjs` command (the script reads `result.<field>` too).
OAuth client secret creation and every other person-only operation are recovered by the person.
A Voice outbound replay can answer `password: null` (the script then writes nothing): the change was made
but the password can't be shown again, so the person rotates with a new idempotency key, after asking.
Without a record, the person revokes or rotates it and makes a new one, after asking. With `PHOTON_API_TOKEN` there is no
journal: pass your own `--idempotency-key` on every write that takes one, keep it until the result is
known, and repeat a failed write with the same key and input only for a write the agent is allowed to
perform. Never retry a person-only purchase, assignment or resource change; the person handles it.

## JSON output, errors and exit codes

[JSON output and exit codes](https://photon.codes/docs/beta/cli/output.md)

- With `--json`, a failure prints `{"error": {...}}` on stdout with `code` (branch on it), `message`,
  `retryable`, `retryAfterSeconds`, `requestId`, `docsUrl`, `issues`, and `next`: ordered fix steps, each
  with a `run` command or a `url`, and `person: true` when only a person can do it. A command that fails
  while writing its result puts the error on stderr, so check the exit code first.
- Exit codes: `0` success, `1` failure (including a declined confirmation), `2` invalid usage
  (`CONFIRMATION_REQUIRED`, `PROJECT_NOT_SELECTED`, `ORGANIZATION_NOT_SELECTED`, `LEGACY_COMMAND`,
  `LEGACY_TOKEN`, `AUTH_ENVIRONMENT_KEY_SET`), `4` sign-in needed, `130` Ctrl-C.
- The CLI asks questions only at a real terminal without `--json`, `--no-input` or `CI`. Otherwise a
  command that costs money, can't be undone or changes live traffic fails with `CONFIRMATION_REQUIRED`
  and changes nothing until `--yes` is passed. The agent must never pass `--yes` to a person-only
  purchase, assignment, delete, release, disconnect, revoke, rotate or cancel command; pass `--yes` only
  on an agent-permitted command (`photon operation replay` of an approved creation,
  `voice profile inbound set` on a profile with assigned lines, `project webhook create`, or
  `project webhook edit --status`) after the user said yes to that exact change.

## Environment variables

| Variable | Effect |
| --- | --- |
| `PHOTON_API_TOKEN` | A key every command uses instead of the stored sign-in |
| `PHOTON_PROJECT_ID` | Project, below `--project` |
| `PHOTON_ORGANIZATION_ID` | Organization, below `--org` |
| `PHOTON_API_VERSION` | API version for requests, below `--photon-version` (default: the release's newest) |
| `PHOTON_NO_INPUT` | Same as `--no-input` |
| `PHOTON_NO_UPDATE_NOTIFIER` | Turns off the daily update check |
| `CI` | No questions, no spinner, no update check |
| `HTTPS_PROXY`, `NO_PROXY`, `NODE_EXTRA_CA_CERTS` | Proxy and extra certificate authorities |
