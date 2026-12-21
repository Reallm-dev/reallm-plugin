<!-- Copied from docs-site/src/content/docs/console/prompts.md by agent-plugin/scripts/sync.mjs. Edit that page, not this file. -->

# Prompts

System prompts kept on the server, versioned, filled with your app's input, and never sent to the device. (https://docs.reallm.dev/console/prompts/)

A Prompt is a system prompt that lives in the console instead of in your app. The app starts a conversation by the Prompt's name and sends its input. Reallm puts the text in on the server, so the text never reaches the device.

```swift
let messages: [Message] = [
    .prompt("tarot-reading", input: ["name": "Anna", "card": "Death"]),
    .user("What does it mean?"),
]
let reply = try await Chat(messages: messages).invoke()
```

## Writing one

- **Variables**: `{{name}}` where the app's input goes. Each can be required, have a default, or be a choice from a list.
- **Examples** go in the text.
- **Snippets**: text several Prompts share, included as `{{> name}}`. Each snippet lists the Prompts that use it.
- **What it runs on**: an alias or a model. The app doesn't name one.

## Versions

Publish the draft and it becomes the next version and goes live. New conversations get the live version. Conversations already under way stay on the version they started with, because every reply carries its version and the app sends it back.

- See what changed between the draft and the live version before publishing.
- If the new version would refuse input that apps already send, publishing asks you to confirm.
- Make an earlier version live again to roll back. Switch a version off without deleting it.
- An app can ask for a version by number: `.prompt("tarot-reading", input: …, version: 3)`.

## Try it, Compare and the Prompt Lab

- **Try it**: a streaming chat in the editor, with your inputs.
- **Compare**: up to 3 versions or models side by side.
- **Prompt Lab**: **Generate** writes a Prompt from a description. **Optimize** improves one for the model it runs on, round by round, with each edit explained. It runs on your own providers, with a writer model you choose.

None of these count against your plan.

## Errors an app can get

| Error | When |
| --- | --- |
| `400 invalid_prompt_input` | The input fails the version's variables. `detail` names the field and why |
| `403 prompt_disabled` | The Prompt is off, or has no live version |
| `404 unknown_prompt` | No Prompt with that slug in the project |
| `404 unknown_prompt_version` | The requested version doesn't exist |
| `409 prompt_not_runnable` | The version's alias was deleted and it has no model |
| `409 prompt_version_disabled` | The pinned version is off, and the live version can't take the conversation's input |

None of them include the Prompt's text. A provider error in a Prompt conversation keeps its status and code, but its message becomes Reallm's own sentence, since a provider's message can quote the request.

## Keeping the text in

The text isn't sent to the app, but a model can still be asked to repeat its instructions. A [prompt leak safeguard](safeguards.md) stops a reply that starts reciting them. Only OpenAI's own body fields reach the provider in a Prompt conversation, so a provider option that echoes the request can't be slipped in.
