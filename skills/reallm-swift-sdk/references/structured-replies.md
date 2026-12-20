<!-- Copied from docs-site/src/content/docs/sdk/structured-replies.md by agent-plugin/scripts/sync.mjs. Edit that page, not this file. -->

# Structured replies

Get a typed Swift value back instead of text, with @Structured. (https://docs.reallm.dev/sdk/structured-replies/)

```swift
@Structured
struct Outfit {
    /// What to wear on top.
    let top: String
    let umbrella: Bool
}

let outfit = try await chat.invoke(as: Outfit.self)
```

The JSON schema comes from the declaration, and doc comments become the fields' descriptions. If the chat has tools, they run first, then the model answers in the shape you asked for.

- `@Structured` works on structs and on enums with raw values, which become a fixed set of choices.
- Fields can be the same types tool parameters take: `String`, numbers, `Bool`, `Date`, arrays and optionals of those, and other `@Structured` types.
- When the reply doesn't match the type, `invoke(as:)` throws a `DecodingError`.
