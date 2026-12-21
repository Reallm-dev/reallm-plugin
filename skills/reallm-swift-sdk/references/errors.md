<!-- Copied from docs-site/src/content/docs/sdk/errors.md by agent-plugin/scripts/sync.mjs. Edit that page, not this file. -->

# Errors

Every ReallmError case, what causes it, and what to do. (https://docs.reallm.dev/sdk/errors/)

The SDK throws `ReallmError` for what it knows about, `URLError` for network failures, and `DecodingError` when a structured reply doesn't match your type. A failure after a tool has run is `ChatInterrupted`, carrying the `messages` so far.

| Case | What happened | What to do |
| --- | --- | --- |
| `notConfigured` | A `Chat` before `Reallm.configure` | Call `configure` at launch |
| `appAttestUnavailable` | App Attest can't run here (the Simulator, a Mac) and there's no developer token | Set a developer token (named as `create_developer_token`'s note says) in the Xcode scheme |
| `rejected(status:code:message:)` | Reallm or the provider refused the request. `code` is the reason, such as `no_provider_configured` or `invalid_developer_token` | See [HTTP errors](https://docs.reallm.dev/api/errors/) for every code |
| `replyFailed(code:message:)` | A reply failed after it started. `stream_interrupted` when the stream broke or ended early | Treat what arrived as unfinished. Try again |
| `invalidResponse` | A reply the SDK couldn't read | Try again |
| `toolRoundsExceeded(limit:)` | The model kept calling tools past `maxToolRounds` | Raise `maxToolRounds`, or change the tools |
| `modelRequired` | No `model`, and the messages don't start with `.prompt(…)` | Pass a model, or start from a Prompt |
| `blocked` | A safeguard, a provider's content filter, or Apple's guardrails stopped the request or the reply. It never says which | Tell the person you can't help with that. Nothing from the turn joins the conversation |
| `tooLong(maxCharacters:input:)` | A message, or a Prompt's input (`input` names it), is longer than a safeguard allows. Nothing was sent | Shorten it. `maxCharacters` is the limit |
| `tooManySimultaneousRequests(limit:retryAfter:)` | Your account already has as many requests in progress as its plan allows | Try again after `retryAfter` seconds. A `limit` of 0 means chat is off for the account |
| `allowanceUsedUp(allowance:resetsAt:)` | The person used up one of the project's allowances (`allowance` is its slug). No provider ran | Tell them when it resets (`resetsAt`, a `Date?`: nil for an allowance in total), and offer the upgrade if a plan gives more |
| `signInRequired(allowance:)` | An allowance counts signed-in people only, and nobody is signed in | Ask them to sign in; then set `Reallm.userID`, or let Firebase Auth's user be picked up |
| `monthlyRequestsUsedUp(limit:resetsAt:)` | Your account used its plan's requests for the month, on Free or Indie | They start again at `resetsAt`, or at once on a bigger plan |
| `appleModelUnavailable(_:)` | Apple's model can't run right now | Check `availability`, or use `.or("alias-…")` |
| `unsupportedByAppleModel(_:)` | The chat asks Apple's model for something it can't do | Read the message: it says what |

## Errors that leave the app key alone

When a refresh of the entree token fails, the SDK keeps the device's App Attest key, except when the server says `device_not_found` or `signature_invalid`. Then it makes a new key and attests it on the next request. A network failure keeps the key too.

## A stream that breaks

A stream that breaks partway always throws, after the text it already yielded. It never looks finished.

```swift
do {
    for try await piece in chat.stream().text { reply += piece }
} catch ReallmError.replyFailed(let code, _) {
    // `reply` is an unfinished answer. code == "stream_interrupted" when the connection broke.
}
```
