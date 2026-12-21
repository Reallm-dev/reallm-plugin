# Asking the developer

Ask once, after you've read everything, in one message. They should be able to answer in a few words. Every question carries your recommendation and why, so "yes to all" is a real answer.

## The shape

1. **One line on what you found**: "Maispi Tarot has 3 AI features, all through your backend on OpenAI."
2. **The table**: feature, today, in Reallm, what stays. Short cells.
3. **The decisions**, numbered, each with a recommendation. Only the ones that apply.
4. **What you'll do now**: "Meanwhile I'll set up the Reallm project."

## The decisions, and how to word them

Use the ones that apply. Leave out any you can decide from the code.

- **Scope.** "Move all three now, or the reading first as a pilot? I'd do all three: they're the same kind of call."
- **Provider.** "Keep OpenAI as the provider? Same models, same answers. You'll paste a key into the Reallm console in a minute; I'd make a fresh one rather than reuse the app's."
- **Prompts.** "Move the system prompts to Reallm Prompts? Then you can change them without an App Store release, and the text never ships in the app. I'd do it for the reading and the daily card; the small one in onboarding can stay in code."
- **Model names.** "Call them through aliases (`alias-reading`) instead of model ids? Then switching models is a console change. I'd say yes."
- **Limits.** Say what the server enforces today in the developer's own terms, then the Reallm version: "Your server gives free users 3 readings a day and Pro users unlimited. In Reallm that's an allowance of 3 messages a day per user, with no limit for the plan `pro`, which the app sets after its StoreKit check. OK?"
- **Credits that don't fit** (bought packs that top up): "Reallm's allowances reset by period; they don't top up from a purchase. Keep the credit balance on your server and have the app check it before a reading, or switch to a monthly amount per plan?" No recommendation unless the code makes one obvious: it's a product decision.
- **Installed versions.** "Versions already on people's phones still call your backend. Keep those routes running until most people have updated? I'd check again 60 days after the release."
- **Anything you'd change in behaviour.** A different model, a dropped feature, a new limit: ask, don't decide.

## What not to ask

- Where the code is, what the bundle id or team id is, which model a call uses: read it.
- Permission for each file you change, once the plan is agreed.
- Their provider key or any secret: that's a console step ([developer-handoffs.md](developer-handoffs.md)).

## After they answer

Restate the plan in two or three lines only if they changed something; otherwise just start. If they answer only some questions, go with your recommendation on the rest and say so in one line.
