# The Wiki

discordia-interactions is a [Discordia](https://github.com/SinisterRectus/Discordia/) 2.x extension that when required, it injects and patches some classes and events which in turn provide you the capabilities of receiving and responding to any [Discord Interaction](https://discord.com/developers/docs/interactions/receiving-and-responding#interactions).

Here you will see various tutorials and documentations about everything you need.

## Tutorials

TODO

## New Classes

- [[Interaction]]


## New Events

- [[interactionCreate]]

## List of Other Changes

- API.lua: Add missing endpoints `createInteractionResponse`, `getWebhookMessage`, `deleteWebhookMessage`, `editWebhookMessage`.
- API.lua: Patch `editMessage` to support files.
