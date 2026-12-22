# What each AI feature becomes in Reallm

## Calls

| Today | Reallm |
| --- | --- |
| Chat Completions, Messages, Responses, Gemini `generateContent` | `Chat(messages:model:).invoke()` |
| Streaming of any kind | `chat.stream()`; `LiveReply` in SwiftUI on iOS 17+ |
| `system` / `user` / `assistant` | `.system`, `.user`, `.assistant` |
| Images in a message | `.user("…", images: [.data(imageData)])`, `.url(…)`, `.image(uiImage)` |
| `temperature`, `max_tokens`, reasoning effort, a thinking budget | `temperature:`, `maxTokens:`, `effort:` (one scale for every provider) |
| Function calling, with the app's own loop | `@Tool` functions passed as `$name`; the SDK runs the loop |
| JSON mode, a JSON schema, structured outputs | a `@Structured` type, `invoke(as:)` |
| Gemini's or OpenAI's model ids | the project's provider's ids (`search_models`): on OpenRouter `google/gemini-2.5-flash`, `openai/gpt-5-mini` |
| Choosing a model per user tier in code | an alias per tier, or one alias and allowances per plan (reallm-choose-models, reallm-limit-usage) |
| A fallback to another provider in code | the alias's targets in order, or the project's provider order |

## Around the calls

| The server does this | In Reallm |
| --- | --- |
| Holds the provider key, forwards the request | Reallm does it. App Attest replaces the server's "is this my app?" check |
| Checks the user is signed in before answering | An allowance with **Ask them to sign in** for signed-out people, and `Reallm.userID` from the app's sign-in |
| Counts messages or tokens per user per day or month | An allowance: who (each user or each device), how much, messages or tokens, the period |
| Gives paying users more, or no limit | Allowance plans (`save_allowance_plan`), and `Reallm.plan` set from the app's own StoreKit check. Reallm never checks purchases |
| Sells credits that run down and get topped up | An allowance **in total** counts down but doesn't top up by purchase. Ask: is a monthly amount per plan close enough? If not, the credit balance stays on the server and the app checks it before chatting |
| Keeps the system prompt secret | A Prompt: its text never reaches the device |
| Fills the prompt with the user's data from the database | A Prompt input the app sends, if the app has the data; a `@Tool` that calls the developer's API, if only the server has it |
| Moderation before or after the model | Safeguards (blocked phrases, length limits, Prompt leaks), or the provider's own filter. A moderation model call stays on the server |
| Saves conversations | The app saves `[Message]` (it's `Codable`); a server copy stays the developer's |
| Logs requests and costs | Reallm logs every request with model, tokens and cost, never the text (`list_requests`, `get_usage`) |

## What stays

Image generation, speech, transcription, embeddings, realtime voice, anything a server runs on its own (scheduled jobs, push text, batch work), Android and web clients, and the routes that installed app versions still call. Leave them, and name them in the plan so nobody's surprised.
