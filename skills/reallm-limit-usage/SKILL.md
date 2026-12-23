---
name: reallm-limit-usage
description: Limit how much each person can use an app's AI features with Reallm allowances - messages or tokens per user or per device, per hour, day, week, month or in total, more or no limit for paying users through allowance plans set from the app's own StoreKit check (Reallm.plan), the signed-in user from the app's sign-in or Firebase Auth (Reallm.userID), a "3 left today" counter in SwiftUI (Reallm.allowance), the used-up and sign-in-required errors, and looking up or resetting one person. Use it whenever someone wants a free tier, daily limits, credits, a paywall for AI, to stop abuse of an AI feature, or to drop a backend that only existed to count usage, in an app that uses Reallm.
metadata:
  author: Reallm
  homepage: https://docs.reallm.dev
---

# Limiting usage with allowances

An **allowance** is a limit the developer puts on their own app's users: "each user gets 20 messages a day". Reallm counts on its server and refuses a used-up person's request before any provider runs, so it costs the developer nothing. The app says who the person is (`Reallm.userID`) and which of the developer's plans they're on (`Reallm.plan`); Reallm never checks purchases, and only a genuine app (App Attest) can send either.

Not to be confused with the developer's own Reallm plan (Free, Indie, Pro, Scale), which caps the whole account's requests a month: that's `whoami`, and changing it is the developer's step (developer-handoffs.md).

## 1. Find what the app wants

From the code (and the backend, if one counts usage today) and the developer:

- **The rule in their words:** "free users get 3 readings a day, Pro is unlimited".
- **Who is counted:** signed-in users (across their devices), or each device (no sign-in in the app).
- **What counts:** messages (one thing the person sends, with its reply, tool rounds free) or tokens (closer to cost, harder to explain to people).
- **The period:** hour, day, week, month, or in total (a trial that never resets). A window starts with the person's first counted message and lasts 1 hour, 24 hours, 7 days or 30 days: a "day" is 24 hours from their first message, not a calendar day, and there's no time zone to set. Say so when the app's current rule resets at midnight.
- **Which features:** everything, or only some Prompts.
- **Plans:** the app's subscription tiers, by the product or entitlement names its StoreKit code uses.

If the server sells credit packs that top up, say plainly that an allowance resets by period and doesn't top up from a purchase, and ask whether a monthly amount per plan is close enough (reallm-migrate-ai-features' interview reference has the wording).

Confirm the rule back in one line with the Reallm terms, then make it.

## 2. Make it

1. **Plans first**, if any: `save_allowance_plan` per tier with a `slug` the app will send (`pro`, `plus`). Not a Reallm plan: a name for the developer's own tier.
2. **The allowance:** `save_allowance` with `project_id`, `label` (the console shows it), `slug` (the app and errors name it), `who`, `amount`, `unit`, `period`, and:
   - `everywhere: true`, or `false` with `prompts` (Prompt ids) for some features only;
   - `plan_amounts`: `{"<plan id>": 200}` for more, `null` for no limit;
   - `signed_out` (for `who: user`): `device` counts signed-out people by their device; `sign_in` refuses them with `sign_in_required` so the app can ask them to sign in.
3. Several allowances can apply at once (20 a day and 300 a month): each must have room, each counts.

`list_allowances` shows them with how many people used each up; changes apply from the next message.

**Changing one** (`save_allowance` with its `id` and only the fields that change): counts already made are kept. Lowering an amount refuses, from their next message, anyone already past the new amount in their current window, until it ends; `list_allowances`' numbers show how many that is. Say so in one line when you lower one. Tightening a limit is also when people start hitting it: suggest the remaining-count line (step 3) if the app doesn't show one yet.

## 3. Wire the app

**Who the person is.** With Firebase Auth, nothing to do: when the app links FirebaseAuth, the SDK reads `Auth.auth().currentUser`'s uid on every request and follows sign-in and sign-out by itself. An anonymous Firebase user counts as signed out (counted by device, or asked to sign in). `Reallm.configure(appKey:automaticUser: false)` turns that off. Without Firebase, set it from the app's own sign-in, and clear it on sign-out:

```swift
Reallm.userID = account.id      // an opaque id, never an email
Reallm.userID = nil             // on sign-out
```

**Their plan**, from the app's own StoreKit check, whenever entitlements change:

```swift
for await result in Transaction.currentEntitlements {
    if case .verified(let transaction) = result, transaction.productID.hasPrefix("pro.") { Reallm.plan = "pro" }
}
// and Reallm.plan = nil when nothing is active
```

Map the app's real product ids to the plan slugs you made. Reallm doesn't see purchases; the app decides.

**What's left**, for a counter or a paywall (iOS 17+, SwiftUI):

```swift
let daily = Reallm.allowance("daily-readings")
Text("\(daily.remaining ?? 0) of \(daily.total ?? 0) left today")
    .opacity(daily.isLoaded ? 1 : 0)
if daily.isUsedUp { UpgradeButton() }
```

It loads on first read, refreshes when `userID` or `plan` changes, and updates from every chat. `total` is nil for no limit. On iOS 15 and 16: `try await Reallm.allowances()["daily-readings"]`.

**When it's used up**, chat throws before any provider runs:

```swift
catch ReallmError.allowanceUsedUp(let allowance, let resetsAt) {
    // "You've used today's readings. More at 9:41." plus the upgrade offer
} catch ReallmError.signInRequired(let allowance) {
    // show sign-in
}
```

Design the moment with the developer: what the person sees, the reset time in their words, and the upgrade path. Never show the raw error.

## 4. Check it

- In the Simulator (developer token), the token counts as the device. Send enough messages to use a small test allowance up and see the app's used-up state, then `reset_user_allowances` to clear it.
- `look_up_user_allowances` with a user id (or a device's key id) shows what one person has used and when it resets. Use it when the developer says "a user says they're blocked".
- Before release, set the real amounts and remove test ones (`delete_item` with `kind: allowance`, after the developer's yes).

## Abuse, not plans

For "one person shouldn't burn my budget" without tiers, a per-device allowance on tokens per day is the simple guard, and the **Fair use** safeguard limits message and conversation length (reallm-write-prompts, step 6).

[references/allowances.md](references/allowances.md) (the console side) and [references/allowances-sdk.md](references/allowances-sdk.md) (the app side) are copies of the docs pages. If a tool's list of inputs differs from what's written here, use the inputs the tool takes, and keep to the steps here.
