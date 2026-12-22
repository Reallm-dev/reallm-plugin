# Connecting Reallm's MCP server

The Reallm plugin brings Reallm's MCP server with it, named `reallm`. When its tools are missing, the server is there but not signed in yet, the agent hasn't loaded it, or the agent has only the skills.

Connecting is the developer's step, in their agent's own settings. Don't change the agent's settings or configuration files yourself. Give them the one step, the way developer-handoffs.md words it, and tell them what to say when it's done ("continue"). While they do it, work on the parts that don't need Reallm.

## What to tell the developer

- **The agent has the plugin:** open the agent's list of MCP servers (in Claude Code, the `/mcp` command), pick **reallm** and sign in. Most agents only load a server's tools after a restart or a reconnect.
- **Gemini CLI:** the extension brings the skills but not the server. The developer adds the server by hand, as the plugin's page in Reallm's docs says, then signs in.
- **The agent has only the skills:** the developer adds Reallm's MCP server to it, `https://api.reallm.dev/v1/mcp`, in the agent's own list of servers, then signs in. Reallm's docs (docs.reallm.dev, under Agents) show where that is in each agent.

The sign-in opens a Reallm console page in their browser, where they approve the agent. Nothing to copy.

## Without a browser: an agent token

For CI, a headless machine, or an agent that can't do the sign-in, the developer makes an agent token in the console (Account > Agents). It is shown once and works only on the MCP server. The same page shows the setup for each agent with the token already filled in, so point the developer there and let them add it to their agent themselves.

The token is the developer's to keep. Don't ask them to paste it into the chat, and never write it into the repository.
