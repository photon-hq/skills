# `photon.jsonc` Reference

`photon.jsonc` is JSON with `//` and `/* */` comments and trailing commas, up to **64 KiB**, placed
at the template repository root.

Check locally with:

```sh
npx --yes @photon-ai/template@latest check photon.jsonc
```

The registry checks with the version pinned in its `.github/check/package.json` (currently `0.4.1`,
even though npm `latest` is `0.5.0`+); [publishing.md](publishing.md#preflight-checks) shows how to
check with that version too.
Add `--normalized` to inspect the manifest with defaults applied. Exit codes: `0` valid (warnings
print without failing), `1` error or feature needing a newer Photon, `2` file unreadable. The JSON
Schema ships at `@photon-ai/template/schema/v1.json`. The `$schema` URL in the examples below serves
an older schema (it requires `hosts` and has no `selfRun`), so an editor may flag valid manifests:
trust `check`, not editor warnings.

**Unknown fields are errors.** Prefix custom tooling fields with `x-` (ignored by Photon); allowed
at the top level and inside `links`, each channel, `delivery`, an object-form binding, each
variable, `hosts`, `hosts.vercel`, `hosts.railway`, and `selfRun`.

## Contents

- [Field overview](#field-overview)
- [Complete examples](#complete-examples)
- [Format version and compatibility](#format-version-and-compatibility)
- [Name, title, and artwork](#name-title-and-artwork)
- [Template metadata](#template-metadata)
- [Channels](#channels)
- [Starter message](#starter-message)
- [Delivery](#delivery)
- [Bindings](#bindings)
- [Variables](#variables)
- [Hosts](#hosts)
- [Run it yourself](#run-it-yourself)
- [Error and warning codes](#error-and-warning-codes)

## Field overview

| Field | Required | Purpose |
| --- | --- | --- |
| `specVersion` | yes | Format version: `1` |
| `compatibilityDate` | yes | Photon behavior date: `"2026-10-13"` |
| `name` | yes | Permanent template ID |
| `version` | yes | Template semver version |
| `title` | yes | Display name on the New project page |
| `description` | yes | Short summary for catalog search |
| `channels` | yes | Messaging apps the agent talks on |
| `delivery` | yes | How messages arrive (`webhook` or `stream`) |
| `icon`, `cover` | no | Icon and card artwork paths inside the repo (`cover` in `0.5.0+`; wait until the registry bumps past `0.4.1`) |
| `starterMessage` | no | Message the person starts the conversation with, typed in for them during setup (`0.6.0+`; wait until the registry's pinned checker is `0.6.0+`) |
| `categories` | no | Search keywords (up to 5) |
| `bindings` | no | Photon-provided values injected as env vars |
| `vars` | no | User-supplied or Photon-generated env vars |
| `hosts` | no | Cloud hosts (`vercel`, `railway`, or both for webhooks) |
| `selfRun` | no | Local **Run it yourself** guide and env file |
| `license` | for registry | Open-source SPDX license (checked by reviewers) |
| `links` | no | Optional URLs (`source`, `docs`, `support`) |
| `author` | no | Author metadata (accepted, not shown yet) |
| `$schema`, `kind`, `compatibilityFlags` | no | Omit `kind` and `compatibilityFlags` |

## Complete examples

### Webhook template (Vercel + Railway)

A webhook template can declare `vercel`, `railway`, or both (listed in preferred order; first is the
default):

```jsonc
{
  "$schema": "https://photon.codes/schema/template/v1.json",
  "specVersion": 1,
  "compatibilityDate": "2026-10-13",

  "name": "weather-agent",
  "version": "1.0.0",
  "title": "Weather Agent",
  "description": "Texts back the forecast for any city you name.",
  "icon": "./icon.png",
  "categories": ["weather"],
  "author": { "name": "Alice", "url": "https://github.com/alice" },
  "license": "MIT",
  "links": { "source": "https://github.com/alice/weather-agent" },

  "channels": [
    { "type": "imessage", "lines": ["shared", "dedicated"], "defaultLine": "shared" }
  ],
  "delivery": { "type": "webhook", "path": "/api/photon", "signature": "standard-webhooks" },

  "bindings": {
    "PHOTON_PROJECT_ID": "photon.project.id",
    "PHOTON_API_KEY": "photon.project.secret",
    "PHOTON_WEBHOOK_SECRET": "photon.webhook.secret"
  },

  "vars": {
    "WEATHER_API_KEY": {
      "type": "secret",
      "title": "Weather API key",
      "description": "Looks up weather forecasts.",
      "link": "https://example.com/weather-api/keys"
    },
    "UNITS": {
      "type": "enum",
      "title": "Units",
      "options": [
        { "value": "metric", "label": "Celsius" },
        { "value": "imperial", "label": "Fahrenheit" }
      ],
      "default": "metric"
    },
    "SESSION_SECRET": {
      "type": "secret",
      "title": "Session secret",
      "generate": { "type": "random" }
    }
  },

  "hosts": {
    "vercel": { "environments": ["production"] },
    "railway": { "build": { "type": "dockerfile" } }
  },
  "selfRun": { "guide": "./README.md#run-it-yourself" }
}
```

### Stream template (Railway)

```jsonc
{
  "$schema": "https://photon.codes/schema/template/v1.json",
  "specVersion": 1,
  "compatibilityDate": "2026-10-13",

  "name": "weather-worker",
  "version": "1.0.0",
  "title": "Weather Worker",
  "description": "Long-running iMessage weather assistant.",
  "categories": ["weather"],
  "author": { "name": "Alice", "url": "https://github.com/alice" },
  "license": "MIT",
  "links": { "source": "https://github.com/alice/weather-worker" },

  "channels": [
    { "type": "imessage", "lines": ["shared", "dedicated"], "defaultLine": "shared" }
  ],
  "delivery": { "type": "stream" },

  "bindings": {
    "PHOTON_PROJECT_ID": "photon.project.id",
    "PHOTON_API_KEY": "photon.project.secret",
    "PHOTON_ALLOWED_USERS": "photon.owner.phones"
  },

  "vars": {
    "WEATHER_API_KEY": {
      "type": "secret",
      "title": "Weather API key",
      "description": "Looks up weather forecasts.",
      "link": "https://example.com/weather-api/keys"
    }
  },

  "hosts": {
    "railway": {
      "build": { "type": "dockerfile", "path": "Dockerfile" },
      "volumes": [{ "mountPath": "/data", "sizeMB": 512 }],
      "restartPolicy": "on-failure"
    }
  },
  "selfRun": { "guide": "./README.md#run-it-yourself", "envFile": ".env" }
}
```

### Thin Railway image template (no cloned source code)

When an upstream open-source image **already integrates with Photon** (connects to the event stream
or serves `delivery.path` and reads your `bindings` env vars), the template repo only needs
`photon.jsonc` and a `README.md` (with `docker run` instructions for **Run it yourself**). If the
upstream image does not speak Photon yet (for example stock OpenClaw), wrap it in a thin
`Dockerfile` that installs the Photon plugin or adapter instead (see
[`openclaw-photon`](https://github.com/photon-comm/openclaw-photon)):

```jsonc
{
  "$schema": "https://photon.codes/schema/template/v1.json",
  "specVersion": 1,
  "compatibilityDate": "2026-10-13",

  "name": "my-image-agent",
  "version": "1.0.0",
  "title": "My Image Agent",
  "description": "Deploys a Photon-ready auditable upstream agent image on Railway over iMessage.",
  "license": "MIT",
  "links": { "source": "https://github.com/example/my-photon-agent" },

  "channels": [{ "type": "imessage", "lines": ["shared", "dedicated"], "defaultLine": "shared" }],
  "delivery": { "type": "stream" },

  "bindings": {
    "PHOTON_PROJECT_ID": "photon.project.id",
    "PHOTON_API_KEY": "photon.project.secret",
    "PHOTON_ALLOWED_USERS": "photon.owner.phones"
  },

  "hosts": {
    "railway": {
      "build": {
        "type": "image",
        "image": "ghcr.io/example/my-photon-agent:1.0.0@sha256:0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef"
      },
      "volumes": [{ "mountPath": "/data", "sizeMB": 512 }]
    }
  },
  "selfRun": { "guide": "./README.md#run-it-yourself", "envFile": ".env" }
}
```

### Run it yourself only (no cloud host)

```jsonc
{
  "$schema": "https://photon.codes/schema/template/v1.json",
  "specVersion": 1,
  "compatibilityDate": "2026-10-13",

  "name": "local-notes-agent",
  "version": "1.0.0",
  "title": "Local Notes Agent",
  "description": "Searches and updates local Markdown notes over iMessage.",
  "license": "MIT",
  "links": { "source": "https://github.com/alice/local-notes-agent" },

  "channels": [{ "type": "imessage" }],
  "delivery": { "type": "stream" },

  "bindings": {
    "PHOTON_PROJECT_ID": "photon.project.id",
    "PHOTON_API_KEY": "photon.project.secret"
  },
  "selfRun": { "guide": "./README.md#run-it-yourself", "envFile": ".env" }
}
```

Real examples in `photon-comm`: [`eve-agent`](https://github.com/photon-comm/eve-agent/blob/main/photon.jsonc)
(webhook, Vercel + Railway) and [`openclaw-photon`](https://github.com/photon-comm/openclaw-photon/blob/main/photon.jsonc)
(stream, Railway).

## Format version and compatibility

- `specVersion` *(required)*: `1`. Higher numbers fail with `E_SPEC_TOO_NEW`.
- `compatibilityDate` *(required)*: `"2026-10-13"` (earliest and latest date the current checker
  knows). Later dates fail with `E_DATE_TOO_NEW`.
- `compatibilityFlags`: omit (no flags exist yet; any flag fails with `E_FLAG_UNKNOWN`).
- `kind`: omit (defaults to `"template"`; registry rejects `"workspace"`).
- `$schema`: ignored by Photon; useful for editor autocomplete.

## Name, title, and artwork

- `name` *(required)*: 3–63 chars matching `^[a-z0-9]+(?:-[a-z0-9]+)*$`. Permanent once listed; used
  in `/project/new?template=<name>`, Railway service name, and Vercel project/repo name.
- `version` *(required)*: semver such as `1.0.0` or `1.2.0-beta.1` (no `+build`). Each registry
  release must be strictly higher as semver.
- `title` *(required)*: 1–64 chars. Shown on the card, setup steps, suggested project name, and
  generated API key name.
- `description` *(required)*: 1–240 chars. Used by catalog search; not displayed on the card.
- `categories`: up to 5 unique lowercase slugs (`^[a-z0-9]+(?:-[a-z0-9]+)*$`, max 32 chars each).
  Used by search; not displayed on the card.
- `icon`: `./` path (no spaces or `..`) ending in `.png` or `.svg`. Must exist (`E_ICON_MISSING`).
  Shown on a white square on the card and a white circle in the wide-screen preview. Use a 1:1
  square with safe padding, avoid pure white artwork on transparency, and embed fonts/images in SVGs.
- `cover`: `./` path ending in `.png`, `.webp`, or `.svg` (formats supporting transparency;
  `.jpg`/`.jpeg` are rejected). Must exist (`E_COVER_MISSING`).
  - Supported in `@photon-ai/template` `0.5.0+` (current npm `latest`), while the registry's pinned
    `0.4.1` still fails it with `E_SCHEMA`. Don't set `cover` until the registry's pinned checker is
    `0.5.0` or later (dashboard card rendering is also still rolling out).
  - Guidelines (not checked automatically): **transparent background** with neutral/semi-transparent
    decorative elements (avoid pure `#000`/`#FFF` because `<img>` does not inherit CSS theme
    colors), placed on the **right / lower-right side** so the left side stays clear for the icon
    and text across ~2.5:1–5:1 card widths; 3:1 aspect ratio, ≥ 1200 × 400 px (best 1500 × 500 px),
    < 500 KB, self-contained if SVG.

## Template metadata

- `license`: open-source SPDX identifier (max 64 chars, e.g. `"MIT"`, `"Apache-2.0"`). Checked by
  reviewers.
- `links`: optional `source` (`https://` URL: your template repo or an upstream open-source repo;
  verified by reviewers when different from `templates/<name>.json`), `docs`, and `support`
  (`https://` URL or `./` path with optional `#anchor`; not shown yet).
- `author`: `{ "name": "...", "url": "https://...", "email": "..." }` (`name` required if `author`
  set, max 64 chars; not shown yet).

## Channels

`channels` *(required)*: 1–6 unique channel types (`E_CHANNEL_DUPLICATE`), offered in your order
(first is default).

- **`imessage`** and **`whatsapp_personal`**:
  - `lines`: `["shared"]`, `["dedicated"]` (also set `"defaultLine": "dedicated"`, since `defaultLine`
    defaults to `"shared"`), or `["shared", "dedicated"]` (default).
  - `defaultLine`: `"shared"` (default) or `"dedicated"`. Must be in `lines` (`E_DEFAULT_LINE`). When
    both are listed, a project that already has a dedicated line starts on `dedicated`, and
    non-owner/non-admin members start on `shared`.
  - `whatsapp_personal` is not enabled for every project yet.
- **`whatsapp_business`**, **`telegram`**, **`sms`**, **`email`**: no extra fields; set up on the
  New project page before deploy.

## Starter message

- `starterMessage`: 1–160 chars, not only whitespace, one message for every channel. During setup on
  `imessage`, `whatsapp_personal`, and `sms`, the code to scan and the **Send message** button open
  the person's messaging app with it typed in, ready to edit and send as their first text to the
  agent; without it, the dashboard types in `Hi, please introduce yourself`. Other channels type
  nothing in. Setup waits for the agent's reply, so pick a message it answers well, and keep it
  short, since a longer message makes a denser code to scan.
  - Supported in `@photon-ai/template` `0.6.0+`; older checkers, including the one the registry
    pins today, fail it with `E_SCHEMA`. Don't set `starterMessage` until the registry's pinned
    checker is `0.6.0` or later (the dashboard also still types in its own message until it reads
    this field).

## Delivery

- **Webhook** (`vercel` and `railway`):
  `{ "type": "webhook", "path": "/api/photon", "signature": "standard-webhooks" }`
  - `path` *(required)*: `^/[A-Za-z0-9._~/-]*$`, max 256 chars.
  - `signature` *(required)*: always use `"standard-webhooks"`. Photon 2.0 signs deliveries with
    Standard Webhooks (`webhook-id`, `webhook-timestamp`, `webhook-signature`), and `webhook.ping`
    never sends legacy `x-spectrum-*` headers; do not use `"spectrum-v0"`.
  - `events`: `["message.received"]` (default and only value; ignored by Photon).
  - Online check: signed `webhook.ping` every 15s for up to 10 min; answer `2xx` within 5s with no
    redirects. On Railway, listen on `0.0.0.0` and `PORT`.
- **Stream** (`railway`): `{ "type": "stream" }`
  - Outbound Socket.IO WebSocket stream; online once the agent connects with `photon.project.secret`
    within 10 min.

## Bindings

`bindings` (up to 32 entries) maps env var names to Photon values. Write as a source string or
`{ "from": "<source>", "format": "csv" | "json" }`.

| Source | Value Photon writes |
| --- | --- |
| `photon.project.id` | Project ID (`pho_prj_…`). |
| `photon.project.secret` | Fresh project API key (`project:read`, `project:write`, `insights:write`). Required for **stream** online detection (`W_NO_PROJECT_SECRET` if omitted). Sensitive on Vercel. |
| `photon.api.url` | API root origin **without `/v1`** (e.g. `https://api.photon.codes`). |
| `photon.webhook.secret` | Webhook signing secret. **Required for all webhook templates (Vercel and Railway)** so Photon creates the webhook. Webhook only (`E_BINDING_NEEDS_WEBHOOK`). Sensitive on Vercel. |
| `photon.owner.phones` | Shared line: paired handles (fails if nobody paired). Dedicated line or lineless channel: empty (`""` in `csv`, `[]` in `json`), since Photon does not pair an owner handle beforehand. General-purpose assistants may answer everyone; privileged or personal agents should use runtime pairing or require explicit local owner configuration rather than silently dropping messages. |
| `photon.line.number` | Dedicated line number, or first shared pairing's line. Refuses with `LINE_PENDING` while provisioning; fails on lineless channels. |
| `photon.deployment.id` | Deployment ID (`pho_dpl_…`). |

Rules & caveats:

- `format` (`"csv"` default, `"json"`) applies only to `photon.owner.phones`. Under **Run it
  yourself**, Photon's prompt passes a plain handle (not a JSON array) and omits `photon.api.url`,
  `photon.line.number`, and `photon.deployment.id`.
- Duplicate bindings to one source get the same value (keys/webhooks created once).
- **Env var naming** (shared by `bindings` and `vars`): `^[A-Z_][A-Z0-9_]{0,127}$`; cannot be
  `HOME`, `PATH`, `PORT`, `PWD`, `SHELL` or start with `PHOTON_INTERNAL_`, `VERCEL_`, `RAILWAY_`,
  `CF_`, `NOW_` (`E_ENV_RESERVED`); cannot appear in both `bindings` and `vars` (`E_ENV_COLLISION`).

## Variables

`vars` (up to 32 entries; deploy values up to 4,096 chars each; never stored by Photon):

- `title` *(required)*: label, 1–64 chars.
- `type` *(default `"string"`)*: `string`, `secret`, `url` (`http`/`https`), `email`, `phone`
  (E.164), `enum` (requires `options`), `boolean` (`true`/`false`), `integer`.
- `description` (max 280 chars), `link` (`https://`, shown as "Get one", reviewed by humans),
  `placeholder` (max 128 chars; keep short to avoid `E_SECRET_LITERAL`, forbidden with `generate`).
- `required`: defaults to `true` unless `default` or `generate` is set (`W_REQUIRED_WITH_DEFAULT` if
  both `required: true` and `default`).
- `default`: must fit `type`, `options`, and `pattern` (`E_VAR_DEFAULT`; use unquoted JSON literals
  for `boolean` and `integer`, such as `false` or `30`, even though hosts inject env vars as
  strings); forbidden on `secret` or `generate`.
- `pattern`: regex up to 256 chars (unanchored unless `^…$`; unsafe backtracking fails with
  `E_VAR_PATTERN_UNSAFE`).
- `options` *(required for `enum`; ignored on other types)*: 1–50 strings or `{ "value", "label" }`.
- `advanced`: `true` puts the field under collapsible **Advanced** (starts open if no shown field is
  required).
- `generate`: `{ "type": "random", "bytes": 32, "encoding": "hex" }` (`bytes` 16–64, `encoding`
  `"hex"` or `"base64url"`). Requires `"type": "secret"`, no `default`/`placeholder`. Hidden from the
  user; not included in Run it yourself instructions (document local generation in your guide).

Collection timing: **Railway** collects vars before deploy; **Vercel** writes bindings/defaults/generated
secrets first, then prompts for user vars before building (secrets are written as **sensitive** on
Vercel, others **encrypted**); **Run it yourself** collects required non-secret fields and leaves
secrets for the user to fill locally.

## Hosts

| Host | Supported `delivery.type` |
| --- | --- |
| `vercel` | `webhook` |
| `railway` | `webhook`, `stream` |
| **Run it yourself** (always offered) | `webhook`, `stream` |

Hosts appear in the order their keys are listed in `hosts` (first is default), followed by **Run it
yourself**. Omit `hosts` for **Run it yourself** only.

- **`hosts.vercel`**: `rootDirectory` (`"."` default or `./…`), `environments` (non-empty array of
  `"production"` default, `"preview"`, `"development"`; Photon tracks production builds only).
- **`hosts.railway`**: `build` (default `{ "type": "dockerfile", "path": "Dockerfile" }` with
  digest-pinned `FROM`, or `{ "type": "image", "image": "<image>@sha256:<64-hex>" }` for an
  auditable prebuilt image; the whole value must be a valid lowercase image reference such as
  `ghcr.io/owner/name:tag@sha256:<64-hex>`), `rootDirectory` (`"."` or `./…`), `start`
  (max 512 chars), `volumes` (at most one, such as `{ "mountPath": "/data", "sizeMB": 512 }`: any
  absolute `mountPath`, optional `sizeMB` ≥ 128, applied when the volume is first created),
  `restartPolicy` (`"on-failure"` default, `"always"`, `"never"`), `replicas` (`1` only, ignored).

## Run it yourself

- `selfRun.guide`: `./` path with optional `#anchor` (e.g. `"./README.md#run-it-yourself"` for a
  standalone template, or a dedicated file like `"./docs/photon-setup.md"` when wrapping or forking
  a large upstream project so coding agents reading the full file aren't sidetracked by upstream
  `Quick Start` instructions). Schema accepts `https://`, **but the registry requires a local `./`
  file**. Defaults to `README.md`.
- `selfRun.envFile`: filename with no directory separator, `".env"` by default.

## Error and warning codes

| Code | Meaning |
| --- | --- |
| `E_TOO_LARGE` | File exceeds 64 KiB. |
| `E_PARSE`, `E_NOT_OBJECT` | Invalid JSONC, or top-level value is not an object. |
| `E_SCHEMA` | Missing required field, wrong shape, or unknown field (use `x-`). |
| `E_UNKNOWN_VALUE` | Unrecognized enum value. *Needs a newer Photon.* |
| `E_SPEC_TOO_NEW` | `specVersion` > 1. *Needs a newer Photon.* |
| `E_DATE_INVALID` | `compatibilityDate` is not a real calendar date. |
| `E_DATE_TOO_OLD`, `E_DATE_TOO_NEW`, `E_DATE_IN_FUTURE` | `compatibilityDate` before `2026-10-13`, newer than supported (*needs a newer Photon*), or in the future. |
| `E_FLAG_UNKNOWN` | Unrecognized compatibility flag. *Needs a newer Photon.* |
| `E_CHANNEL_DUPLICATE` | Duplicate channel `type`. |
| `E_DEFAULT_LINE` | `defaultLine` is not in `lines`. |
| `E_ENV_RESERVED` | Reserved env var name or prefix. |
| `E_ENV_COLLISION` | Name appears in both `bindings` and `vars`. |
| `E_BINDING_NEEDS_WEBHOOK` | `photon.webhook.secret` bound without webhook delivery. |
| `W_NO_PROJECT_SECRET` | Warning: no binding uses `photon.project.secret`. |
| `E_VAR_PATTERN_UNSAFE` | Variable `pattern` risks catastrophic backtracking. |
| `E_VAR_DEFAULT` | Variable `default` does not match `type`, `options`, or `pattern`. |
| `W_REQUIRED_WITH_DEFAULT` | Warning: variable has both `required: true` and `default`. |
| `E_HOST_DELIVERY` | Declared host does not support `delivery.type`. |
| `E_ICON_MISSING`, `E_COVER_MISSING` | Referenced `icon` or `cover` (`0.5.0+`) file does not exist. |
| `E_SECRET_LITERAL` | String (anywhere except `$schema`) matches a real secret shape (`pho_sk_`, `whsec_`, `sk-`, `ghp_`, `xox…-`). |
| `W_PATH_MISSING` | Warning (workspace only): template directory does not exist. |
