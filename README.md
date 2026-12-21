<p align="center">
  <img src="assets/banner.png" alt="Reallm. Ship the AI, not the key." width="100%">
</p>

<h1 align="center">Reallm for coding agents</h1>

<p align="center">
  Set up <a href="https://reallm.dev">Reallm</a> in an iOS or macOS app from your coding agent, and keep building with it.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Claude_Code-plugin-5b55dc?labelColor=16161c" alt="Claude Code plugin">
  <img src="https://img.shields.io/badge/Codex-plugin-5b55dc?labelColor=16161c" alt="Codex plugin">
  <img src="https://img.shields.io/badge/Cursor-plugin-5b55dc?labelColor=16161c" alt="Cursor plugin">
  <img src="https://img.shields.io/badge/Gemini_CLI-extension-5b55dc?labelColor=16161c" alt="Gemini CLI extension">
  <img src="https://img.shields.io/badge/MCP-Streamable_HTTP-5b55dc?labelColor=16161c" alt="MCP over Streamable HTTP">
</p>

<p align="center">
  <a href="https://docs.reallm.dev/agents/plugin/">Plugin docs</a> ·
  <a href="https://docs.reallm.dev">Docs</a> ·
  <a href="https://github.com/Reallm-dev/reallm-swift">Swift SDK</a> ·
  <a href="https://console.reallm.dev">Console</a>
</p>

One plugin for Claude Code, Codex, Cursor, VS Code, Gemini CLI and OpenCode, and the skills alone for any other agent.

It adds two things:

- **Reallm's MCP server** (`https://api.reallm.dev/v1/mcp`), so the agent can read and set up your Reallm account: projects, providers, apps, app keys, developer tokens, aliases and request logs. You sign in once in your browser.
- **Four skills**, which the agent uses when the work calls for them:

| Skill | What it does |
| --- | --- |
| `reallm-setup` | Sets Reallm up in the app end to end: project, provider, app, app key, Swift package, `Reallm.configure`, a first `Chat`, and a check that the request arrived. Also moves existing OpenAI or Anthropic calls, and their keys, out of the app. |
| `reallm-swift-sdk` | Writes code with the Swift SDK: streaming, conversations, tools, typed replies, Prompts, Apple's models, errors. |
| `reallm-debug-requests` | Finds out why a request failed, from the error and the request logs. |
| `reallm-release-check` | Gets the app ready for TestFlight: App Attest's production environment, and a reply from a real iPhone. |

## Install

### Claude Code

```bash
claude plugin install reallm --marketplace Reallm-dev/reallm-plugin
```

Then, in Claude Code, run `/mcp`, pick **reallm** and sign in.

### Codex

```bash
codex plugin marketplace add Reallm-dev/reallm-plugin
codex plugin add reallm@reallm
```

Then `codex mcp login reallm` and sign in. In the Codex app, the plugin also appears under Plugins once the marketplace is added.

### Cursor

```bash
git clone https://github.com/Reallm-dev/reallm-plugin \
  ~/.cursor/plugins/local/reallm
```

Reload Cursor. Open Settings > MCP, and click **Connect** next to reallm to sign in.

### VS Code (GitHub Copilot)

Open `vscode://chat-plugin/install?source=Reallm-dev%2Freallm-plugin&plugin=reallm`, or run **Chat: Install Plugin from Source** and enter `https://github.com/Reallm-dev/reallm-plugin`. Start the reallm server when VS Code asks, and sign in.

### Gemini CLI

```bash
gemini extensions install https://github.com/Reallm-dev/reallm-plugin
```

Then, in Gemini, `/mcp auth reallm`.

### OpenCode

```bash
git clone --depth 1 https://github.com/Reallm-dev/reallm-plugin ~/reallm-plugin
mkdir -p ~/.agents/skills && cp -R ~/reallm-plugin/skills/. ~/.agents/skills/
opencode mcp add reallm --url https://api.reallm.dev/v1/mcp
opencode mcp auth reallm
```

OpenCode reads skills from `~/.agents/skills`.

### Any other agent

Copy the four folders in `skills/` to where your agent keeps skills. Most agents read `~/.agents/skills`:

```bash
git clone --depth 1 https://github.com/Reallm-dev/reallm-plugin ~/reallm-plugin
mkdir -p ~/.agents/skills && cp -R ~/reallm-plugin/skills/. ~/.agents/skills/
```

Then add an HTTP (Streamable HTTP) MCP server named `reallm` at `https://api.reallm.dev/v1/mcp`, with no headers, and sign in when the agent asks. Windsurf, Zed, Kiro, Amp, Cline and the others all take it.

## Signing in

The first time the agent connects, your browser opens the Reallm console and asks you to approve the agent. That's it: no key to copy. You can see and disconnect connected agents under Account > Agents in the console.

For CI or a machine without a browser, make an **agent token** on the same page instead (it starts with `rlm_agent_`, works only on the MCP server, and lasts 90 days), and send it as `Authorization: Bearer <token>`. The Agents page shows the exact setup for each agent with the token filled in.

What the agent can't do from here: change your plan or billing, delete or revoke anything, or read a provider key back. Those stay in the console.

## Use it

In your app's folder, ask your agent:

- "Set up Reallm in this app."
- "Move this app's OpenAI calls to Reallm."
- "Add a streaming chat screen with Reallm."
- "Why did my last Reallm request fail?"
- "Get this app ready for TestFlight."

The setup prompts on [reallm.dev](https://reallm.dev) and in the [console](https://console.reallm.dev) work too: paste one, and the agent picks up `reallm-setup`.

## Docs

- [docs.reallm.dev](https://docs.reallm.dev), and every page as Markdown from [llms.txt](https://docs.reallm.dev/llms.txt)
- [The plugin's page](https://docs.reallm.dev/agents/plugin/)

## Support

Found a bug, or a skill that gets something wrong? Open an issue in this repository. For anything about your account, write to [contact@reallm.dev](mailto:contact@reallm.dev).
