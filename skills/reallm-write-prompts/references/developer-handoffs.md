<!-- Copied from agent-plugin/shared/developer-handoffs.md by agent-plugin/scripts/sync.mjs. Edit that file, not this one. -->

# Steps only the developer can do

Reallm's MCP tools do almost everything in the console. A few steps stay with the developer: they involve a secret, money, a sign-in, or their Apple account. This page says when each one comes up, the words to use, what they'll see, and how you check it's done.

## How to hand a step over

- **Ask at the moment it's needed, not up front.** Nobody wants a list of chores before anything has happened. Hand over the one step that blocks you now.
- **Keep working while they do it.** Say what you'll do meanwhile, and do it: read the code, plan the migration, write the Swift.
- **One place per message.** Put the step first, with the path and the exact button labels, then in one sentence why it's theirs. Steps they'll do in the same place at the same sitting (add the package, set the token, run the app, all in Xcode) go in one numbered message; steps in different places wait for their turn.
- **Give the link.** Console pages take `?create` to open their "add" dialog straight away (Providers, Apps, an app's App keys, Account › Agents). Build links from `console_url` (from `whoami` or `get_setup_status`), never from memory.
- **Say what "done" looks like**, so they know when to come back, and what to type: "say continue". Then check it yourself with a tool; don't take "done" on faith.
- **Never ask for a secret in the chat.** Provider keys, agent tokens and developer tokens are pasted into the console or a local file the developer controls. If one lands in the chat anyway, use it as the step below says and tell them once that it's now in this conversation's history.
- **Bundle questions, not chores.** Decisions you need from them (which provider, which model, keep the backend?) go in one message with your recommendation for each, so they can answer "yes" to all of it.

## Connect Reallm to this agent

**When:** `whoami` doesn't exist or says to sign in. Before anything that needs the tools; do the code reading meanwhile.

**Say** (when the plugin is installed; for Gemini CLI or skills alone, use the setup skill's connect reference instead):

> Reallm isn't connected to me yet. Run `/mcp` (or your agent's equivalent), pick **reallm**, and sign in. Your browser opens Reallm's console: sign in, then press **Allow access**. Say continue when it shows connected. Meanwhile I'll look through the app.

**They'll see:** "Allow <agent> to use your Reallm account?" with "Signed in as <their email>", what the agent can change, and **Allow access** / **Deny**. An agent that named itself shows a warning, "Only allow this if you just connected an agent yourself."; that's expected when they just started it.

**No account yet:** the sign-in page has **Create an account** (email and password, or **Continue with Google**). After that: one field, "Your name", then **Choose a plan**. Tell them: "Free is selected; press **Start on Free**. Nothing to pay, and you can move up later."

**Check:** `whoami` answers with their name.

## Paste a provider key

**When:** `get_setup_status` says there's no provider, or a migration needs a second provider. Never before you know which provider they want.

**Say:**

> Your provider key goes straight into Reallm, not into this chat. Open <console_url>/projects/<project id>/providers?create, pick **<provider>**, paste the key in **Provider key**, and press **Add provider**. You'll see it listed as "Key …" with its last four characters. Say continue when it's there.

If they don't have a key, the dialog has a **Get a key** link to the provider's own page.

**If the app already ships a key:** say once that it's been in every copy of the app, and suggest a fresh key for Reallm, revoking the old one after this release. Don't paste the old key into Reallm for them.

**If they paste a key into the chat anyway:** call `save_provider` with it rather than make them do it twice. Don't repeat it, write it to a file or put it in a command. Say once that it's now in the conversation's history.

**Check:** `list_providers` shows it, and `models.count` fills in within a few seconds.

## Replace a provider key

**When:** `get_setup_status`'s `attention`, or a request log, shows the provider refusing its key (401, 403, or out of credit).

**Say:**

> <Provider> is refusing its key. On <console_url>/projects/<project id>/providers, open the **…** menu on <provider>, choose **Replace provider key**, paste the new one, and press **Replace key**. Chat uses it from the next request.

**Check:** send one message again, and `list_requests` shows it `ok`.

## The team id

**When:** `DEVELOPMENT_TEAM` isn't set in the Xcode project or its `.xcconfig` files, and `xcodebuild -showBuildSettings` can't resolve it.

**Say:**

> I need your Apple team id to register the app (10 characters). It's on developer.apple.com under **Account › Membership details**, or in Xcode under the target's **Signing & Capabilities › Team**.

**Check:** it's 10 uppercase letters and digits. Never guess it: a wrong one refuses every device.

## The Simulator's developer token, when you can't write it yourself

**When:** the app's only scheme is shared (`xcshareddata/xcschemes/`, committed), or there's no scheme file you can reach (none in the repository and none under `xcuserdata/`, or you're not on the developer's Mac). Don't write a token into a committed file, and don't put one in the chat.

**Say:**

> To chat from the Simulator, the app needs a developer token, and your scheme is shared, so it shouldn't go in there. Open <console_url>/projects/<project id>/apps, open **<bundle id>**, go to **Developer tokens**, press **Create developer token**, and copy it (it's shown once). Then in Xcode: **Product › Scheme › Manage Schemes**, duplicate the scheme, untick **Shared**, and in **Edit Scheme › Run › Arguments › Environment Variables** add the variable the console's dialog names, with the token as its value. Say continue when it's in.

