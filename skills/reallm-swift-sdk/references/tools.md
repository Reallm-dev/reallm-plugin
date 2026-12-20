<!-- Copied from docs-site/src/content/docs/sdk/tools.md by agent-plugin/scripts/sync.mjs. Edit that page, not this file. -->

# Tools

Turn a Swift function into a tool with @Tool. The SDK runs the loop. (https://docs.reallm.dev/sdk/tools/)

Mark a function `@Tool` and pass it as `$name`. Its doc comment tells the model what it does and what each parameter means.

```swift
/// Current weather for a city.
/// - Parameters:
///   - city: The city to look up.
///   - unit: Celsius or Fahrenheit.
@Tool
func getWeather(city: String, unit: TempUnit = .celsius) async throws -> String {
    try await weatherService.summary(for: city, in: unit)
}

@Structured
enum TempUnit: String { case celsius, fahrenheit }

let reply = try await Chat(messages: messages, model: "alias-smart", tools: [$getWeather]).invoke()
```

The SDK runs the loop: it asks the model, runs the tools it calls (at the same time, when it calls several), sends their results back, and asks again until the model answers.

- **A tool that throws doesn't end the chat.** The model is told what went wrong and can try something else.
- **`maxToolRounds`** (10 by default) stops a model that never stops calling tools, with `ReallmError.toolRoundsExceeded`.

## Parameters and return values

- **Parameters** can be `String`, numbers, `Bool`, `Date`, arrays and optionals of those, or `@Structured` types. A parameter with a default may be left out by the model.
- **Return** a `String`, nothing, any `Encodable` (sent as JSON), or `ToolOutput(text:images:)` to hand the model images too.

## Tools on an object

On a method, `self.$search` is a tool that uses the object, such as a view model or a database, whose state the model never sees. The type must be `Sendable`, an actor, or `@MainActor`.

What a tool on an actor or the main actor returns must be `Sendable`, since it crosses to the SDK's task. A default value is evaluated outside the actor too, so it can't read the actor's own state. Give such a parameter an optional type and read the state inside the function.

## Asking for a tool call

```swift
Chat(messages: messages, model: "alias-smart", tools: [$getWeather], toolChoice: .tool($getWeather))
```

`toolChoice` takes `.auto`, `.none`, `.required` (call some tool first) or `.tool(_:)` (call this one). It applies to the first round only. Some Claude models refuse a forced choice, and Reallm then asks them in words instead. They almost always comply, but it's a strong instruction rather than a guarantee.

## Without the macro

Build a `Tool` with a JSON schema and a function that takes the arguments as JSON:

```swift
let lookup = Tool(
    name: "lookup",
    description: "Finds a word in the dictionary.",
    parameters: ["type": "object", "properties": ["word": ["type": "string"]], "required": ["word"]]
) { arguments in
    let word = try JSONDecoder().decode([String: String].self, from: arguments)["word"] ?? ""
    return ToolOutput(try await dictionary.define(word))
}
```

## When a chat fails after a tool ran

A failure after a tool has already run throws `ChatInterrupted`, carrying `messages` so far. Add them to your list instead of running the tools again. They're always a valid history: a call that never ran gets a failed result.

## The model's thinking through a tool loop

Each assistant message Reallm returns carries the provider's own record of that turn, such as Claude's signed thinking blocks. The SDK keeps it on the message and sends it back unchanged, so the model keeps its reasoning across tool rounds and later turns. Keep the conversation append-only: see [Conversations](conversations.md).
