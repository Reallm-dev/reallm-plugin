# Providers

Add your provider keys, put them in order, and how retries and fallback decide who answers. (https://docs.reallm.dev/console/providers/)

A provider is a platform Reallm calls directly with your provider key. Seven kinds:

| Kind | `provider` value | Notes |
| --- | --- | --- |
| Anthropic | `anthropic` | Called through Anthropic's own Messages API. Replies come back in OpenAI's format |
| OpenAI | `openai` | Called through OpenAI's Responses API, so reasoning models keep their reasoning through tool loops. Replies come back in Chat Completions format |
| OpenRouter | `openrouter` | Takes OpenRouter's provider routing options |
| Groq | `groq` | |
| Together AI | `together` | |
| Fireworks AI | `fireworks` | |
| Custom | `custom` | Any server with OpenAI's Chat Completions API, by its address |

[Intelligent Routing](#decision-providers) has one more kind, TypeSafe, which answers decisions only.

A provider's address must be https and public. Your provider key is encrypted on the server and shown only as its last 4 characters. Replacing it takes effect on the next request.

## Order and fallback

Drag providers into the order you want. Chat tries the enabled ones top to bottom. Switch one off without losing its place.

Reallm skips a provider when its model list is known and lacks the model, or when the request has tools and the provider says the model can't call them. A provider whose list hasn't been fetched yet is tried. Lists are fetched with your key when you add a provider, and you can refresh them.

Each provider gets `1 + retries` attempts, then the next one is tried:

| An attempt ends with | Then |
| --- | --- |
| A connection error, a timeout, 408, 409, 429, or any 5xx | Retry the same provider, then move on |
| A stream that fails or ends before any output | Retry, then move on |
| 401, 402, 403 or 404 | Move on without retrying |
| A context too long for the model | Move on without retrying |
| A request this provider can't express | Move on without retrying |
| Any other 400, 413 or 422 | Stop, and return it to the app |

Between retries Reallm honours `Retry-After` up to 10 seconds, else waits half a second, then a second. Retries and fallback stop at the first output.

When every attempt fails, the app gets the last provider's error, or `502 provider_unreachable` when the last attempt couldn't connect, or `504 provider_timeout` when it timed out or the deadline passed.

## Pinning one kind

`Chat(provider: "anthropic")`, or `"reallm": {"provider": "anthropic"}` over HTTP, tries only your enabled Anthropic providers, with no fallback to other kinds.

## OpenRouter options

OpenRouter's provider routing passes through with OpenRouter's own names: `order`, `only`, `ignore`, `sort` (price, throughput or latency), `allow_fallbacks`, `require_parameters`, `data_collection`, `zdr`, `quantizations` and `max_price`. They apply only to attempts that go to OpenRouter. An OpenRouter provider can also require zero data retention or deny data collection for every request.

## Thinking and reasoning

`effort` is one scale for every provider, from `none` to `max`. Each provider gets it in its own field. Claude's thinking is kept through tool calls and into later turns: the reply carries Anthropic's signed blocks, and the app sends them back unchanged. Anthropic's prompt caching is a project setting, on by default.

## Decision providers

A decision provider's key can run decision models, the models [Intelligent Routing](intelligent-routing.md) asks which case a request falls under. OpenRouter and OpenAI providers are decision providers too, so the key you chat through can do both. TypeSafe (`typesafe`) answers decisions only, never chat: it's listed apart under Decision providers, with no place in the provider order, and an alias can't answer with its models.
