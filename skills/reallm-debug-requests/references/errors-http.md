# Errors

Every error code Reallm returns, its status, and what to do about it. (https://docs.reallm.dev/api/errors/)

Reallm's own errors are JSON with a machine-readable code:

```json
{"error": "<code>", "detail": "<a sentence for people>"}
```

Some carry more fields, listed below. A provider's own error is passed through with its status: OpenAI-compatible providers' as they sent it, and Anthropic's and OpenAI's translated to `{"error": {"code", "message"}}`. Every chat response, errors included, carries `Reallm-Request-Id`.

In the Swift SDK, most of these arrive as `ReallmError.rejected(status:code:message:)` with the code below, and a few have cases of their own. See [SDK errors](errors-sdk.md).

## Getting an entree token

| Status | Code | Means | Do |
| --- | --- | --- | --- |
| 401 | | Missing, unknown or revoked app key (`{"detail": ...}`) | Check the app key |
| 400 | `challenge_expired` | The challenge was spent, expired or never issued | Get a new challenge |
| 400 | `invalid_attestation` | The attestation failed a check | Check the app's team id, bundle id and App Attest environment |
| 400 | `invalid_assertion` | Only one assertion header, or a bad challenge | Send both headers |
| 400 | `bundle_mismatch` | The key belongs to another team id or bundle id | Check the app record |
| 403 | `device_not_found` | No attested key with that id | Attest a new key |
| 403 | `counter_replay` | The assertion's counter didn't go up | Sign a fresh challenge |
| 403 | `signature_invalid` | The signature doesn't verify | Attest a new key |
| 403 | `unattested_not_allowed` | Developer tokens are off for this app | Turn them on in the app's settings |
| 403 | `invalid_developer_token` | Unknown, revoked or expired developer token | Make a new one |

## Chat: before any provider runs

| Status | Code | Means |
| --- | --- | --- |
| 401 | `invalid_token` | Missing, unknown or expired entree token. Get a new one |
| 413 | `request_too_large` | The body is over 20 MiB |
| 400 | `invalid_json` | The body isn't JSON |
| 400 | `invalid_request` | Not a JSON object, no `model` and no Prompt, a bad `reallm` object, or an assistant message changed in a Prompt conversation |
| 400 | `model_runs_on_device` | An `@apple/` model, which runs on the device through the SDK |
| 400 | `too_long` | A message or Prompt input is over a safeguard's character limit. Has `max_chars`, and `input` for a Prompt input |
| 400 | `safeguard_blocked` | A safeguard stopped the request |
| 400 | `invalid_prompt_input` | The input fails the Prompt version's variables |
| 400 | `no_tool_model` | The request has tools, and every model left can't call them |
| 403 | `sign_in_required` | An allowance needs a signed-in person, and neither the request nor its device has a user. Has `allowance` |
| 403 | `no_provider_configured` | No enabled provider, none of the pinned kind, or an alias with nothing left to run |
| 403 | `model_not_allowed` | The project allows only listed models, and this one isn't listed |
| 403 | `prompt_disabled` | The Prompt is off, or has no live version |
| 404 | `model_unavailable` | Every enabled provider's model list lacks the model |
| 404 | `unknown_alias` | No enabled alias with that slug |
| 404 | `unknown_prompt` | No Prompt with that slug |
| 404 | `unknown_prompt_version` | The requested version doesn't exist |
| 409 | `prompt_not_runnable` | The version's alias was deleted, and it has no model |
| 409 | `prompt_version_disabled` | The pinned version is off, and the live one can't take the input |
| 429 | `allowance_used_up` | This person or device has used all of an [allowance](https://docs.reallm.dev/console/allowances/). Has `allowance` and `resets_at`, and a `Retry-After` header unless it's in total |
| 429 | `too_many_simultaneous_requests` | The account has its plan's number of requests in progress. Has `limit` and `retry_after`, and a `Retry-After` header |
| 429 | `monthly_requests_used_up` | The account used its plan's requests this month, on Free or Indie. Has `limit` and `resets_at` |

## Chat: from the providers

| Status | Code | Means |
| --- | --- | --- |
| 422 | `safeguard_blocked` | A finished reply tripped a safeguard. The provider ran and is billed |
| 502 | `provider_unreachable` | The last attempt couldn't connect |
| 504 | `provider_timeout` | The last attempt timed out, or the request's deadline passed |
| any | the provider's | Every provider failed, and this is the last one's error |

## In a stream

A stream that has started keeps HTTP status 200 and ends with an error event instead of `[DONE]`: `safeguard_blocked`, `stream_interrupted`, or the provider's own error. See [Streaming](https://docs.reallm.dev/api/chat/#streaming).
