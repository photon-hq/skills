# Photon API and clients

REST over JSON at `https://api.photon.codes`, every endpoint under `/v1`. The clients are generated from
the public OpenAPI contract, one per API version
(`https://api.photon.codes/openapi.json?version=2026-07-01`), and live in
https://github.com/photon-hq/api. Docs: [API reference](https://photon.codes/docs/beta/api-reference/index.md),
[API clients](https://photon.codes/docs/beta/api-client/index.md).

## Contents

- Packages
- Credentials
- First request: list an organization's projects
- How calls are shaped
- Reply to a message
- Start a conversation
- Attachments, reactions, edits, typing and read receipts
- Message status
- Pagination
- Errors
- Retries, timeouts and idempotency
- Raw HTTP
- Acting for a person with OAuth

## Packages

Choose a [supported API version](https://photon.codes/docs/beta/api-reference/versioning.md#supported-versions)
that matches your app's request and response types. Each SDK package has a separate entry point per
date. The examples use SDK 0.14.0 and API version `2026-07-01`. Import the client and its types from
the same dated entry point; the package root provides shared tools such as errors and webhook
verification, not a default client.

| Language | Install | Import | Needs |
| --- | --- | --- | --- |
| TypeScript | `npm install @photon-ai/api@0.14.0` | `import { Photon } from "@photon-ai/api/2026-07-01"` (ES module) | Node.js 22+ |
| Python | `pip install 'photonhq-api~=0.14.0'` | `from photon_api.v2026_07_01 import Photon` (also `AsyncPhoton`) | Python 3.11+ |
| Rust | `cargo add photonhq-api@0.14.0 --features v2026_07_01` and `cargo add tokio --features macros,rt-multi-thread` | `use photon_ai_api::v2026_07_01::PhotonClientBuilder;` | Rust 1.88+, Tokio |
| Go | `go get github.com/photon-hq/api/packages/go@v0.14.0` | `import sdk "github.com/photon-hq/api/packages/go/v20260701"`; errors from `photonapi` (`github.com/photon-hq/api/packages/go`) | Go 1.25+ |

The client sends its date as `Photon-Version` on every request, replacing any value you supply.
To change dates, switch imports (and the Rust feature) and check your calls against the new types.
If the installed package lacks that date, upgrade the SDK first.

All four share one version number. Below 1.0, a minor release can break code, so pin one minor version
(npm's default `^0.x.y`, pip `photonhq-api~=0.x.y`, Cargo's default `0.x.y`) and check the current one
with `npm view @photon-ai/api version`
([Versioning](https://photon.codes/docs/beta/api-client/versioning.md)). The docs' walkthroughs may pin an
older version; read the [changelog](https://photon.codes/docs/beta/changelog.md) for breaking changes.

## Credentials

[Credentials](https://photon.codes/docs/beta/api-client/credentials.md)

- Every credential goes in `Authorization: Bearer <credential>`. Use the narrowest one: a project API key
  (`pho_sk_...`) works only under `/v1/projects/{projectId}` for its own project; organization and account
  endpoints (such as listing projects) need an account service key (`pho_ask_...`), a service identity
  credential, or an OAuth token.
- Rust checks each operation's accepted credentials before sending. Register the key under its scheme
  name: `"projectApiKey"`, `"accountServiceKey"`, `"serviceIdentityBearer"` or `"oauth2"`. A header set by
  hand doesn't count.
- The clients don't run OAuth flows. For a token that refreshes, pass a function as `headers` (TypeScript,
  Python) or a `Credential::Provider` (Rust).
- Keys stay on servers, read from the environment, never in source, config files, browser or mobile code.

## First request: list an organization's projects

Needs `PHOTON_API_KEY` set to an account service key (or service identity credential) and
`PHOTON_ORGANIZATION_ID` ([Making requests](https://photon.codes/docs/beta/api-client/making-requests.md)).

```typescript
import { Photon } from "@photon-ai/api/2026-07-01";

const apiKey = process.env.PHOTON_API_KEY;
const organizationId = process.env.PHOTON_ORGANIZATION_ID;
if (!apiKey || !organizationId) {
  throw new Error("Set PHOTON_API_KEY and PHOTON_ORGANIZATION_ID");
}

const photon = new Photon({
  headers: { Authorization: `Bearer ${apiKey}` },
});

const page = await photon.organizations.projects.list({
  path: { organizationId },
  query: { pageSize: 10 },
});
for (const project of page.projects) {
  console.log(project.projectId, project.name);
}
```

```python
import os

from photon_api.v2026_07_01 import Photon

with Photon(headers={"Authorization": f"Bearer {os.environ['PHOTON_API_KEY']}"}) as photon:
    page = photon.organizations.projects.list(
        {
            "path": {"organizationId": os.environ["PHOTON_ORGANIZATION_ID"]},
            "query": {"pageSize": 10},
        }
    )
    for project in page.projects:
        print(project.projectId, project.name)
```

```rust
use photon_ai_api::v2026_07_01::{ListProjectsParams, PhotonClientBuilder};
use photon_ai_api::{Credential, SecretString};

#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    let api_key = std::env::var("PHOTON_API_KEY")?;
    let organization_id = std::env::var("PHOTON_ORGANIZATION_ID")?;

    let credential = Credential::Bearer(SecretString::from(api_key));
    let client = PhotonClientBuilder::new()
        .credential("accountServiceKey", credential)
        .build()?;

    let page = client
        .list_projects(
            organization_id,
            Some(ListProjectsParams::default().page_size(10)),
        )
        .await
        .map_err(|error| format!("{error:?}"))?
        .into_inner();
    for project in page.projects {
        println!("{} {}", project.project_id, project.name);
    }
    Ok(())
}
```

## How calls are shaped

- **TypeScript**: namespaces follow the API paths (`photon.organizations.projects.list`,
  `photon.projects.get`, `photon.projects.sendMessage`). One argument with `path`, `query`, `headers` and
  `body`; names are the contract's camelCase. For `Idempotency-Key`, write `headers: { idempotencyKey }`.
  A second argument takes `{ signal, headers }` for one call.
- **Python**: snake_case methods (`photon.projects.send_message`) accept a dict with the contract's
  names (`projectId`, not `id`) or an input model such as `SendMessageInput` from
  `photon_api.v2026_07_01.rpc_generated`. A missing optional field is `MISSING`, which is truthy:
  test `isinstance(page.nextPageToken, str)`.
- **Rust**: pass a single path ID directly, as in `list_projects` above. For two or more IDs, pass
  one `<Method>Path` struct from the dated module, for example
  `client.get_message(GetMessagePath { project_id, message_id }, None).await`.
  Required headers and the body are positional (see [method signatures](https://docs.rs/photonhq-api/latest/photon_ai_api/));
  optional parameters go in `<Method>Params`. Results are `Result<ResponseValue<T>, Error<E>>`;
  `into_inner()` gives the body.
- **Go**: pass a context and a pointer to the method's parameters. The project field is `ProjectID`:
  `client.Projects.GetMessage(ctx, &sdk.GetMessageParams{ProjectID: projectID, MessageID: messageID})`.
- Results are unions by `platform` (and messages also by `status`): check `platform` before reading
  platform-specific fields, as the samples below do.

## Reply to a message

[Send a Message](https://photon.codes/docs/beta/api-client/sdk/projects/send-message.md),
[Build an iMessage agent](https://photon.codes/docs/beta/get-started/imessage.md)

- An **Agent User** (`pho_usr_...`) is the number, address or bot the project sends from; a **Space**
  (`pho_spc_...`) is a conversation. A received message names the agent in `receivedBy`.
- `sendMessage` (`POST /v1/projects/{projectId}/messages`) needs `project:write`. A `202` means accepted for
  asynchronous delivery, not arrived ([Message status](#message-status)).
- To reply, reuse the incoming message: `space.id` as `spaceId`, `receivedBy.id` as `senderId`, its `id`
  as `parentMessageId`, and a stable key such as `reply:<incoming message id>`, kept across retries.
- Channel rules still apply: a shared iMessage line sends only in direct Spaces to a person who has
  messaged it since their assignment; SMS needs current authorization and, for US numbers, an approved
  10DLC campaign unless every recipient is in-network ([channels/sms.md](channels/sms.md)).

TypeScript, with a project API key holding `project:read` and `project:write`:

```typescript
import { ApiError, ApiVersionError } from "@photon-ai/api";
import { Photon } from "@photon-ai/api/2026-07-01";

const apiKey = process.env.PHOTON_API_KEY; // project API key, pho_sk_...
const projectId = process.env.PHOTON_PROJECT_ID ?? ""; // pho_prj_...
if (!apiKey || !projectId) throw new Error("Set PHOTON_API_KEY and PHOTON_PROJECT_ID");

const photon = new Photon({
  headers: { Authorization: `Bearer ${apiKey}` },
});

type Message = Awaited<ReturnType<Photon["projects"]["listMessages"]>>["items"][number];

// Reply in the same conversation, as the agent that received the message.
export async function reply(m: Message, platform: "imessage" | "email", text: string) {
  if (m.platform !== platform || m.status !== "received") return;
  if (m.sentBy.platform !== platform || m.receivedBy?.platform !== platform || m.space.platform !== platform) return;
  // Answer people only: never another agent, and never your own outbound messages.
  if (m.sentBy.kind !== "human" || m.receivedBy.kind !== "agent" || m.sentBy.id === m.receivedBy.id) return;
  try {
    await photon.projects.sendMessage({
      path: { projectId },
      headers: { idempotencyKey: `reply:${m.id}` }, // stable per inbound message
      body: {
        spaceId: m.space.id,
        senderId: m.receivedBy.id,
        parentMessageId: m.id,
        content: { type: "text", format: "plain", text },
      },
    });
  } catch (error) {
    if (error instanceof ApiVersionError) {
      console.error(error.code, error.requested, error.supportedVersions);
    } else if (error instanceof ApiError) {
      console.error(`Photon API error ${error.status} (request ${error.requestId ?? "unknown"})`);
    }
    throw error;
  }
}
```

Extend the `platform` union for the channels you handle. To read received messages in a test, page
through `photon.projects.listMessages` with
`query: { direction: "received", order: "asc", pageSize: 100, createdSince }`. For a running agent,
receive events instead of polling ([events.md](events.md)).

Python:

```python
photon.projects.send_message(
    {
        "path": {"projectId": project_id},
        "headers": {"Idempotency-Key": f"reply:{incoming_id}"},
        "body": {
            "spaceId": space_id,
            "senderId": agent_user_id,
            "parentMessageId": incoming_id,
            "content": {"type": "text", "format": "plain", "text": "Thanks, got it."},
        },
    }
)
```

## Start a conversation

[Create or get a User](https://photon.codes/docs/beta/api-client/sdk/projects/create-or-get-user.md),
[Create or get a Space](https://photon.codes/docs/beta/api-client/sdk/projects/create-or-get-space.md)

To message someone first: get both Users with `createOrGetUser` (`{ handle, platform }`), get the Space
with `createOrGetSpace` (`{ platform, participantIds }`), then `sendMessage`. If space creation returns
`202`, wait for `space.created` or `space.create.failed` before continuing.
Calling `createOrGetUser` with the line's own handle returns the Agent User (`kind: "agent"`). Ask the user
before every send.

- A shared iMessage line can't start a conversation: the person texts first. A new iMessage chat needs a
  project-owned dedicated line as the first participant.
- Participant counts: iMessage 2 to 1,000, WhatsApp and WhatsApp Business exactly 2, email 1 to 51, SMS
  2 to 9. Every Space needs an Agent the project owns (`422 SPACE_REQUIRES_OWNED_AGENT` otherwise). The
  one exception: a direct iMessage Space with a shared-line Agent whose peer has an active assignment of
  this project on that line.
- The Space's idempotency key binds the project, platform and participants for 24 hours; reuse it only for
  the same participants.

```typescript
// Same `photon` and `projectId` as above.
export async function startConversation(agentHandle: string, recipientHandle: string, text: string, key: string) {
  const platform = "imessage";
  const agent = await photon.projects.createOrGetUser({
    path: { projectId },
    body: { handle: agentHandle, platform },
  });
  // The platform check narrows the User union so its fields are typed.
  if (agent.platform !== platform || agent.kind !== "agent") throw new Error("agentHandle is not this project's line");
  const recipient = await photon.projects.createOrGetUser({
    path: { projectId },
    body: { handle: recipientHandle, platform },
  });
  if (recipient.platform !== platform) throw new Error("Unexpected user platform");
  const space = await photon.projects.createOrGetSpace({
    path: { projectId },
    headers: { idempotencyKey: `space:${key}` },
    body: { platform, participantIds: [agent.id, recipient.id] }, // iMessage: the agent first
  });
  // 202: the Space is still being created. Not an error: wait for `space.created` (send to that Space)
  // or `space.create.failed` (stop), as described above.
  if (!space) return { status: "pending" } as const;
  if (space.platform !== platform) throw new Error("Unexpected space platform");
  const message = await photon.projects.sendMessage({
    path: { projectId },
    headers: { idempotencyKey: `send:${key}` },
    body: { spaceId: space.id, senderId: agent.id, content: { type: "text", format: "plain", text } },
  });
  return { status: "accepted", message } as const; // 202: accepted, not yet delivered
}
```

The Chat SDK adapter does the same with `openDM` ([chat-sdk.md](chat-sdk.md#threads-and-direct-messages)).

## Attachments, reactions, edits, typing and read receipts

Send files, reactions and typing with `sendMessage` and the corresponding `content` type. Check the Send a
Message page for what each channel accepts; a type the channel doesn't take answers
`422 UNSUPPORTED_CONTENT`. Edits and deletions are their own requests on the Message, and a read receipt is
a request on the Space.

| Do | How |
| --- | --- |
| Send a file | Upload it with `uploadAttachment` ([request format](https://photon.codes/docs/beta/api-client/sdk/projects/upload-attachment.md)), then send `{ type: "attachment", attachmentId }` |
| Read a received file | `downloadAttachment` with the attachment's ID (needs `project:read`) |
| React | `{ type: "reaction", reaction: "👍" }` with `parentMessageId` set to the message |
| Edit | `updateMessage` (`PATCH /v1/projects/{projectId}/messages/{messageId}`) with `body: { content }`, the same content type as before ([Update a Message](https://photon.codes/docs/beta/api-client/sdk/projects/update-message.md)) |
| Unsend | `deleteMessage` (`DELETE /v1/projects/{projectId}/messages/{messageId}`), no body ([Delete a Message](https://photon.codes/docs/beta/api-client/sdk/projects/delete-message.md)) |
| Take a reaction back | `deleteMessage` with the reaction message's own ID |
| Typing | `{ type: "typing", active: true }`; `false` to stop |
| Read receipt | Not a `content` type: call `markSpaceRead` with the `spaceId`. It marks the whole conversation read, on iMessage and personal WhatsApp direct chats |
| Email body | `{ type: "text", format: "html", text }`, or a `group` of a plain and an HTML part ([channels/email.md](channels/email.md)) |

`updateMessage` and `deleteMessage` need `project:write` and return an empty `202`: accepted, not done.
The result arrives as an event: `message.updated` or `message.update.failed`, `message.deleted` or
`message.delete.failed`. `deleteMessage` returns `204` when the message is already deleted. Each channel
has its own limits: an iMessage text can be edited up to 5 times within 15 minutes, and an iMessage unsent
within 2 minutes (taking back a reaction has no time limit). A message that can't be changed answers
`409 MESSAGE_NOT_EDITABLE` or `409 MESSAGE_NOT_DELETABLE`; a channel without the operation answers
`422 OPERATION_UNAVAILABLE`.

```typescript
// Same `photon` and `projectId` as above. `messageId` is the ID of a message your agent sent.
await photon.projects.updateMessage({
  path: { projectId, messageId },
  headers: { idempotencyKey: `edit:${messageId}:1` }, // a new key for each new edit
  body: { content: { type: "text", format: "plain", text: "The meeting is on Friday at 4 PM." } },
});
```

Unsending is a separate call; ask the user first, it can't be undone:

```typescript
await photon.projects.deleteMessage({ path: { projectId, messageId } });
```

Received changes work the same way. A reaction is a `message.received` event with `reaction` content. An
edit or a deletion, yours or the other person's, is a `message.updated` or `message.deleted` event that
carries the whole Message under its original ID (`deletedAt` set after a deletion), not a new message.
Handle unknown content types with a default branch. To get these outcomes on a webhook, subscribe the
destination to `message.updated`, `message.deleted`, `message.update.failed` and `message.delete.failed`
as well as `message.received` (one `--event` flag each on `photon project webhook create`;
[events.md](events.md#create-a-destination)); the WebSocket stream delivers every event type.
MCP has no attachment tools; the CLI has no message commands.

## Message status

A message's `status` is `received` (inbound), then for outbound `dispatched`, `accepted`, `delivered` or
`failed`. A failed message carries `failure` with a `code` and `message`. Read it with `getMessage` or
`listMessages` (both need `project:read`). Beyond `message.received` and the edit/delete events above, list
the catalog for your API version with `photon event-type list --api-version <date>` before relying on any
other event. Debugging a message that didn't arrive: [debugging.md](debugging.md).

## Pagination

List endpoints return a page and a `nextPageToken` when more follow; send it back as `pageToken`. The
clients don't page for you ([Pagination](https://photon.codes/docs/beta/api-client/pagination.md)).

```typescript
let pageToken: string | undefined;
do {
  const page = await photon.organizations.projects.list({
    path: { organizationId },
    query: { pageSize: 100, pageToken },
  });
  for (const project of page.projects) console.log(project.projectId, project.name);
  pageToken = page.nextPageToken;
} while (pageToken);
```

## Errors

[Errors](https://photon.codes/docs/beta/api-client/errors.md),
[Handling errors](https://photon.codes/docs/beta/api-reference/problems/handling-errors.md),
[Problem catalog](https://photon.codes/docs/beta/api-reference/problems/catalog.md)

- API errors are RFC 9457 problem documents (`application/problem+json`) with `type`, `code`, `title`,
  `status`, and usually `detail` and `requestId`. Match on `code` or `type`; never on `title` or `detail`.
- For `400 INVALID_API_VERSION` or `410 RETIRED_API_VERSION`, pick a date from the error's
  `supportedVersions` and switch to its [dated entry point](#packages). Check compatibility before
  retrying. TypeScript and Python raise `ApiVersionError`, not `ApiError`: read `supportedVersions`
  in TypeScript or `supported_versions` in Python. Rust exposes `Error::ApiVersion` with
  `supported_versions()`; Go exposes `*photonapi.APIVersionError` with `SupportedVersions`.
- TypeScript throws `ApiError` (`status`, `body`, `requestId`), `TransportError` or
  `ResponseValidationError`, all extending `PhotonError`. Python raises the same classes, with
  `request_id`. Rust returns `Error::Api`, `Error::UnexpectedStatus`, `Error::Transport`, `Error::Timeout`
  and others; `is_transient()` says whether to retry.
- Log the `requestId` (header `X-Request-ID`) and quote it to support.

## Retries, timeouts and idempotency

[Retries, timeouts, and idempotency](https://photon.codes/docs/beta/api-client/retries-and-timeouts.md)

- The clients retry `GET` requests and requests carrying an idempotency key, on `408`, `429`, `502`, `503`
  and `504`, up to 3 attempts, honoring `Retry-After` up to 60 seconds. `500` is not retried. Rust and Go
  retry an upload only when its body can be sent again: Go buffers a one-shot reader up to 8 MiB and sends
  a larger one once, so pass an `*os.File` or another `io.ReaderAt` plus `io.Seeker` to keep retries.
- Timeouts apply within each attempt. TypeScript and Rust default to 30 seconds per attempt; Python's 30
  seconds apply separately to connecting, writing, reading and waiting for a pooled connection. The Go
  client sets no timeout: pass a `context.WithTimeout` to each call.
- If you omit an optional `Idempotency-Key`, the SDK generates one for that call. To retry across calls
  or restarts, supply one key per logical change (a UUID or an ID derived from the inbound event: 1 to
  255 visible ASCII characters, no spaces). A replayed result has `Idempotent-Replayed: true`. Reusing
  a key for a different request is refused.
- Never put the idempotency key in the client-wide `headers`: every call would share one key.
- TypeScript: `timeoutMs`, `retry: { maxAttempts, maximumRetryAfterMs }`, or `retry: false`. Python:
  `timeout`, `max_attempts`, `max_retry_after`. Rust: `.timeout()`, `.max_attempts()`,
  `.maximum_retry_after()` on the builder.

## Raw HTTP

Without an SDK, set `PHOTON_API_VERSION` to the supported date your code targets.

```sh
curl https://api.photon.codes/v1/projects/$PHOTON_PROJECT_ID \
  -H "Authorization: Bearer $PHOTON_API_KEY" \
  -H "Photon-Version: ${PHOTON_API_VERSION:?Choose a supported API version}"
```

Timestamps are RFC 3339 in UTC (`2026-01-01T00:00:00Z`).

## Acting for a person with OAuth

Tokens come from `https://oauth.photon.codes`, and [auth.md](https://photon.codes/auth.md) is the source
of truth for getting one. An agent that acts for a person but can't open a browser for them registers
itself there: the person enters a code, signs in or signs up, and approves. A product that can open a
browser registers a client at `https://oauth.photon.codes/oauth2/register` (dynamic registration), uses
the authorization code flow with PKCE (`S256`), and requests `offline_access` for a refresh token. Send
the token as a Bearer token. The API intersects the consented scopes with each operation; an empty
intersection is `403 INSUFFICIENT_SCOPE`. For products that whole organizations install, see
[apps.md](apps.md).
