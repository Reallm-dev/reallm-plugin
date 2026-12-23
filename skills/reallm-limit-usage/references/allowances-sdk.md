# Users and allowances

Tell Reallm who is signed in and which of your plans they're on, show what's left of an allowance in SwiftUI, and handle a used-up one. (https://docs.reallm.dev/sdk/allowances/)

[Allowances](allowances.md) are limits you set in the console on each of your app's users or devices: "each user gets 20 messages a day". Reallm counts; the app says who the person is and reads what's left.

## Who is signed in

With **Firebase Auth**, there's nothing to add. The SDK picks up the signed-in Firebase user by itself, with no Firebase dependency of its own. An anonymous Firebase user counts as signed out.

With any other sign-in, set the user's id when they sign in, and `nil` when they sign out:

```swift
Reallm.userID = account.id
```

Use your sign-in's own stable, opaque id, never an email: Reallm stores it as sent. It's 1 to 128 printable ASCII characters, sent with every request as `Reallm-User-Id`. Once set it wins over Firebase; setting it back to `nil` goes back to Firebase. To never pick up Firebase's user:

```swift
Reallm.configure(appKey: "my-project-Ab12Cd34Ef", automaticUser: false)
```

## Which plan they're on

If an allowance gives your plans their own amounts, say which plan the person is on, after your own StoreKit check:

```swift
Reallm.plan = hasPro ? "pro" : nil
```

The value is the plan's slug from the console's Allowances tab. Reallm never checks purchases. A plan the project doesn't have gets the allowance's own amount. Sent as `Reallm-Plan`.

## Show what's left

On iOS 17 and macOS 14 and later, `Reallm.allowance(_:)` gives an object a SwiftUI view can watch:

```swift
struct MessagesLeft: View {
    let daily = Reallm.allowance("daily-messages")

    var body: some View {
        if let remaining = daily.remaining, let total = daily.total {
            Text("\(remaining) of \(total) left today")
        }
    }
}
```

It reads the numbers when the view first asks, takes new ones from every chat reply, and reads again when `userID` or `plan` changes, when Firebase's user signs in or out, when the app comes back to the foreground, and when a window resets while the app is open. It never counts on its own.

| Property | Means |
| --- | --- |
| `remaining` | What's left in the current window. `nil` until loaded, and for no limit |
| `total` | What the window allows: the person's plan's amount, else the allowance's. `nil` until loaded, and for no limit |
| `used` | What's been used in the current window |
| `unit` | `.messages` or `.tokens`. `nil` until loaded |
| `resetsAt` | When the count starts again. `nil` for an allowance in total, and before the first counted message |
| `isUsedUp` | Nothing left. Chat refuses until `resetsAt` |
| `signInRequired` | The allowance needs a signed-in user and there isn't one |
| `isLoaded` | The numbers have been read for the current person and plan |

The same slug gives the same object every time. An allowance that's off, or doesn't exist, reads as no limit once loaded.

On earlier systems, or outside SwiftUI, read a snapshot. It counts nothing:

```swift
let daily = try await Reallm.allowances()["daily-messages"]
// AllowanceStatus: allowance, unit, used, total, remaining, resetsAt, prompts, signInRequired
```

## When it's used up

The request is refused before it reaches a model, and nothing is counted:

```swift
do {
    let reply = try await chat.invoke()
} catch ReallmError.allowanceUsedUp(let allowance, let resetsAt) {
    // Show when more is available. resetsAt is nil for an allowance in total.
} catch ReallmError.signInRequired(let allowance) {
    // Ask the person to sign in, then set Reallm.userID.
}
```

The SDK's tool rounds aren't refused: a reply that's under way finishes, for up to 20 rounds of tools a message. `Chat`'s own `maxToolRounds`, 10 by default, stops a loop first.

## Over HTTP

Without the SDK, send the same two headers on chat and on `GET /v1/allowances`. See [Chat over HTTP](https://docs.reallm.dev/api/chat/#allowances).
