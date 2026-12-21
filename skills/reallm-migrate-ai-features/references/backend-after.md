# The old backend, after the move

Write this for the developer as a short list with dates, not as changes you make. Touch server code only when they ask.

## Still needed until people update

- **The AI routes the released app versions call.** They keep working until the developer turns them off. Suggest a date (60 to 90 days after the Reallm release is usual) and check the route's traffic before then.
- **Minimum version.** If the app has a forced-update or "please update" mechanism, the developer can raise the minimum once the Reallm version is out. Then the old routes can go sooner.

## Still needed after that, if the server does any of these

- Server-side AI (scheduled jobs, push text, batch work, webhooks).
- Image generation, speech, transcription, embeddings.
- Android or web clients.
- Data the app reads through a tool (the developer's API stays).
- A credit balance that doesn't fit an allowance.
- App Store server notifications, receipts or subscriptions the server handles for other reasons.

## Can go

- The provider key on the server, once no route uses it. Revoke it at the provider afterwards.
- Usage counting and per-user limits that allowances now do.
- The proxy routes themselves, after the date above.
- The provider SDK dependency, once nothing imports it.

If nothing is left in "still needed after that", the backend can be shut down after the date. Say so, plainly, and leave that call to the developer.
