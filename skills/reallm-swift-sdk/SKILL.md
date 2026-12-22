---
name: reallm-swift-sdk
description: Write Swift code with the Reallm SDK - Chat, streaming and LiveReply, multi-turn conversations, @Tool tool calling, @Structured typed replies, server-side Prompts, images, Apple's on-device and Private Cloud Compute models, and ReallmError handling. Use it whenever code in an app imports Reallm or ReallmApple, or someone asks to add an AI feature, a chat screen, tools, JSON output or streaming to an app that uses Reallm, even if they don't say "Reallm".
metadata:
  author: Reallm
  homepage: https://docs.reallm.dev
---

# Writing code with the Reallm Swift SDK

The SDK is the Swift package `Reallm` (plus the optional `ReallmApple` product for Apple's own models). It handles App Attest, the short-lived tokens, retries, the tool loop and streaming. Write against it, never against Reallm's HTTP API from Swift.

If the app isn't set up with Reallm yet (no `Reallm.configure` anywhere), use the reallm-setup skill first.

## The shape of every call

```swift
import Reallm

// Once, at launch (App.init or didFinishLaunching). The app key isn't a secret.
Reallm.configure(appKey: "my-project-Ab12Cd34Ef")

// Anywhere after that.
var messages: [Message] = [.system("You're a concise assistant."), .user(question)]
let reply = try await Chat(messages: messages, model: "alias-smart").invoke()
messages += reply.messages        // append-only, unchanged
show(reply.output)
```

- `model`: the provider's model id, or `alias-<slug>`. Leave it out only when the conversation starts with `.prompt(…)`.
- `invoke()` waits for the whole reply. `stream()` yields it as it's written. `invoke(as:)` returns a typed value.

## Pick the pattern

| The feature | Use | Read |
| --- | --- | --- |
| One answer, shown when it's done | `invoke()`, `reply.output` | [chat.md](references/chat.md) |
| A chat screen, text appearing as it's written | `for try await piece in chat.stream().text`; on iOS 17+ in SwiftUI, `LiveReply` | [streaming.md](references/streaming.md) |
| Several turns | `messages += reply.messages`, unchanged; `Message` is `Codable` for saving | [conversations.md](references/conversations.md) |
| The model looks things up or acts in the app | `@Tool` functions passed as `$name`; the SDK runs the loop | [tools.md](references/tools.md) |
| A typed value (a list, a classification, a form) | `@Structured` type + `invoke(as:)` | [structured-replies.md](references/structured-replies.md) |
| A system prompt kept on the server, versioned | `.prompt("slug", input: …)` first, no `model` | [conversations.md](references/conversations.md) |
| Free, on-device or Private Cloud Compute | `ReallmApple`: `Reallm.Apple.onDevice.or("alias-…")` | [apple-models.md](references/apple-models.md) |
| Images in | `.user("…", images: [.data(imageData)])`, `.url(…)`, `.image(uiImage)` | [chat.md](references/chat.md) |
| What can go wrong, and what to show | `ReallmError` cases | [errors.md](references/errors.md) |

Read the reference for the pattern before writing it: the details (which types tool parameters can take, what `LiveReply` exposes, what Apple's models refuse) are there, and they're exact.

## A chat screen, streamed and append-only

The pattern most apps need. `stream().text` is fine for a one-off answer, but a conversation needs the `.done` event, which carries the messages to keep:

```swift
@MainActor @Observable
final class ConversationModel {
    private(set) var messages: [Message] = [.system("…")]   // what goes to Reallm, append-only
    private(set) var liveText = ""                         // the reply as it's written
    private(set) var failure: String?

    func send(_ text: String) async {
        let outgoing = messages + [.user(text)]
        liveText = ""; failure = nil
        do {
            for try await event in Chat(messages: outgoing, model: "alias-chat").stream() {
                switch event {
                case .text(let piece): liveText += piece
                case .done(let reply): messages = outgoing + reply.messages
                default: break
                }
            }
        } catch let interrupted as ChatInterrupted {
            messages = outgoing + interrupted.messages   // tools already ran: keep what they added
            failure = "The reply stopped partway. Try again."
        } catch {
            failure = describe(error)   // your mapping of ReallmError cases (errors.md); `messages` is unchanged, so the person can retry
        }
    }
}
```

Keep the person's message out of `messages` until a reply succeeds, so a failed turn leaves the history as it was. Show it in the UI from your own display list. On iOS 17+ `LiveReply` does the same bookkeeping for a view ([streaming.md](references/streaming.md)).

## Things that bite

- **Append-only conversations.** Don't rebuild, edit, reorder or trim earlier messages: the model loses its earlier reasoning, and in a Prompt conversation an edited assistant message is refused. To show something different in the UI, keep a separate display model.
- **A stream that throws after text arrived didn't finish.** `ReallmError.replyFailed` (`stream_interrupted`) comes after the text already yielded. Show it as unfinished, never as a complete answer.
- **`blocked`** means a safeguard, a provider's content filter or Apple's guardrails stopped it, and it never says which. Tell the person you can't help with that; nothing from the turn joins the conversation.
- **`ChatInterrupted`** after a tool ran carries `messages`: append them rather than running the tools again.
- **Tools on an object** need it to be `Sendable`, an actor or `@MainActor`; what an actor's tool returns must be `Sendable`.
- **No `baseURL`** for Reallm's own server: it defaults to `https://api.reallm.dev`.
- **In the Simulator**, `appAttestUnavailable` means no developer token is set in the scheme (see `create_developer_token`), not a bug in the code.
- **Concurrency:** `invoke()` and `stream()` are `async`. Call them from a `Task` tied to the view or view model's lifetime, and cancel it when the screen goes away. Update UI state on the main actor.

## Up to date

These references are copies of https://docs.reallm.dev. If something here doesn't compile against the package in the project, the package's own declarations win: read them in the package checkout (`Reallm/Sources/Reallm/`).
