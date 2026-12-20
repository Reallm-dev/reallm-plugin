<!-- Copied from docs-site/src/content/docs/sdk/streaming.md by agent-plugin/scripts/sync.mjs. Edit that page, not this file. -->

# Streaming

Show a reply as it's written, with stream events or LiveReply in SwiftUI. (https://docs.reallm.dev/sdk/streaming/)

```swift
for try await event in chat.stream() {
    switch event {
    case .thinking(let text): …          // The model's reasoning, as it's written.
    case .text(let text): …              // The answer, as it's written.
    case .toolStarted(let call): …       // A tool is running.
    case .toolFinished(let call): …      // With its output, or what went wrong.
    case .roundFinished(let messages): … // Everything the reply added so far.
    case .done(let reply): …             // The whole reply, with reply.messages.
    }
}
```

For the answer's text alone:

```swift
for try await piece in chat.stream().text {
    label.text += piece
}
```

A stream runs the same tool loop as `invoke()`: when the model calls tools, you get `.toolStarted` and `.toolFinished`, then the next round streams in.

## A stream never looks finished when it isn't

Reallm holds a stream back until the provider produces output, so a provider that fails before then can be retried or swapped for the next one without the app seeing it. After the first output there's no more fallback.

If the stream breaks after that, between the app and Reallm or between Reallm and the provider, the SDK throws `ReallmError.replyFailed` after the text it already gave you. The code is `stream_interrupted` when the connection broke or ended early. Treat the text you have as an unfinished reply.

## `LiveReply` in SwiftUI

On iOS 17 and later, `LiveReply` collects a streamed reply for a view.

```swift
@State private var reply = LiveReply()

var body: some View {
    ForEach(Array(reply.parts.enumerated()), id: \.offset) { _, part in
        PartView(part)
    }
    if !reply.runningTools.isEmpty { ProgressView() }
    Button("Ask") { reply.start(chat) }
}
```

| Property | What it is |
| --- | --- |
| `parts` | Reasoning, tool calls and text so far, in order |
| `output` | The answer's text so far |
| `runningTools` | Tools running right now |
| `messages` | What the reply added, even if it failed or was cancelled |
| `response` | The whole `ChatResponse`, once it's done |
| `error` | What went wrong, if it did |
| `isRunning`, `isBlocked` | Whether it's under way, and whether a safeguard or a content filter stopped it |

Creating a `LiveReply` sends nothing. `start(_:)` sends the chat and `cancel()` stops it. When a reply is blocked partway, `LiveReply` takes away the text that had arrived.
