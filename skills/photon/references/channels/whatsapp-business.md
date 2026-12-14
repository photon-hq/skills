# WhatsApp Business

Part of the Photon 2.0 skill. The overview of every channel, with costs, is in [channels.md](../channels.md).

[WhatsApp Business](https://photon.codes/docs/beta/messaging/whatsapp-business.md)

- Use a Photon SMS number (through Photon only, never another provider) or a number you own. Not a Photon
  iMessage number.
- Connecting or disconnecting a WhatsApp Business number is person-only (the person adds or disconnects
  numbers in the dashboard or runs `photon project platform whatsapp-business number add ...` in their own
  terminal; Meta's signup for a new account runs in a browser). The agent may inspect the connected account
  (`getWhatsappBusinessAccount` or read-only `listResources`) after the person confirms it is ready, and
  must not run `whatsapp-business number add`, the VoIP sender write API, or disconnect commands.
- A number still activating answers `409 WHATSAPP_VOIP_SOURCE_ACTIVATING`; wait until it is `active`.
- Never log or show a verification code in chat; the person enters verification codes in the dashboard. The
  MCP server doesn't return these codes.
- No per-message fee for WhatsApp sends ([channels.md](../channels.md#costs)).
- Disconnecting (person-only) stops Photon from using the number; the number stays on the business account at
  Meta until a portfolio admin deletes it in WhatsApp Manager.
