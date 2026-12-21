<!-- Copied from docs-site/src/content/docs/console/safeguards.md by agent-plugin/scripts/sync.mjs. Edit that page, not this file. -->

# Safeguards

Checks on every chat request or on chosen Prompts. Limits, blocked phrases and prompt leaks, enforced or on Log only. (https://docs.reallm.dev/console/safeguards/)

A safeguard is a check a project makes in the Safeguards tab. Attach it to particular Prompts, or apply it to every request. None of them calls a model, so they add no cost.

## Kinds

| Kind | Checks |
| --- | --- |
| **Limits** | How long the newest messages can be, how long each Prompt input can be and how many lines it may have, how many messages a conversation can have, and how long the reply can run. A reply cap sets `max_tokens` when the app sent none |
| **Blocked phrases** | Whole words or phrases, any case, punctuation ignored. In what people send and a Prompt's input, in replies, or both |
| **Prompt leak** | A reply, and the model's reasoning unless you turn that off, repeating a run of words from the Prompt's own text. Repeating the person's own input never trips it. Only in Prompt conversations |

Every new project starts with three, attached to nothing: **No prompt leaks**, **Fair use** and **Injection phrases** (on Log only).

## Enforce or Log only

- **Enforce** stops the request, or cuts the reply.
- **Log only** lets everything through and records in Logs what it would have caught. Use it to see what a safeguard catches before you enforce it.

A change applies from the next request, conversations under way included.

## What the app sees

The app is never told which safeguard tripped, or what it found. Logs and the console have that.

| When | The app gets |
| --- | --- |
| Before any provider runs | `400 {"error": "safeguard_blocked"}`. Nothing was sent to a model |
| A message or input over a character limit | `400 {"error": "too_long", "max_chars": N}`, with `input` naming the Prompt input. The one case where the app learns the limit, so it can say what fits |
| A finished reply that trips | `422 {"error": "safeguard_blocked"}`. The provider ran, so the attempt is logged with its cost |
| A stream | Checked as it's relayed. Enough words are held back that a caught run never reaches the app, then the stream ends with a `safeguard_blocked` error event, never `[DONE]` |

The Swift SDK throws `ReallmError.blocked` or `ReallmError.tooLong`. A provider's own content filter looks the same to the app as a safeguard.

## Tampered conversations

In a Prompt conversation every reply is signed, and the signature travels with the message. An assistant message the app changed is refused, so an app can't put words in the model's mouth.

## In Logs

Each catch is recorded on the request's log with the safeguard, the rule and what happened, never with the text that tripped it. The Caught filter in Logs lists every request a safeguard caught, and each safeguard shows how many it caught this week.
