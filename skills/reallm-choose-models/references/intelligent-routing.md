# Intelligent Routing

An alias that picks its model by what's being asked. Cases in your own words, a decision model that reads each request, and the alias's own models when no case fits. (https://docs.reallm.dev/console/intelligent-routing/)

With Intelligent Routing, an alias picks its model by what's being asked. You describe a few kinds of request in your own words, such as "a hard math or coding question" or "anything about health", and give each its own models. A decision model reads each request and picks the case it falls under. When no case fits, the alias answers with its own models, as it always did.

The app doesn't change. It still calls the alias by name:

```swift
Chat(messages: messages, model: "alias-smart")
```

## Set it up

1. **Add a decision provider** under **Providers**. A decision provider is one whose key can run decision models: OpenRouter, OpenAI or TypeSafe. An OpenRouter or OpenAI provider you already chat through works. A TypeSafe key answers decisions only, never chat, so it's listed apart under Decision providers and has no place in the provider order.
2. **Open the alias** under **Models › Aliases** and press **+ Routing** on the wire between the app and the model.
3. **Pick the decision model** under **Decided by**, from that provider's decision models.
4. **Add cases**, up to 12. Each has a name, **When** (what the request is about, written as you'd explain it to a person), and its own models: **Answer with**, its thinking level, and **If it fails, try** for its backups.
5. **Set the sureness line**, from 50% to 95%. 70% to start.
6. **Save alias.** The next request routes.

**Turn off routing** keeps the cases, so you can turn it back on later.

## How a request is routed

1. Reallm asks the decision model which case the newest request falls under. It answers with a pick and how sure it is of it.
2. If the pick is a case and the decision model is at least as sure as your sureness line, that case's models answer, with their own backups and thinking.
3. Otherwise the alias's own models answer. In the editor that's the **Everything else** row.

**Everything else** also runs when:

- The decision takes longer than 2 seconds.
- The decision provider fails or refuses your key.
- The picked case has nothing that can run right now: its providers were removed or switched off, the request pins another provider kind, or the request has tools and none of its models can call them.

Routing never fails a chat. The most it adds is those 2 seconds.

## What the decision model reads

- The user's and the assistant's text: the newest 12 turns, cut from the oldest end to 16,000 characters.
- A Prompt's input values, when the conversation starts from a [Prompt](https://docs.reallm.dev/console/prompts/).
- Your cases' slugs, made from their names, and their **When** text.

Never a Prompt's own text, system messages, tool calls, tool results or images. The decision goes to your decision provider on your key, so its privacy terms apply. An OpenRouter decision provider set to zero data retention or to deny data collection can't decide yet, and the editor won't save one: Reallm hasn't confirmed that OpenRouter's decisions follow those settings.

## Tool loops

A tool round stays on the case its turn started with. Reallm doesn't ask again until the person sends their next message, unless that case has since been removed.

That works through the reply itself. Every reply from an alias that routes carries the case it ran in its `reallm` object, `{"route": {"case": "math"}}`, with `null` for Everything else. The Swift SDK sends it back for you. Over HTTP, send each assistant message back with its `reallm` object unchanged, as for [native content](https://docs.reallm.dev/api/chat/#tools-and-the-models-thinking). Nothing else about the decision reaches the app: not your **When** text, not how sure the pick was.

## What it costs

- **The decision** is paid to your decision provider, at its price, on your key. Logs show what each one cost.
- **On your plan**, a routed request is still one request. The decision doesn't count as another.
- **In time**, the decision runs before the reply starts, and never for more than 2 seconds.

## Try it

**Try it** sits beside the alias's Flow. Send a message and the path it took lights up, with every case's percentage on its row. A decision that failed lights Everything else and says routing couldn't decide. Try it runs the alias as it is on screen, saved or not.

## In Logs

A routed request's side sheet in **Logs** says where it went: the case and how sure the pick was, or Everything else and why (under the sureness line, the decision failed, or a tool round kept its turn's case), with the decision model and what the decision cost. The decision's tokens aren't added to the request's. See [Logs and usage](https://docs.reallm.dev/console/logs-and-usage/).

## What doesn't route

- The Prompt Lab. An alias that routes, chosen as the Lab's writer, runs its own models.
- A model id. Only aliases route.
- An alias with routing on but no case, no decision model, or a decision provider that was removed or switched off. It answers exactly as an alias without routing.
