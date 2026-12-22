<!-- Copied from agent-plugin/shared/replace-provider-calls.md by agent-plugin/scripts/sync.mjs. Edit that file, not this one. -->

# Replacing direct provider calls with Reallm

Read this when the app already calls OpenAI, Anthropic, OpenRouter or another provider itself, through an SDK, `URLSession`, or its own backend.

## Plan before you edit

List every call site first: the file, what it does (one reply, a streamed chat, tool calls, JSON output, images in, something else), the model it uses, and where its key comes from. Then change them one by one. Show the developer the list in one short message if there are more than three, so they can say if one should stay.

## What maps to what

| The app does this today | With Reallm |
| --- | --- |
| Chat Completions / Messages / Responses request, whole reply | `try await Chat(messages:model:).invoke()`, then `reply.output` |
| Streaming (SSE parsing, `AsyncThrowingStream` of deltas) | `for try await event in chat.stream()`: show `.text` pieces as they come, and on `.done(let reply)` append `reply.messages` to the conversation. `LiveReply` does both in SwiftUI on iOS 17+. Use `stream().text` only for a one-off answer: it drops `reply.messages`, so a conversation would lose the model's earlier reasoning |
| `system` / `user` / `assistant` messages | `.system(_:)`, `.user(_:)`, `.assistant(_:)` |
| Images in a user message | `.user("…", images: [.data(imageData)])`, `.url(…)`, or `.image(uiImage)` on iOS |
| `temperature`, `max_tokens`, `reasoning_effort` / thinking budget | `temperature:`, `maxTokens:`, `effort:` (`.off` … `.max`, one scale for every provider) |
| Function calling with a hand-written loop | `@Tool` functions passed as `$name`. Delete the loop: the SDK runs the tools and asks again until the model answers |
| JSON mode / structured outputs + `JSONDecoder` | A `@Structured` type and `chat.invoke(as: MyType.self)` |
| Retry and fallback code around the call | Delete it. Reallm retries and falls back across the project's providers on the server |
| A system prompt hard-coded in the app | A Reallm Prompt keeps it on the server, out of the binary, and lets the developer change it without a release: `save_prompt`, `try_prompt`, `publish_prompt`, then `.prompt("<slug>", input: …)` as the first message and no `model` (the reallm-write-prompts skill). Ask once whether they want that; if not, keep it as `.system(…)` |
| The app's own server that only proxies to a provider | Ask before you touch server code. Once the app talks to Reallm, the proxy may be unused |

Reallm doesn't do image generation, speech, transcription, embeddings or realtime voice. Leave those calls as they are and tell the developer they still need their own key for them.

## Conversations

If the app rebuilds the provider's message array from its own types on every turn, switch the stored history to `[Message]` and append `reply.messages` unchanged. `Message` is `Codable`, so it saves and restores. Rebuilding the history loses the model's reasoning between turns, and in a conversation that starts from a Prompt, an edited assistant message is refused.

If the app needs its own message type for the UI, keep both: the UI type for display, `[Message]` for what goes to Reallm.

## Models

Keep each call on the model it used, under the id the project's provider uses for it (`search_models`). If the project uses OpenRouter and the app called OpenAI directly, `gpt-5-mini` becomes `openai/gpt-5-mini`. When two call sites use the same model for the same kind of job, an alias (`save_alias`) makes it one setting in the console. Suggest it; don't create aliases unasked.

## Afterwards

- Remove the provider SDK's package dependency if nothing else uses it.
- Remove the key from every place it was: code, `Info.plist`, `.xcconfig`, `.xcscheme` environment variables, environment files, `Secrets.swift`-style files and CI settings in the repo. Search again with the command from the skill to be sure.
- Remove settings screens that only asked the person for their own API key, if the developer agrees.
- A key that shipped in a released build, or was ever committed, is exposed: deleting the file leaves it in git history and in every copy of the app. Suggest a new one for Reallm (pasted on the console's Providers page, see developer-handoffs.md) and revoking the old one once this release is out.
