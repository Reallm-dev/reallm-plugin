# Finding the AI code

Search wide first, then read each hit. Skip build output and dependencies (`.build/`, `DerivedData/`, `Pods/`, `Carthage/`, `node_modules/`, `venv/`).

## In the app

```bash
# Provider hosts, SDK imports, keys
grep -rniE "api\.openai\.com|api\.anthropic\.com|openrouter\.ai|generativelanguage\.googleapis|aiplatform\.googleapis|api\.groq\.com|api\.together|api\.fireworks|api\.mistral|api\.deepseek|api\.x\.ai|aiproxy" \
  --include=*.swift --include=*.plist --include=*.xcconfig --include=*.json . | grep -vE "/(\.build|DerivedData|Pods)/"
grep -rnE "^import (OpenAI|OpenAIKit|SwiftOpenAI|SwiftAnthropic|Anthropic|AIProxy|GoogleGenerativeAI|FirebaseAI|FirebaseVertexAI|LangChain|Ollama)" --include=*.swift .
grep -rnoE "sk-[A-Za-z0-9_-]{16,}|sk-ant-[A-Za-z0-9_-]{16,}|sk-or-v1-[A-Za-z0-9]{16,}|AIza[0-9A-Za-z_-]{30,}" --include=*.swift --include=*.plist --include=*.xcconfig --include=*.xcscheme --include=*.json --include=*.env . 
# The app's own backend: its base URL, then the routes it calls
grep -rnE "https?://[a-z0-9.-]+\.(com|app|dev|io|net|cloud|run)[^\"' ]*" --include=*.swift . | grep -viE "apple\.com|reallm\.dev|w3\.org" | head -50
```

Also look at:

- **Package dependencies:** `Package.resolved` (in the `.xcodeproj` or `.xcworkspace`) and `Podfile.lock` for the packages above, `firebase-ios-sdk` with `FirebaseAI`/`FirebaseVertexAI`, `generative-ai-swift`.
- **Remote config:** a system prompt or model id fetched from Firebase Remote Config or the app's own config endpoint.
- **Words in the code:** `systemPrompt`, `messages`, `completion`, `chat`, `assistant`, `prompt`, `temperature`, `max_tokens`, `stream`.

## In a backend

If the app calls its own server for AI, find the route and read what it does around the model call.

```bash
# Python, Node, Go, Ruby, PHP, Deno: SDK imports and hosts
grep -rnE "from openai|import openai|from anthropic|import anthropic|google\.generativeai|google\.genai|vertexai|langchain|llama_index|litellm|require\(.(openai|@anthropic-ai/sdk|@google/generative-ai)|from .(openai|@anthropic-ai/sdk|@google/genai|ai).;?$|sashabaranov/go-openai|ruby-openai" . | grep -vE "node_modules|venv|\.venv|site-packages"
# Where keys come from
grep -rnE "(OPENAI|ANTHROPIC|OPENROUTER|GEMINI|GOOGLE)_API_KEY" . | grep -vE "node_modules|venv"
# Limits and credits around the call
grep -rniE "credit|quota|usage|rate.?limit|subscription|entitlement|is_pro|isPremium|free_tier|messages_left" . | grep -vE "node_modules|venv|test" | head -50
```

Firebase Cloud Functions (`functions/`), Supabase Edge Functions (`supabase/functions/`), Vercel or Next.js API routes (`app/api/`, `pages/api/`), Django or Flask views, and Express routers are the usual places.

For each route the app calls, write down: who may call it (auth), what it reads before the call (the user's data, their plan), the model call itself, and what it does after (saves the reply, counts usage, sends a push). That's what decides whether the feature moves whole, moves with a tool, or stays.
