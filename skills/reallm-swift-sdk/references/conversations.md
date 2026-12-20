<!-- Copied from docs-site/src/content/docs/sdk/conversations.md by agent-plugin/scripts/sync.mjs. Edit that page, not this file. -->

# Conversations

Keep a conversation going, save it, and start one from a Prompt kept on the server. (https://docs.reallm.dev/sdk/conversations/)

A reply's own messages (the assistant's turns, the tools' results and the model's reasoning) come back in `reply.messages`. Add them to your list unchanged:

```swift
var messages: [Message] = [.system("You're a stylist."), .user("What should I wear in Kyiv?")]
let reply = try await Chat(messages: messages, model: "alias-smart", tools: [$getWeather]).invoke()
messages += reply.messages
messages.append(.user("And tomorrow?"))
```

## Keep it append-only

Some providers tie the model's earlier thinking to the exact conversation before it. Claude's thinking blocks are signed, for example. Editing, reordering or removing earlier messages costs the model that thinking, so add to the end and leave the rest as it came back.

## Saving

`Message` is `Codable`, so the whole list can be saved and restored, including a conversation that starts with a Prompt.

```swift
let data = try JSONEncoder().encode(messages)
let restored = try JSONDecoder().decode([Message].self, from: data)
```

## Starting from a Prompt

Keep your system prompt on the server instead of in the app, where it can be read out of the binary. Write it in the console as a [Prompt](https://docs.reallm.dev/console/prompts/), with `{{name}}` where your app's input goes, and start the conversation from it:

```swift
var messages: [Message] = [
    .prompt("tarot-reading", input: ["name": "Anna", "card": "Death"]),
    .user("What does it mean?"),
]
let reply = try await Chat(messages: messages).invoke()
messages += reply.messages
```

- **No model.** The Prompt names the alias or model it runs on, so `model` can be left out. Without a model or a `.prompt` first, `invoke()` throws `ReallmError.modelRequired`.
- **Input** is any `Encodable` value: a dictionary or your own struct.
- **The version.** Each reply's messages carry the Prompt version they ran (`reply.promptVersion`). Keep them in the list, and the conversation stays on that version after you publish a new one. New conversations get the new one. To ask for a version yourself, pass `version:`.
- **The text never reaches the app.** Not in a reply, an error or a stream.
- **Replies go back as they came.** In a Prompt conversation, an assistant message the app changed is refused. `messages += reply.messages` does the right thing.