When there's an unshared scheme under `xcuserdata/` on the machine you're on, do it yourself with `create_developer_token`.

**Check:** `list_apps` shows a new developer token, and once they run the app its `last_used_at` fills in and `list_requests` shows a `developer_token` row. A token whose `last_used_at` stays empty after a failed run isn't the one in their scheme: a partial copy, quotes around it, or a token from another app.

## Turn developer tokens back on

**When:** the Simulator gets `unattested_not_allowed`. The app's switch is off, and agents can't change it.

**Say:**

> The Simulator's requests are being refused because this app doesn't accept developer tokens. On <console_url>/projects/<project id>/apps, open **<bundle id>**, go to **Developer tokens**, and turn on **Accept developer tokens (testing in the Simulator)**.

## The month's requests ran out, or a bigger plan

**When:** `monthly_requests_used_up` in a log or an error, `whoami`'s `this_month` near its limit, or `too_many_simultaneous_requests` that isn't a burst the app can spread out. Plans and payment are theirs; no tool changes them.

**Say** (with the numbers from `whoami`):

> Your account has used <used> of its <limit> requests this month, and on <plan> chat pauses at the limit until <date>. To keep going, open <plan_page from whoami> and press **Switch to <plan>**; payment goes through Stripe. A bigger plan applies at once.

Don't recommend a plan bigger than the numbers call for. Pro and Scale keep going past their number ($1 per 5,000 extra requests); Free and Indie pause.

## A TestFlight build on a real iPhone

**When:** the release check, after the app is switched to `production`.

**Say:**

> Upload the build, install it from TestFlight on your iPhone (delete the Xcode build first), open <screen>, and send one message. Say continue when you've sent it.

**Check:** `list_requests` with the app's `app_id`, `source: "device"`, `outcome: "ok"`, newer than the switch.

## Anything that deletes

**When:** before every `delete_item`. It can't be undone, and apps using what you delete stop at once.

**Say** what goes and what breaks, in one line, and ask:

> Delete the alias **smart**? Apps calling `alias-smart` get an error until they change model. Yes or no?

Call `delete_item` with `confirm: true` only after a yes to that exact thing. A project also needs its name, exactly.

## Pages in the console

For a link to the page where the developer will see or do something, with `<p>` for `<console_url>/projects/<project id>`:

| Page | Path |
| --- | --- |
| Overview | `<p>` |
| Prompts, one Prompt (Try it, Compare, versions) | `<p>/prompts`, `<p>/prompts/<prompt id>` |
| Snippets | `<p>/prompts/snippets` |
| Models: allowed models, aliases, one alias (Try it) | `<p>/models`, `<p>/models/aliases`, `<p>/models/aliases/<alias id>` |
| Safeguards, Allowances | `<p>/safeguards`, `<p>/allowances` |
| Apps; one app's App keys, Developer tokens, Settings | `<p>/apps`, `<p>/apps/<app id>/keys`, `.../tokens`, `.../settings` |
| Providers | `<p>/providers` |
| Usage, Logs | `<p>/usage`, `<p>/logs` |
| Project settings | `<p>/settings` |
| Plan, Agents | `<console_url>/account/plan`, `<console_url>/account/agents` |

## What no tool does

If the developer asks for one of these, say where it is in one line:

- **Change or pay for a plan, update a card:** Account › Plan.
- **Agent tokens and connected agents:** Account › Agents (also to disconnect this agent).
- **The Prompt Lab** (the console's Generate and Optimize for Prompts): Prompts › the Prompt › Prompt Lab. You can do the same work yourself with `save_prompt` and `try_prompt`.
- **Accept developer tokens:** the app's Developer tokens tab.
