---
name: reallm-migrate-ai-features
description: Move an iOS or macOS app's existing AI features onto Reallm - from direct OpenAI, Anthropic, Gemini or OpenRouter calls, Swift SDKs like MacPaw OpenAI, SwiftOpenAI, SwiftAnthropic or AIProxy, Firebase AI Logic or Vertex AI, or the app's own backend proxy - feature by feature, with hard-coded system prompts moved to server-side Prompts, credit or subscription limits moved to allowances, provider keys taken out of the app, and a plan for what the old backend still has to do. Use it whenever someone wants to switch an app to Reallm, replace their AI backend, stop shipping an API key, or asks what it would take to move to Reallm.
metadata:
  author: Reallm
  homepage: https://docs.reallm.dev
---

# Move an app's AI features to Reallm

A migration is mostly reading and deciding, then a little code per feature. Your job is to find every AI feature yourself, work out what each becomes in Reallm, ask the developer only the few things that are theirs to decide, then move the features one at a time and prove each one works.

The developer knows their app and their users; you know Reallm. Don't ask them what you can read in the code. Do ask before anything that changes what their users get, costs money, or touches their server.

## 1. Find every AI feature (yourself)

Read [references/find-ai-code.md](references/find-ai-code.md) and run its searches on the app and, if it's in the repository or the developer points you to it, the backend. For each feature, note:

- **Where:** the screen or flow, and the file and function.
- **What it does:** one reply, a streamed chat, tool calls, a typed (JSON) reply, images in, something else.
- **Model and parameters:** the model id, temperature, max tokens, effort or thinking.
- **The system prompt:** where it lives (in the app, on the server, fetched from a config) and roughly how long.
- **Where the key is:** in the app (a plist, an xcconfig, code, a remote config), or only on a server.
- **What the server adds around the call**, if it goes through one: checking who the person is, counting credits or a subscription, reading their data (RAG, a database), writing results somewhere, moderation, caching, logging.

Read the backend's route for each call, not just its name: what the server does around the model call decides whether the feature can move.

## 2. Decide what each feature becomes

Use [references/what-maps-where.md](references/what-maps-where.md). In short:

| Today | In Reallm |
| --- | --- |
| A chat or completion call, any provider | `Chat` with the provider's model id or an alias |
| A system prompt in the app | A **Prompt**: kept on the server, versioned, changed without a release (reallm-write-prompts) |
| Function calling | `@Tool` functions run on the device |
| JSON mode, structured outputs | `@Structured` + `invoke(as:)` |
| Retries and fallback code | Gone: Reallm does it across the project's providers |
| A server counting messages, credits or a subscription's quota | **Allowances**, per user or device, with plans (reallm-limit-usage) |
| A server checking the person is a paying user before calling the model | `Reallm.plan` from the app's StoreKit check, plus an allowance per plan |
| A server that only proxies to the provider and holds its key | Nothing: the app calls Reallm; App Attest proves it's the genuine app |

Some things **stay where they are**, because Reallm doesn't do them or can't from the device. Say so plainly rather than bend them to fit:

- **Image generation, speech, transcription, embeddings, realtime voice.** Reallm is chat only.
- **AI your server runs on its own:** scheduled jobs, push notification text, batch work, webhooks. Reallm's chat is called by the app on a device (App Attest), not by servers.
- **The server's data:** retrieval over the developer's database, writes after a reply. These become `@Tool` functions in the app that call the developer's own API, or the step stays on the server.
- **Android and web clients.** Reallm's SDK is for Apple platforms.
- **Older app versions already installed** keep calling the old backend until people update.

## 3. Show the plan and ask (one message)

Put the inventory in front of the developer as a table (feature, what it becomes, what stays) and ask only the decisions that are theirs, each with your recommendation, so they can answer "yes to all". Read [references/interview.md](references/interview.md) for the questions and how to word them. Typically:

1. **Which features move now.** Recommend all chat features at once when they're few and similar, otherwise one first as a pilot.
2. **The provider.** Recommend the one they use today, so model behaviour doesn't change.
3. **System prompts as Prompts.** Recommend it for anything they'd want to tweak without a release.
4. **Limits and credits**, if the server enforces any: how they map to allowances.
5. **The old backend**: keep its AI routes running for app versions already installed; recommend a date to turn them off.

Don't start changing code until they've answered. Do start the parts that don't depend on the answers: setting up the Reallm project (step 4) and reading the code you'll change.

## 4. Set up Reallm

Follow the reallm-setup skill's steps 1 to 5 (connect, project, provider, app, app key), with the provider they chose. The provider key and signing in are the developer's steps: hand them over as [references/developer-handoffs.md](references/developer-handoffs.md) says, at the moment you need them, and keep working meanwhile.

Then add the Swift package and `Reallm.configure` once (setup steps 7 and 8), before the first feature.

## 5. Move one feature at a time

For each feature, in the order agreed:

1. **The model.** Keep its current model, under the project's provider id (`search_models`; if it isn't listed, `try_alias` with it before concluding it's gone, and ask before switching to another). Make an alias per kind of job (`alias-chat`, `alias-summary`) when the developer agreed to aliases, so the model can change later without a release (reallm-choose-models).
2. **The Prompt**, if the system prompt moves: `save_prompt` with the same text, its inputs as `{{name}}`, running on that alias or model. Test it with `try_prompt` on a few realistic inputs and compare with what the app does today (reallm-write-prompts). `publish_prompt` once it matches.
3. **Limits**, if the server counted anything: allowances and `Reallm.userID` / `Reallm.plan` (reallm-limit-usage).
4. **The code.** Replace the call with the Reallm SDK, matching the app's own style ([references/replace-provider-calls.md](references/replace-provider-calls.md), and the reallm-swift-sdk skill for the API). Keep the feature's behaviour the same: same streaming, same tools, same error states, now with `ReallmError`'s cases.
5. **Prove it.** Build, run in the Simulator with a developer token, use the feature once, and check `list_requests` shows the request `ok` on the model you expected. If it failed, use reallm-debug-requests.

Tell the developer in one line when each feature is moved and checked, then go on to the next. Don't wait for applause between features unless they asked to review each one.

## 6. Clean up

- **Keys:** remove every provider key and the provider SDK packages nothing uses any more. Search again (find-ai-code.md) to prove none is left. A key that ever shipped in a build is exposed: suggest revoking it once this release is out.
- **Code:** delete the old networking, retry and parsing code the SDK replaced.
- **The backend:** write the developer a short list of what the old backend still has to do and until when. [references/backend-after.md](references/backend-after.md) has the checklist. Don't change or shut down server code without their go-ahead.
- **Before TestFlight:** the reallm-release-check skill.

## 7. Report

Short, in this order: what moved (feature, model or alias, Prompt), what stays and why, what you removed (keys, packages), what's left for the developer (with dates for the backend), and how you checked each feature.
