# Connecting Reallm's MCP server

Reallm's MCP server is `https://api.reallm.dev/v1/mcp` (Streamable HTTP). The developer signs in once in their browser and approves the agent on a Reallm console page. Nothing to copy. You can add the server yourself where a command does it, but the sign-in is theirs, and most agents only load a new server's tools after a restart or a reconnect.

So: add it if you can, give the developer the one step that's theirs, and tell them what to say when it's done ("continue"). While they do it, work on the parts that don't need Reallm.

## Per agent

| Agent | Add the server | The developer's step |
| --- | --- | --- |
| Claude Code | `claude mcp add --transport http reallm https://api.reallm.dev/v1/mcp` | Run `/mcp`, pick reallm, Authenticate, approve in the browser. |
| Codex (CLI, app) | `codex mcp add reallm --url https://api.reallm.dev/v1/mcp` | Run `codex mcp login reallm`, approve in the browser, then start a new Codex session. |
| Cursor | Settings > MCP > Add, or `.cursor/mcp.json`: `{"mcpServers":{"reallm":{"url":"https://api.reallm.dev/v1/mcp"}}}` | Click Connect next to reallm, approve in the browser. |
| VS Code (Copilot) | Command palette: MCP: Add Server > HTTP, URL above, name `reallm` | Start the server when asked, approve in the browser. |
| OpenCode | `opencode mcp add reallm --url https://api.reallm.dev/v1/mcp` | Run `opencode mcp auth reallm`, approve, restart OpenCode. |
| Gemini CLI | `gemini mcp add --transport http reallm https://api.reallm.dev/v1/mcp` | In Gemini, run `/mcp auth reallm`, approve. |
| Windsurf, Zed, Kiro, Amp, Cline, others | An HTTP (Streamable HTTP) MCP server named `reallm` at the URL above, no headers | Sign in when the agent asks. |

Easier still, the Reallm plugin adds the server and these skills in one install: see https://docs.reallm.dev/agents/plugin/.

## Without a browser: an agent token

For CI, a headless machine, or an agent that can't do the sign-in, the developer makes an agent token in the console (Account > Agents, https://console.reallm.dev/account/agents). It starts with `rlm_agent_`, is shown once, and works only on the MCP server. They send it as `Authorization: Bearer <token>`, with the token in place of `YOUR_AGENT_TOKEN` below:

- Claude Code: `claude mcp add --transport http reallm https://api.reallm.dev/v1/mcp --header "Authorization: Bearer YOUR_AGENT_TOKEN"`
- Codex, in `~/.codex/config.toml`: `[mcp_servers.reallm]` with `url = "https://api.reallm.dev/v1/mcp"` and `http_headers = { Authorization = "Bearer YOUR_AGENT_TOKEN" }`
- OpenCode: `opencode mcp add reallm --url https://api.reallm.dev/v1/mcp --header "Authorization=Bearer YOUR_AGENT_TOKEN"`
- Others: a header `Authorization: Bearer <token>` on the server above. The Agents page shows the snippet for each agent with the token filled in.

The token is the developer's to keep. Don't ask them to paste it into the chat, and never write it into the repository.
