# Reallm for coding agents

Set up [Reallm](https://reallm.dev) in an iOS or macOS app from your coding agent, and keep building with it.

[Plugin docs](https://docs.reallm.dev/agents/plugin/) · [Docs](https://docs.reallm.dev) · [Swift SDK](https://github.com/Reallm-dev/reallm-swift) · [Console](https://console.reallm.dev)

One plugin for Claude Code, Codex, Cursor, VS Code, Gemini CLI and OpenCode, and the skills alone for any other agent.

It adds two things:

- **Reallm's MCP server** (`https://api.reallm.dev/v1/mcp`), so the agent can do what you'd do in the console: projects and their settings, apps, app keys, developer tokens, providers, models, aliases, Prompts, snippets, safeguards, allowances, usage and request logs. You sign in once in your browser.
- **Eight skills**, which the agent uses when the work calls for them:

| Skill | What it does |
| --- | --- |
| `reallm-setup` | Sets Reallm up in the app end to end: project, provider, app, app key, Swift package, `Reallm.configure`, a first `Chat`, and a check that the request arrived. |
| `reallm-migrate-ai-features` | Moves an app's existing AI features over, from OpenAI, Anthropic or Gemini calls, Swift SDKs, Firebase AI or the app's own backend: it finds them all, agrees a plan with you, moves them one at a time and takes the keys out. |
| `reallm-write-prompts` | Writes server-side Prompts, tests them on a small set of real cases, publishes and rolls back. |
| `reallm-choose-models` | Compares models on your feature's real input, sets up aliases with fallbacks, and Intelligent Routing. |
| `reallm-limit-usage` | Free tiers and daily limits with allowances, tied to your sign-in and StoreKit plans, with a "3 left today" counter in SwiftUI. |
| `reallm-swift-sdk` | Writes code with the Swift SDK: streaming, conversations, tools, typed replies, Prompts, Apple's models, errors. |
| `reallm-debug-requests` | Finds out why a request failed, from the error and the request logs. |
| `reallm-release-check` | Gets the app ready for TestFlight: App Attest's production environment, and a reply from a real iPhone. |

## Add it to your agent

[The plugin's page in the docs](https://docs.reallm.dev/agents/plugin/) has the steps for Claude Code, Codex, Cursor, VS Code, Gemini CLI, OpenCode and any other agent that takes skills and a remote MCP server.

## Signing in

The first time the agent connects, it asks you to sign in. Your browser opens the Reallm console and asks you to approve the agent. That's it: no key to copy. You can see and disconnect connected agents under Account > Agents in the console.

For CI or a machine without a browser, make an **agent token** on the same page instead. It works only on the MCP server and lasts 90 days, and the Agents page shows the exact setup for each agent with it filled in.

What the agent can't do from here: change your plan or billing, make agent tokens or approve agents, or read a provider key back. Those stay in the console. It deletes or revokes only after you say yes, and it never asks you for a provider key in the chat: it sends you to the console's Providers page to paste it.

## Use it

In your app's folder, ask your agent:

- "Set up Reallm in this app."
- "Move this app's AI features to Reallm."
- "Write a Reallm Prompt for the daily reading, and test it."
- "Give free users 3 messages a day and Pro users unlimited."
- "Add a streaming chat screen with Reallm."
- "Why did my last Reallm request fail?"
- "Get this app ready for TestFlight."

## What it sends and what it changes

- **The plugin is text only.** It runs no program of its own, and its steps are all in its skills. Reallm's MCP server gives the agent values, such as your app key and model names.
- **It talks to one server, `api.reallm.dev`, signed in as you.** The agent sends what it sets up there: your app's name, bundle id and team id, the Prompts, aliases and limits you ask for, and the messages it tests them with. Tests run on your own model providers and cost what a request costs there.
- **It never takes a provider key.** You paste that in the console. If one ends up in the chat, the agent doesn't use it.
- **In your Xcode project**, after you say yes, it adds Reallm's open source Swift package (`Reallm-dev/reallm-swift`), your app key and the Reallm calls, and a developer token in your own Xcode scheme for the Simulator. Moving existing AI features over also replaces those calls and removes the old provider keys, by the plan you agreed to. It changes nothing outside the project.

[Privacy policy](https://reallm.dev/privacy)

## Docs

- [docs.reallm.dev](https://docs.reallm.dev)
- [The plugin's page](https://docs.reallm.dev/agents/plugin/)

## Support

Found a bug, or a skill that gets something wrong? Open an issue in [Reallm-dev/reallm-plugin](https://github.com/Reallm-dev/reallm-plugin/issues). For anything about your account, write to [contact@reallm.dev](mailto:contact@reallm.dev).
