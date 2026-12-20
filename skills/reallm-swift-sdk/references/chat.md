<!-- Copied from docs-site/src/content/docs/sdk/chat.md by agent-plugin/scripts/sync.mjs. Edit that page, not this file. -->

# Chat

Configure the SDK once, then send a Chat and read the reply. Every option a Chat takes. (https://docs.reallm.dev/sdk/chat/)

```swift
import Reallm

Reallm.configure(appKey: "my-project-Ab12Cd34Ef")

let reply = try await Chat(messages: [.user("Hi")], model: "alias-smart").invoke()
print(reply.output)
```

## `Reallm.configure`

Call it once, before any `Chat`.

| Parameter | Default | Meaning |
| --- | --- | --- |
| `appKey` | | The app key from the console. It ships in your app and isn't a secret |
| `baseURL` | `https://api.reallm.dev` | The API's address. The SDK adds `/v1` itself, and a trailing `/v1` is fine |

A `Chat` before `configure` throws `ReallmError.notConfigured`. Apple's models are the exception: they run without it, but their runs aren't reported to your console.

## `Chat`

```swift
Chat(
    messages: [Message],
    model: String? = nil,
    temperature: Double? = nil,
    maxTokens: Int? = nil,
    effort: Effort? = nil,
    provider: String? = nil,
    retries: Int? = nil,
    openRouter: OpenRouterOptions? = nil,
    tools: [Tool] = [],
    toolChoice: ToolChoice? = nil,
    maxToolRounds: Int = 10
)
```

| Option | Meaning |
| --- | --- |
| `messages` | `.system(_:)`, `.user(_:images:)`, `.assistant(_:)`, or `.prompt(_:input:version:)` first. See [Conversations](conversations.md) |
| `model` | A model id as your provider names it, or `alias-<slug>` for an [alias](https://docs.reallm.dev/console/aliases/). Leave it out when the conversation starts with a [Prompt](https://docs.reallm.dev/console/prompts/), which names its own |
| `temperature`, `maxTokens` | Passed to the provider |
| `effort` | How much the model reasons: `.off`, `.minimal`, `.low`, `.medium`, `.high`, `.xhigh`, `.max`. One scale for every provider. A level a model doesn't have becomes the nearest one it does |
| `provider` | Pin a provider kind: `"openrouter"`, `"openai"`, `"anthropic"`, `"groq"`, `"together"`, `"fireworks"` or `"custom"`. Only your enabled providers of that kind are tried, with no fallback to other kinds |
| `retries` | 0 to 5 extra attempts per provider. Overrides the project's setting, which defaults to 1 |
| `openRouter` | OpenRouter's provider routing, with OpenRouter's own names: `order`, `only`, `ignore`, `sort`, `allowFallbacks`, `requireParameters`, `dataCollection`, `zdr`, `quantizations`, `maxPrice`. Used only for attempts that go to OpenRouter |
| `tools`, `toolChoice`, `maxToolRounds` | See [Tools](tools.md) |

An alias's own settings win over the `Chat`'s: if the alias sets an effort for a model, that's the effort.

## Reading the reply

`invoke()` waits for the whole reply and returns a `ChatResponse`:

| Property | What it is |
| --- | --- |
| `output` | The final text answer |
| `reasoning` | The model's reasoning, when it gave any |
| `parts` | Everything in order: `.reasoning`, `.toolCall`, `.output` |
| `messages` | What the reply added to the conversation. Append them to your list for the next turn |
| `usage` | `inputTokens` and `outputTokens`, summed over every tool round |
| `promptVersion` | The Prompt version this reply ran, in a Prompt conversation |

To show the reply as it's written, use [`stream()`](streaming.md). For a typed value instead of text, use [`invoke(as:)`](structured-replies.md).

## Images

```swift
.user("What's in this photo?", images: [.data(jpegData)])
.user("And this one?", images: [.url("https://example.com/cat.jpg")])
```

On iOS, `.image(uiImage)` makes JPEG data from a `UIImage`. Images go in by address or as data: JPEG, PNG, GIF or WebP. A request body can be up to 20 MiB.

## Which provider answers

Reallm tries your enabled providers top to bottom, in the order set in the console, skipping any whose model list is known and lacks the model, or whose model can't call tools when you send tools. Each provider gets `1 + retries` attempts before the next one is tried. Retries and fallback stop at the first output, so a stream never switches providers halfway. The details are in [Providers](https://docs.reallm.dev/console/providers/).
