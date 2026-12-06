# Photon skills

[![skills.sh](https://img.shields.io/badge/skills.sh-photon--hq%2Fskills-blue)](https://skills.sh/photon-hq/skills)
[![License: Apache-2.0](https://img.shields.io/badge/License-Apache_2.0-green.svg)](./LICENSE)

Agent skills for [Photon](https://photon.codes): enterprise-ready messaging infrastructure for AI agents across iMessage, WhatsApp, Telegram and SMS. The skills follow the [Agent Skills](https://skills.sh/) format and cover Photon 2.0.

```bash
npx skills add photon-hq/skills --skill photon
npx skills add photon-hq/skills --skill photon-template
```

To set up Photon from the dashboard, copy its agent instruction, or tell your coding agent: *Set up Photon for me. Fetch https://photon.codes/setup.md and follow it.*

## Skills

| Skill | Covers |
| :--- | :--- |
| [`photon`](./skills/photon/SKILL.md) | Set up Photon for a project with the hosted MCP server or the `photon` CLI (`@photon-ai/cli` 3.x), then build on the Photon API at `https://api.photon.codes/v1` with its TypeScript, Python and Rust clients: projects and API keys; iMessage, SMS, WhatsApp Business, Telegram, email and voice; webhooks and the WebSocket event stream; the Chat SDK adapter; and Photon Apps. |
| [`photon-template`](./skills/photon-template/SKILL.md) | Package an existing agent or build a new one into a Photon template and submit it to `photon-comm/template-registry`: configuring channels and hosts (Vercel, Railway, or Run it yourself), writing and checking `photon.jsonc` with `@photon-ai/template`, meeting host runtime and signing contracts, writing the local setup guide, running preflight checks, and opening the registry pull request. |
| [`buildspace-ci-cd`](./skills/buildspace-ci-cd/SKILL.md) | Photon's BuildSpace release workflows (internal tooling). |

Skills are picked up by supported agents once installed: Claude Code, Cursor, Copilot, OpenCode and [many others](https://skills.sh/).

**Try asking your agent:**

- *Set up Photon for this project and show me my projects*
- *Build an iMessage agent that replies to every incoming message*
- *Receive Photon events on my server and verify the webhook signature*
- *Connect my Chat SDK bot to iMessage and Telegram through Photon*
- *Package this agent as a Photon template and submit it to `photon-comm/template-registry`*
- *Create a new Photon template on Railway and Vercel, validate `photon.jsonc`, and open a registry PR*

## Photon 1.0

Photon 1.0 (Spectrum: `spectrum-ts`, `@photon-ai/cli@legacy`, the 1.0 iMessage SDKs) has its own skills in [photon-hq/skill-legacy](https://github.com/photon-hq/skill-legacy):

```bash
npx skills add photon-hq/skill-legacy --skill spectrum
```

The two versions use different packages, API hosts and credentials. Keep each project on one of them.

`buildspace-ci-cd` covers Photon's release workflows ([photon-hq/buildspace](https://github.com/photon-hq/buildspace)), not the messaging product. It stays here until it moves into the buildspace repo.

## Documentation

- [Photon 2.0 documentation](https://photon.codes/docs/beta/photon)
- [Documentation index for agents](https://photon.codes/docs/beta/llms.txt)

## License

Apache-2.0
