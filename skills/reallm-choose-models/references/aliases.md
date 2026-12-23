# Aliases

A name your code calls. Which models answer it, in what order and how hard they think lives in the console. (https://docs.reallm.dev/console/aliases/)

An alias is a name your app calls instead of a model id:

```swift
Chat(messages: messages, model: "alias-smart")
```

Behind `alias-smart`, set in the console:

- **Targets**, in order: each a provider and the model id it gets, with its own effort and OpenRouter options. The first answers; the rest are backups.
- **Retries** and **prompt caching**, if the alias should differ from the project.

Change an alias and the next request follows. No app update.

An alias can also pick its models by what's being asked, with [Intelligent Routing](intelligent-routing.md): you describe kinds of request in your own words, give each its models, and a decision model picks.

## How an alias runs

- The alias's targets run in the alias's own order, not the provider order.
- The alias wins for anything it sets. The app's `effort`, `retries` and `openRouter` fill in what it doesn't.
- A target whose provider was deleted or is switched off is skipped, never replaced.
- `provider:` on the `Chat` keeps only the targets of that kind.
- Aliases skip the allowed-models list and the providers' model lists: each target is an explicit choice.

## Names

An alias has a **label** people read ("Smart replies") and a **slug** apps call: lowercase letters, digits and hyphens, unique in the project. The app sends `alias-` and the slug.

An unknown or switched-off alias is `404 unknown_alias`. An alias with nothing left to run is `403 no_provider_configured`.

## Try it

The alias editor has Try it beside it: send a message and see which model answered, with its reasoning, tokens, cost and time. On an alias that routes, it lights the path the message took, with every case's percentage.
