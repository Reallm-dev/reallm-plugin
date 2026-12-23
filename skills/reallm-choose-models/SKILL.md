---
name: reallm-choose-models
description: Choose and manage the models an app's Reallm features run on - comparing models by quality, speed and price with search_models and try_alias, aliases (alias-<slug>) with fallback across providers so models change without an App Store release, reasoning effort, the project's provider order and allowed-models setting, Intelligent Routing (a decision model picks which models answer each request), and Apple's free on-device model first with a cloud fallback. Use it whenever someone asks which model to use, wants a cheaper or faster model, a fallback when a provider is down, to switch models without a release, or to route easy and hard requests to different models in an app that uses Reallm.
metadata:
  author: Reallm
  homepage: https://docs.reallm.dev
---

# Choosing models in Reallm

The app names a model id or an **alias**. An alias (`alias-<slug>`) is a name whose models, order, effort and fallbacks live in the console, so the developer can change them later without a release. For anything that ships, prefer an alias.

## 1. Start from the job

For each AI feature, from the code and the developer:

- **What it does:** short answers, long writing, reasoning, tool use, reading images, a typed reply.
- **How fast it must feel:** a chat bubble streaming in, a background summary, an answer the person waits on.
- **How often it runs**, per person per day. Price matters most on what runs most.

## 2. Find candidates

`search_models` with part of a name (`claude`, `gpt-5`, `gemini`, `llama`), or empty for everything the project's providers serve. Each result lists, per provider: the provider's own model id, context size, price in and out (per million tokens), whether it takes tools, and its effort levels.

- **Ids are the provider's own:** `openai/gpt-5-mini` on OpenRouter, `gpt-5-mini` on OpenAI.
- **Tools:** a feature with `@Tool` needs a model whose `tools` isn't false.
- **Images in:** check the model takes images before suggesting it for a photo feature.

Pick two or three: a cheap fast one, a strong one, and one in between.

## 3. Compare on the feature's real input

Make the alias as a draft and run it without saving: `try_alias` with `targets` (each `{provider, model_id}`) and a realistic `messages` conversation. Or run a Prompt's test set with `try_prompt`'s `model` override (reallm-write-prompts). Each try returns the reply, the model that answered, tokens, `cost` and `ms`, and costs what one request costs on the developer's provider.

Show the developer two or three replies side by side with cost and time, and recommend one in one line ("gpt-5-mini: as good on these 6 cases at a fifth of the price").

## 4. Make the alias

`save_alias` with `project_id`, `slug` (what the app calls: `chat`, `summary`, `reading`), and `targets` in order:

- **First target:** the model you picked.
- **A fallback** on another provider, when the project has two: when the first fails before any output, the next one answers. Same or similar model, so replies don't change character.
- **`effort`** per target where the model reasons: lower is faster and cheaper; raise it only for the feature that needs it.
- **`retries`** and **`prompt_caching`** only when this alias should differ from the project.

The app then calls `model: "alias-<slug>"`. Changing the alias later (`save_alias` with its `id` and new `targets`) takes effect from the next request.

One alias per kind of job, not one per screen: two screens that both write short replies share `alias-chat`.

## 5. The project's settings

`list_projects` shows them; `save_project` changes them:

- **`model_access`**: `any` lets apps call any model the providers serve. `allowed_only` lets them call only models allowed with `allow_models`; aliases skip the list (making one is the allowance), but a Prompt that runs on a plain model id needs that model allowed. Suggest `allowed_only` before release, so a changed or tampered build can't run an expensive model on the developer's key.
- **`retries`**, **`attempt_silence_seconds`**, **`request_deadline_seconds`**: how hard chat tries one provider before the next.
- **Provider order** (`reorder_providers`): which provider a plain model id tries first. Aliases keep their own order.

## 6. Intelligent Routing

An alias can route: a decision model reads each request and picks one of the alias's **cases** ("Questions about code", "Small talk"), and that case's targets answer; anything else, or a decision that isn't sure enough, runs the alias's own targets. Use it when one feature gets both easy and hard requests and the developer wants the cheap model on the easy ones.

- It needs a **decision provider**: an OpenRouter, OpenAI or TypeSafe provider in the project. TypeSafe answers decisions only, never chat.
- `save_alias` with `cases` (each `label`, `criteria` in plain words, `targets`) and `routing` (`enabled`, `provider`, `model`, `threshold` from 0.5 to 0.95).
- A decision gets 2 seconds; any failure runs the alias's own targets. Routing never fails a chat.
- `try_alias` shows which case answered. Run cases from each side of every criterion before turning it on.
- An OpenRouter decision provider with a privacy floor (zero data retention, no data collection) isn't asked; pick another.
- Tell the developer what the decision provider reads: the newest 12 turns of the conversation and a Prompt's input values, on their key and under that provider's privacy terms. If it isn't the provider that answers, that is one more company seeing their users' text.

[references/intelligent-routing.md](references/intelligent-routing.md) is a copy of the docs page, with every rule a decision follows.

## 7. Apple's models, free

With the `ReallmApple` product, `model: Reallm.Apple.onDevice.or("alias-chat")` runs Apple's on-device model when it can, and the alias otherwise. It costs nothing, doesn't count against the developer's plan, and works offline, but it's small: good for short rewriting, classification and summaries, not for long reasoning. See the reallm-swift-sdk skill's apple-models reference.

## Afterwards

`get_usage` over 7 or 30 days shows requests, errors, tokens and cost per model: check it a week after a change. If a model's errors climb, `list_requests` with `outcome: "error"` and the reallm-debug-requests skill say why.
