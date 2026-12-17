# Telegram

Part of the Photon 2.0 skill. The overview of every channel, with costs, is in [channels.md](../channels.md).

[Connect a Telegram bot](https://photon.codes/docs/beta/cli/projects/platform.md#connect-a-telegram-bot)

- The project sends and receives through a bot the user owns. Connecting starts a setup with a link that
  the person opens in Telegram to pick or create a bot and confirm the project. No per-message fee.
- **The setup link is a secret**: whoever opens it can connect a bot to the project. The agent must never
  read, copy, log or relay it. Have the person open it in their own terminal or the dashboard.
- Two ways to connect, after the user says yes:
  - The person runs `photon project platform telegram connect --project <id>` in their own terminal (it
    shows the link as a QR code and waits), or uses the dashboard. The agent does not run this command.
  - The person completes the Telegram approval, then tells the agent to check the connected resource.
- After the person finishes, the agent may read the connected resource with `telegram view` and report its
  name, username and `connectionIssue`. A setup's operation never carries the link: Photon hands it over
  only at `POST /v1/projects/{projectId}/platforms/telegram/bots/setup-link`, which `telegram connect` calls.
  The agent never calls it. If the person needs to start over, they cancel the operation themselves and
  reconnect.
- One bot per project: connecting another returns `409 TELEGRAM_BOT_ALREADY_CONNECTED` (`connect` asks
  first, or exits 2 with `CONFIRMATION_REQUIRED` without `--yes`). The person disconnects the old bot in
  the dashboard when needed. The bot stays the user's in Telegram.
