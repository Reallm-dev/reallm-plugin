<h1 align="center">Reallm for coding agents</h1>

<p align="center">
  Set up <a href="https://reallm.dev">Reallm</a> in an iOS or macOS app from your coding agent, and keep building with it.
</p>

<p align="center">
  <a href="https://docs.reallm.dev/agents/plugin/">Plugin docs</a> ·
  <a href="https://docs.reallm.dev">Docs</a> ·
  <a href="https://github.com/Reallm-dev/reallm-swift">Swift SDK</a> ·
  <a href="https://console.reallm.dev">Console</a>
</p>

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

## Install

Add the plugin with your agent's own plugin manager, from the repository `Reallm-dev/reallm-plugin`. Each agent's docs show the steps:

| Agent | How | Its docs |
| --- | --- | --- |
| Claude Code | In Claude Code, run `/plugin install reallm --marketplace Reallm-dev/reallm-plugin`. | [Install plugins](https://code.claude.com/docs/en/plugins/install) |
| Codex | Add `Reallm-dev/reallm-plugin` as a marketplace, then add `reallm` from it, in the CLI or under Plugins in the app. | [Plugins](https://learn.chatgpt.com/docs/plugins) |
| Cursor | Install the plugin from this repository as a local plugin. | [Plugins](https://cursor.com/docs/plugins) |
| VS Code (GitHub Copilot) | Install a plugin from source, with this repository's URL. | [Agent plugins](https://code.visualstudio.com/docs/agent-customization/agent-plugins) |
| Gemini CLI | Install an extension from this repository's URL, then add the MCP server below as a remote server. | [Extensions](https://geminicli.com/docs/extensions/), [MCP servers](https://geminicli.com/docs/tools/mcp-server/) |
| OpenCode | Copy the folders in `skills/` to OpenCode's skills folder, then add the MCP server below as a remote server. | [Skills](https://opencode.ai/docs/skills/), [MCP servers](https://opencode.ai/docs/mcp-servers/) |

Any other agent: copy the folders in `skills/` to where it keeps skills (most read `~/.agents/skills`), then add an HTTP (Streamable HTTP) MCP server named `reallm` at `https://api.reallm.dev/v1/mcp`, with no headers. Windsurf, Zed, Kiro, Amp, Cline and the others all take it.

## Signing in

The first time the agent connects, it asks you to sign in (in Claude Code, run `/mcp` and pick **reallm**). Your browser opens the Reallm console and asks you to approve the agent. That's it: no key to copy. You can see and disconnect connected agents under Account > Agents in the console.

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

The setup prompts on [reallm.dev](https://reallm.dev) and in the [console](https://console.reallm.dev) work too: paste one, and the agent picks up `reallm-setup`.

## Docs

- [docs.reallm.dev](https://docs.reallm.dev), and every page as Markdown from [llms.txt](https://docs.reallm.dev/llms.txt)
- [The plugin's page](https://docs.reallm.dev/agents/plugin/)

## Support

Found a bug, or a skill that gets something wrong? Open an issue in this repository. For anything about your account, write to [contact@reallm.dev](mailto:contact@reallm.dev).
