#### *extends Snowflake*

Represents a [Discord Interaction](https://discord.com/developers/docs/interactions/receiving-and-responding#interactions)
allowing you to respond and reply to user interactions.

*Instances of this class should not be constructed by users.*

## Properties

| Name | Type | Description |
|-|-|-|
| applicationId | string | A unique snowflake ID of the application. |
| channel | channel/nil | The Channel object the interaction exists at. Equivalent to `Client:getChannel(Interaction.channelId)`. |
| channelId | string | The Snowflake ID of the channel the interaction was made at. Should always be provided, but keep in mind Discord flags it as optional for future-proofing. |
| data | table | The raw data of the interaction. See [Interaction Data Structure](https://discord.com/developers/docs/interactions/receiving-and-responding#interaction-object-resolved-data-structure) |
| guild | Guild/nil | The Guild object the interaction happened at. Equivalent to `Client:getGuild(Interaction.guildId)`. |
| guildId | string/nil | The Snowflake ID of the guild the interaction happened at, if any. |
| locale | string | The user's client language and locale. |
| member | member/nil | The member who interacted with the application in a guild. |
| message | message/nil | The message the interaction was attached to. Currently only provided for components-based interactions. |
| token | string | The interaction token. What allows you to responds to a specific interaction. This is a secret and shouldn't be exposed, if leaked anyone can send messages on behalf of your bot. |
| type | number | The Interaction type, see interactionType enum. |
| user | user | The User object of who interacted with the application, should always be available. |
| version | string | The interaction version. (Currently not useful at all) |

## Methods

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

Modifies a previously sent interaction response. If response `id` was not provided, initial interaction response is edited instead.

Note: **Ephemeral messages cannot be modified once sent.**

*This method always makes an HTTP request.*

**Returns:** Message

----

### getReply(id)

| Parameter | Type | Optional |
|-|-|:-:|
| id | Message-ID-Resolvable | ✔ |

Fetches a previously sent interaction response. If response `id` was not provided, the original interaction response is fetched instead.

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

*This method always makes an HTTP request.*

**Returns:** TODO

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

Responds to a component-based interaction by modifying the original bot's message the components were attached to.

Returns `true` on success, otherwise `false, err`.

*This method always makes an HTTP request.*

**Returns:** boolean

----

### updateDeferred()

Responds to a component-based interaction by acknowledging the interaction,
where the next used `reply`/`update` methods will update the original bot message.

Returns `true` on success, otherwise `false, err`.

*This method always makes an HTTP request.*

**Returns:** boolean

----

