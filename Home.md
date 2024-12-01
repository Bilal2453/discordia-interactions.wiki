# The Wiki

discordia-interactions is an extension library that enables [Discordia](https://github.com/SinisterRectus/discordia) to receive and respond to [Discord Interactions](https://discord.com/developers/docs/interactions/receiving-and-responding#interaction-response-object-interaction-callback-type).

## Added functionality

New classes

- [[Interaction]]

New Fields

- [[Events]]
- [[Enumerations]]

## Topics

- [[Extensions Developing]]

### List of Other Changes

- API.lua: Add missing endpoints `createInteractionResponse`, `getWebhookMessage`, `deleteWebhookMessage`, `editWebhookMessage`.
- API.lua: Patch `editMessage` to support files.
- EventHandler.lua: Add `INTERACTION_CREATE`, and patch `GUILD_CREATE` to support partial guilds.
