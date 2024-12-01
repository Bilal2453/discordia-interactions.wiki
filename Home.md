# The Wiki

discordia-interactions is a [Discordia](https://github.com/SinisterRectus/Discordia/) 2.x extension that injects and patches some classes and events which in turn provide you the capabilities of receiving and responding to any [Discord Interaction](https://discord.com/developers/docs/interactions/receiving-and-responding#interactions).

Here are the things it patches into Discordia:

## New Classes

- [[Interaction]]

## New Enumerators

- [[Enumerations]]

## New Events

- [[interactionCreate]]

### List of Other Changes

- API.lua: Add missing endpoints `createInteractionResponse`, `getWebhookMessage`, `deleteWebhookMessage`, `editWebhookMessage`.
- API.lua: Patch `editMessage` to support files.
- EventHandler.lua: Add `INTERACTION_CREATE`, patch `GUILD_CREATE` to support partial guilds.
