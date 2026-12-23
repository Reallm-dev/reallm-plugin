# Allowances

How much each of your app's users or devices may use, written as a sentence. Messages or tokens, per hour, day, week, month or in total, with your own plans. (https://docs.reallm.dev/console/allowances/)

An allowance is how much each user or device of your app may use. You write it as a sentence in the console's **Allowances** tab:

> Each user gets 20 messages a day for everything.

Reallm counts every chat request against it. Once someone has used it all, their next message is refused before any provider runs, so it costs you nothing, and the app is told when more is available. The app can show what's left in one line of SwiftUI: see [Users and allowances](allowances-sdk.md).

## Make one

**New allowance** opens the sentence with four blanks:

| Blank | Choices |
| --- | --- |
| **Who** | Each user, counted across every device they sign in on, or each device, one copy of your app on one phone, signed in or not |
| **How much** | A number of messages or of tokens |
| **Every** | Hour, day, week, month (30 days), or in total, which never resets |
| **For** | Everything, or one or more of the project's [Prompts](https://docs.reallm.dev/console/prompts/) |

The name is yours. Its slug, under the title ("Your app reads it as `daily-messages`"), is what the app reads it by.

An allowance is on or off; an Off one isn't counted. A change applies from the next request. What people already used stays, measured against the new amount.

## Your plans

If your app has plans of its own, say Pro and Max, add them with **Add plans** (**Edit plans** once there are some). Each plan gets the sentence's amount, an amount of its own, or **No limit**:

> Each user gets 20 messages a day for everything. Pro 500, Max no limit.

Your app says which plan a person is on, after its own purchase check. Reallm doesn't check purchases: only your genuine app can talk to Reallm, so its word is taken. A person with no plan, or a plan the project doesn't have, gets the sentence's amount. A plan with no limit isn't counted at all.

## Users and devices

Reallm knows each device already: App Attest gives every copy of your app on every device its own identity. A user is whoever your app says is signed in. With Firebase Auth the Swift package finds them by itself. Any other sign-in takes one line ([Users and allowances](allowances-sdk.md)).

- **A device counts toward the last user who signed in on it.** Signing out doesn't hand anyone a fresh allowance: requests from a signed-out device still count toward that user.
- **A device nobody has signed in on** is counted on its own. To ask those people to sign in first instead, turn off **Count signed-out people by their device**. They get `403 sign_in_required` until the app says who they are.
- **In the Simulator**, the developer token is the device, so you can try the used-up screen there.

## What counts

**Messages.** A message is one thing a person sends, with its reply, however many tool rounds the reply takes. A tool round that answers the tool calls of a reply already counted, within an hour, is free and isn't refused, so a reply that's under way finishes. One message gets up to 20 free tool rounds; after that, each round of that loop counts as a message.

A message no provider answered is given back. Once any of the reply has reached the app, it counts.

**Tokens.** The input and output tokens your providers reported, tool rounds included. A request goes through while any tokens are left, so the message that crosses the line may go a little over.

**The window** starts with a person's first counted message and lasts the period: "a day" is the 24 hours after it, not until midnight. "In total" never resets.

When several allowances apply to one request, each must have room, and each counts it.

## When it's used up

The request is refused before any provider runs:

```http
HTTP/1.1 429 Too Many Requests
Retry-After: 22140

{"error": "allowance_used_up", "detail": "This user has used the 20 messages Daily messages gives a day", "allowance": "daily-messages", "resets_at": "2026-12-22T09:41:00+00:00"}
```

`resets_at` is null, with no `Retry-After`, for an allowance in total. The Swift SDK throws `ReallmError.allowanceUsedUp(allowance:resetsAt:)`, and `ReallmError.signInRequired(allowance:)` for a person who has to sign in first.

A refused request costs nothing at your provider and isn't a request on your [plan](https://docs.reallm.dev/console/plans/). It's in Logs as "Allowance used up" or "Sign-in required".

## In the console

Each allowance is a row with its sentence, its plans, and how its people stand in their current windows: how many used it all, how many are past half, and how many it counted.

**Look someone up** takes a user id, or a device's key id, and shows every allowance for them: how much they've used of how much, and when it resets. **Reset** on an allowance's row starts their count for it again. **Their requests in Logs** opens Logs filtered to that user.

## What never counts

- The console's Try it, Compare and the Prompt Lab.
- Apple's models, which run on the device.
- Requests refused before an allowance is checked, such as one a safeguard stopped.

## What Reallm keeps

The user id is stored as your app sent it, whenever it sends one, with or without an allowance. Send an opaque id, such as Firebase's uid, never an email. It's kept in three places, each deleted on its own clock:

- **Request logs**, for as long as your plan keeps logs.
- **The count**, until two periods after its window started. An allowance in total keeps it.
- **The link from a device to its last user**, until 400 days after it was last seen.

Reallm doesn't check that a user id is real. It's your app's word, and only your genuine app can send it.
