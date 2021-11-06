#### *extends Snowflake*

Represents a [Discord Interaction](https://discord.com/developers/docs/interactions/receiving-and-responding#interactions)
allowing you to respond and reply to user interactions.

*Instances of this class should not be constructed by users.*

## Properties

| Name | Type | Description |
|-|-|-|
| applicationId | string | A unique snowflake ID of the application. |
| channel | channel/nil | The channel object of self.channelId. |
| channelId | string | A snowflake ID of the channel the interaction was made in. Should always be provided, but keep in mind Discord flag it as optional for future-proofing. |
| data | table | The raw data of the interaction. See [Interaction Data Structure](https://discord.com/developers/docs/interactions/receiving-and-responding#interaction-object-resolved-data-structure) |
| guild | Guild/nil | The guild object of self.guildId if any. |
| guildId | string/nil | A snowflake ID of the guild the interaction was made in if any. |
| member | member/nil | The member who made the interaction if it was in guild. |
| message | message/nil | The message the interaction was used on. Currently only for components-based interactions. |
| token | string | The interaction token. What allows you to responds to a specific interaction. This is a secret and shouldn't be exposed, if leaked anyone can send messages on behalf of your bot |
| type | number | The Interaction type, see interactionType enum. |
| user | member | The user who made the interaction, should exists always. |
| version | string | The interaction version. (aka not useful at all) |

## Methods

### deleteReply(payload)

| Parameter | Type |
|-|-|
| payload | table/string |

Modifies a response message with the provided id, if no id was provided original response is modified instead.
`payload` is raw Message-alike table, if string is provided it is treated as `content` field

**Ephemeral Messages Cannot be Modified**

*This method always makes an HTTP request.*

**Returns:** Message

----

### editReply(payload, id)

| Parameter | Type | Optional |
|-|-|:-:|
| payload | table/string |  |
| id | Message-ID-Resolvable | ✔ |

Modifies a response message with the provided id, if no id was provided original response is modified instead.
`payload` is raw Message-alike table, if string is provided it is treated as `content` field

**Ephemeral Messages Cannot be Modified**

*This method always makes an HTTP request.*

**Returns:** Message

----

### getReply(id)

| Parameter | Type | Optional |
|-|-|:-:|
| id | Message-ID-Resolvable | ✔ |

Returns a reply message with the provided id, if no id was provided the original response message is returned.

**Ephemeral Messages Cannot be Retrieved**

*This method always makes an HTTP request.*

**Returns:** Message

----

### reply(data, isEphemeral)

| Parameter | Type | Optional |
|-|-|:-:|
| data | string/table |  |
| isEphemeral | boolean | ✔ |

Constructs a new reply to said interaction. If this is the first reply an initial one is sent,
if previous reply was a deferred response, this will edit it to provided content,
otherwise if previous reply is fully sent, this sends a followup response.

Returns may not be constant because blame Discord.

*This method always makes an HTTP request.*

**Returns:** ??

----

### replyDeferred(isEphemeral)

| Parameter | Type | Optional |
|-|-|:-:|
| isEphemeral | boolean | ✔ |

Constructs an initial response that's deferred.
Deferred reply can only be an initial response, and when used it will basically send a message that says
"Bot is thinking...", and once `:reply` is used again it will edit that message.

Returns the newly sent message (?).

*This method always makes an HTTP request.*

**Returns:** Message

----

### update(data)

| Parameter | Type |
|-|-|
| data | table/string |

Responds to a component-based interaction by modifying the original bot's message. `msg` is similar to editReply.

Returns the original modified bot message (?).

*This method always makes an HTTP request.*

**Returns:** Message

----

### updateDeferred()

Responds to a component-based interaction by acknowledging the interaction,
where the next used `reply`/`update` methods will update the original bot message.

Returns the original bot message (?).

*This method always makes an HTTP request.*

**Returns:** Message

----

