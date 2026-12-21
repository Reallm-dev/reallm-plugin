---
name: reallm-debug-requests
description: Find out why a Reallm chat failed or never arrived, and fix it - ReallmError and HTTP error codes like invalid_attestation, appAttestUnavailable, no_provider_configured, model_not_allowed, model_unavailable, invalid_developer_token, too_many_simultaneous_requests and stream_interrupted, read through the request logs with Reallm's MCP tools. Use it whenever an app using Reallm gets an error, a reply is empty or cut off, first_request stays false, or someone asks why a Reallm request failed, was slow or cost what it did.
metadata:
  author: Reallm
  homepage: https://docs.reallm.dev
---

# Why did that Reallm request fail?

Work from evidence: the error the app got, and Reallm's log of the request. Every chat Reallm receives is logged with its model, provider, each attempt, tokens, cost and timing (never the message text), and every response carries a `Reallm-Request-Id` header.

## 1. Get the error

Find what the app actually threw: the Xcode console, a test, or ask the developer to paste it. A `ReallmError` case and its `code` usually say it outright. Look the code up in [references/errors-sdk.md](references/errors-sdk.md) (Swift cases) and [references/errors-http.md](references/errors-http.md) (every code, what it means, what to do).

## 2. Check whether Reallm saw it

With Reallm's MCP tools:

1. `get_setup_status` with the project and the app's `app_id`. `attention` lists problems Reallm already knows about (a provider refusing its key, a provider's model list that couldn't load, a developer token about to expire). `app_requests` says whether this app has sent anything at all.
2. `list_requests` for the project, newest first. Filter by `app_id`, `outcome` and `source` (`device` for an attested iPhone, `developer_token` for the Simulator or a Mac). `q` takes a request id from the `Reallm-Request-Id` header.
3. `get_request` on the one that failed: its attempts show which providers ran, in what order, and what each answered.

No request logged at all means the chat never got as far as chat: it failed while getting in (an entree token, the errors in the first table of errors-http.md), it never left the device, or it went to another project or app key.

## 3. The usual causes

| What you see | Likely cause | Fix |
| --- | --- | --- |
| `appAttestUnavailable` in the Simulator or on a Mac | No developer token | `create_developer_token`, then set it in a scheme that isn't shared, as its note says |
| `invalid_developer_token` | Expired (14 days by default), revoked, or for another app | Make a new one |
| `unattested_not_allowed` | The app's developer tokens are switched off | The console's app page, Developer tokens tab |
| `invalid_attestation` on a device | The app's App Attest environment doesn't match the build (Xcode builds attest in `development`, TestFlight and App Store in `production`), or the team id or bundle id is wrong | `set_app_attest_environment`, or fix the app record to the exact `PRODUCT_BUNDLE_IDENTIFIER` and `DEVELOPMENT_TEAM` |
| `401` with no code while getting in | The app key is wrong, revoked, or from another project | Compare with `list_apps` |
| `invalid_request`, "The body needs a model" (the log's requested model is empty) | The `Chat` has no `model` and doesn't start from a Prompt, or the build that ran isn't the current code | Pass `model:`; rebuild and run again |
| `no_provider_configured` | No enabled provider, or none of the pinned `provider:` kind | Add or enable one |
| `model_unavailable` | No enabled provider serves that model id | `search_models` for the provider's own id (`openai/gpt-5-mini` on OpenRouter, `gpt-5-mini` on OpenAI) |
| `model_not_allowed` | The project allows only listed models | `allow_models` on the provider, or pick a listed one |
| `unknown_alias` | No enabled alias with that slug | `list_aliases` |
| A provider's own 401 or 403 | The provider key is wrong or out of credit | The developer replaces it on the console's Providers page |
| `too_many_simultaneous_requests` | The plan's limit of requests in progress | Retry after `retry_after`; a burst of parallel calls in the app is often the cause |
| `monthly_requests_used_up` | The month's requests are used up on Free or Indie | They start again at `resets_at`, or on a bigger plan |
| `replyFailed` / `stream_interrupted` | The stream broke after output started | Treat the text as unfinished and let the person retry |
| `blocked` / `safeguard_blocked` | A safeguard or content filter | Expected behaviour; show a calm message |

## 4. Fix, then prove it

Make the smallest fix, have the app send one message again, and check the new row in `list_requests` (or `get_setup_status` showing `first_request: true` during setup). Say what was wrong in one sentence, what you changed, and how you know it works now.

Billing, plans and deletes aren't reachable from the tools: if the fix is one of those, tell the developer where it is in the console (https://console.reallm.dev).
