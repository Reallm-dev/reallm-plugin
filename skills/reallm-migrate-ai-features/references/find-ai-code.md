# Finding the AI code

Search wide first, then read each hit. Use your own search tool, ignore upper and lower case, and skip build output and third-party code.

## In the app

Search the Swift files, property lists, build configuration files, schemes and JSON files for:

- **Provider addresses:** the API hosts of OpenAI, Anthropic, OpenRouter, Google (Gemini and Vertex AI), Groq, Together, Fireworks, Mistral, DeepSeek and xAI, and AIProxy's.
- **SDK imports:** `OpenAI`, `OpenAIKit`, `SwiftOpenAI`, `SwiftAnthropic`, `Anthropic`, `AIProxy`, `GoogleGenerativeAI`, `FirebaseAI`, `FirebaseVertexAI`, `LangChain`, `Ollama`.
- **Keys:** long strings that start with `sk-` (OpenAI; `sk-ant-` is Anthropic's and `sk-or-v1-` OpenRouter's) or `AIza` (Google's). Look in environment files too. Note where each one is, and don't repeat the key.
- **The app's own backend:** every web address in the Swift code that isn't Apple's, Reallm's or an XML schema's. Find the base address, then the routes the app calls on it.
- **Third-party libraries:** the project's list of them, for the SDKs above, Firebase's AI products and Google's Swift SDK for Gemini.
- **Remote config:** a system prompt or model id read from Firebase Remote Config or the app's own config route.
- **Words in the code:** `systemPrompt`, `messages`, `completion`, `chat`, `assistant`, `prompt`, `temperature`, `max_tokens`, `stream`.

## In a backend

If the app calls its own server for AI, find the route and read what it does around the model call. Search the server's code, whatever its language, for:

- **The model call:** imports of OpenAI's, Anthropic's or Google's SDK, of a layer over them (LangChain, LlamaIndex, LiteLLM, Vercel's AI SDK), and the provider addresses above.
- **The keys:** where the server reads its OpenAI, Anthropic, OpenRouter or Google key from.
- **Limits and credits around the call:** `credit`, `quota`, `usage`, `rate limit`, `subscription`, `entitlement`, `is_pro`, `isPremium`, `free_tier`, `messages_left`. Leave the tests out.

Firebase Cloud Functions, Supabase Edge Functions, API routes in a Vercel or Next.js project, Django or Flask views, and Express routers are the usual places.

For each route the app calls, write down: who may call it (auth), what it reads before the call (the user's data, their plan), the model call itself, and what it does after (saves the reply, counts usage, sends a push). That's what decides whether the feature moves whole, moves with a tool, or stays.
