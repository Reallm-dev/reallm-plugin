# Setting up Reallm without the MCP server

Use this when the developer can't connect Reallm's MCP server in this agent. The console does what the tools would have done, and you do everything in the code.

1. **In the console, the developer** (at https://console.reallm.dev):
   - opens or creates the project,
   - adds a provider and pastes its key (Providers),
   - adds the app with its bundle id and team id (Apps). Give them both values: read them from the Xcode project yourself, as in step 3 of the skill. Its App Attest environment is `development` while the app runs from Xcode,
   - creates an app key on the app (App keys) and gives it to you. It isn't a secret.
   A new project's home page lists these four steps and the Swift code with the real app key.
2. **You** do steps 3, 6 (pick the model with them), 7 and 8 of the skill as written, with the app key they gave you. Without the guide, the Swift package's address is in the Quickstart of Reallm's docs. For the Simulator, they create a developer token on the app's Developer tokens tab and add it to their own scheme. Don't ask them to paste it to you.
3. **Check it worked:** after they run the app and send one message, it shows on the project's Logs page with its model, provider, tokens and cost. If it's not there, use the reallm-debug-requests skill: its error table works without MCP, from the error the app gets.

The SDK's own pages are at https://docs.reallm.dev (every page also as Markdown: https://docs.reallm.dev/llms.txt lists them).
