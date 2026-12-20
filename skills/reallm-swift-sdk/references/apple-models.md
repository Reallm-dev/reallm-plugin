<!-- Copied from docs-site/src/content/docs/sdk/apple-models.md by agent-plugin/scripts/sync.mjs. Edit that page, not this file. -->

# Apple's models

Run Apple's on-device model and Private Cloud Compute through the same Chat, free, with a fallback to your own model. (https://docs.reallm.dev/sdk/apple-models/)

Add the `ReallmApple` library from the same package to run Apple's own models through `Chat`:

- **The on-device model**: iOS, macOS and visionOS 26.4 and later. Free and offline.
- **Private Cloud Compute**: OS 27 and later. Needs Apple's entitlement, and Apple limits daily use per person.

They run on the device. Your Reallm server never sees the request, and they never count against your plan.

```swift
import ReallmApple

let reply = try await Chat(messages: messages, model: Reallm.Apple.onDevice.or("alias-smart")).invoke()
```

`or(_:)` picks Apple's model when it can run right now, and your model otherwise. The model ids are `@apple/on-device` and `@apple/private-cloud`.

## When it can't run

`Reallm.Apple.onDevice.availability` and `Reallm.Apple.privateCloud.availability` ask Apple afresh on every read:

| `availability` | Means | What to do |
| --- | --- | --- |
| `.available` | It can run now | Show the feature |
| `.unavailable(.systemTooOld)` | Below 26.4 (on-device) or 27 (Private Cloud Compute), on tvOS, or the on-device model on watchOS | Hide it, or use a cloud model |
| `.unavailable(.deviceNotEligible)` | This device will never run it | Hide it |
| `.unavailable(.appleIntelligenceOff)` | The person turned Apple Intelligence off (on-device only) | Ask once, or use a cloud model |
| `.unavailable(.notReady)` | Still downloading, or the system isn't ready | Try later |
| `.unavailable(.limitReached(resetsAt:))` | Private Cloud Compute's daily limit is used up | Use a cloud model until it resets |
| `.unavailable(.notEntitled)` | The app isn't signed with Apple's Private Cloud Compute entitlement | Use a cloud model, and request the entitlement from Apple |

Also: `isAvailable`, `contextSize()`, and on `privateCloud`, `quota` (`isLimitReached`, `isApproachingLimit`, `resetsAt`, `canRaiseLimit`).

A request can still fail after that check, for example when the daily limit runs out or the network drops. Catch `ReallmError.appleModelUnavailable`, and `ReallmError.replyFailed` with code `network_failure` or `service_unavailable`, to retry on a cloud model.

## What works, and what doesn't

Tools, `@Structured` replies, streaming and `LiveReply` work as with any model. `temperature` and `maxTokens` carry over, and `effort` sets Private Cloud Compute's reasoning. `provider`, `retries` and `openRouter` are ignored.

These throw `ReallmError.unsupportedByAppleModel`, saying what:

- Prompts (`.prompt(…)`). A Prompt's text stays on the server, so Prompts only run on cloud models.
- A forced `toolChoice` (`.required` or `.tool(_)`).
- A system message after the first user message, or a last message that isn't the user's.
- Images by URL (pass `.data` instead), and any image before OS 27.
- A schema keyword Apple can't follow, such as `minLength` or `oneOf`.

Apple's guardrails and refusals come back as `ReallmError.blocked`, the same as a safeguard.

## Runs in your console

With `Reallm.configure`, each run is reported to your console's Logs and Usage: the model, how it ended, timings and tokens. Never the messages, instructions, tools or images. Runs are free and show as "Apple on-device" or "Apple Private Cloud Compute".

`Reallm.Apple.reportsRuns = false` turns reporting off.
