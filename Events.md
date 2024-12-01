The following are new events added to [Client](https://github.com/SinisterRectus/Discordia/wiki/Client).

```lua
client:on("interactionCreate", function(intr)
  intr:reply("Got an interaction!")
end)

```

## New Events

### interactionCreate

Emitted when a user invokes an interaction with your app

- `interaction` - [interaction object](https://github.com/Bilal2453/discordia-interactions/wiki/Interaction) representing the invoked interaction.
