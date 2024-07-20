#### *extends Snowflake*

Represents a [Discord Interaction](https://discord.com/developers/docs/interactions/receiving-and-responding#interactions)
allowing you to respond and reply to user interactions.

*Instances of this class should not be constructed by users.*

## Properties

| Name | Type | Description |
|-|-|-|
| applicationId | string | The application's unique snowflake ID. |
| channel | Channel/nil | The Channel object the interaction exists at. Equivalent to `Client:getChannel(Interaction.channelId)`. Can be `GuildTextChannel`, `GuildVoiceChannel` or `PrivateChannel`. |
| channelId | string | The Snowflake ID of the channel the interaction was made at. Should always be provided, but keep in mind Discord flags it as optional for future-proofing. |
| data | table | The raw data of the interaction. See [Interaction Data Structure](https://discord.com/developers/docs/interactions/receiving-and-responding#interaction-object-resolved-data-structure). |
| guild | Guild/nil | The Guild object the interaction happened at. Equivalent to `Client:getGuild(Interaction.guildId)`. |
| guildId | string/nil | The Snowflake ID of the guild the interaction happened at, if any. |
| guildLocale | string | The guild's preferred locale, if said interaction was executed in a guild. |
| locale | string | The locale settings of the user who executed this interaction. |
| member | Member/nil | The member who interacted with the application in a guild. |
| message | Message/nil | The message the interaction was attached to. Currently only provided for components-based interactions. |
| token | string | The interaction token. What allows you to responds to a specific interaction. This is a secret and shouldn't be exposed, if leaked anyone can send messages on behalf of your bot. |
| type | number | The Interaction's type, see interactionType enum for info. |
| user | User/nil | The User object of who interacted with the application, should always be available.. |
| version | string | The interaction version. (Currently not useful at all) |

## Methods

### autocomplete(choices)

| Parameter | Type |
|-|-|
| choices | table |

Responds to an autocomplete interaction.
`choices` is either a table that has `name` and `value` fields, or an array of said tables.
For example: `{{name = "choice#1", value = "val1"}, {name = "choice#2", value = "val2"}}`.

Returns `true` on success, otherwise `false, err`.

*This method always makes an HTTP request.*

**Returns:** boolean

----

### deleteReply(id)

| Parameter | Type | Optional |
|-|-|:-:|
| id | Message-ID-Resolvable | ✔ |

Deletes a previously sent response. If response `id` was not provided, original interaction response is deleted instead.

Returns `true` on success, otherwise `false, err`.

Note: **Ephemeral messages cannot be deleted once sent.**

*This method always makes an HTTP request.*

**Returns:** boolean

----

### editReply(content, id)

| Parameter | Type | Optional |
|-|-|:-:|
| content | table/string |  |
| id | Message-ID-Resolvable | ✔ |

Modifies a previously sent interaction response.
If response `id` was not provided, initial interaction response is edited instead.

Note: **Ephemeral messages cannot be modified once sent.**

*This method always makes an HTTP request.*

**Returns:** Message

----

### getReply(id)

| Parameter | Type | Optional |
|-|-|:-:|
| id | Message-ID-Resolvable | ✔ |

Fetches a previously sent interaction response.
If response `id` was not provided, the original interaction response is fetched instead.

Note: **Ephemeral messages cannot be retrieved once sent.**

*This method always makes an HTTP request.*

**Returns:** Message

----

### reply(content, isEphemeral)

| Parameter | Type | Optional |
|-|-|:-:|
| content | string/table |  |
| isEphemeral | boolean | ✔ |

Sends an interaction reply. An initial response is sent on first call of this,
if an initial response was already sent a followup message is sent instead.
If initial response was a deferred response, calling this will properly edit the deferred message.

Returns may not be consistent because blame Discord.
On initial response, expect this to return a boolean value representing success otherwise `false, err`.
To get the sent reply in that case use `Interaction:getReply()`.
On followups and edits, this will return the sent/edited message, otherwise `false, err`.

*This method always makes an HTTP request.*

**Returns:** boolean/Message

----

### replyDeferred(isEphemeral)

| Parameter | Type | Optional |
|-|-|:-:|
| isEphemeral | boolean | ✔ |

Sends a deferred interaction reply.
Deferred replies can only be sent as initial responses.
A deferred reply displays "Bot is thinking..." to users, and once `:reply` is called again, deferred message will be edited.

Returns `true` on success, otherwise `false, err`.

*This method always makes an HTTP request.*

**Returns:** boolean

----

### update(content)

| Parameter | Type |
|-|-|
| content | table/string |

Responds to a component-based interaction by editing the message that the component is attached to.

Returns `true` on success, otherwise `false, err`.

*This method always makes an HTTP request.*

**Returns:** boolean

----

### updateDeferred()

Responds to a component-based interaction by acknowledging the interaction.
Once `update` is called, the components message will be edited.

Returns `true` on success, otherwise `false, err`.

*This method always makes an HTTP request.*

**Returns:** boolean

----

