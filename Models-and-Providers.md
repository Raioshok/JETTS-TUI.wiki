# Models & providers

```bash
jettstui model                      # interactive picker
jettstui -m anthropic/claude-sonnet-4.6 --provider openrouter
/model openrouter:anthropic/claude-sonnet-4.6   # inside a conversation
```

## Built-in providers (45)

- Alibaba Cloud (Coding Plan)
- Alibaba Qwen (Model Studio)
- Anthropic
- Arcee AI
- AWS Bedrock
- Azure Foundry
- Cerebras
- Custom OpenAI-compatible endpoint
- DeepInfra
- DeepSeek
- Fireworks AI
- GitHub Copilot
- GitHub Copilot (ACP)
- GitHub Models
- GMI Cloud
- Google Antigravity (Google AI Pro / Ultra sign-in)
- Google Gemini
- Google Vertex AI
- Groq
- HuggingFace
- Kilo Code
- Kimi (Moonshot) Coding
- Kimi Coding (China)
- LLM7.io
- MiniMax
- MiniMax (China)
- MiniMax (OAuth)
- Mistral AI
- Nebius Token Factory
- NovitaAI
- NVIDIA NIM
- Ollama (local)
- Ollama Cloud
- OpenAI Codex (ChatGPT sign-in)
- OpenCode Go
- OpenCode Zen
- OpenRouter
- OVHcloud AI Endpoints
- Qwen (OAuth)
- SambaNova
- StepFun
- Upstage Solar
- xAI Grok
- Xiaomi MiMo
- Z.AI (GLM)

Any OpenAI-compatible server (vLLM, LM Studio, llama.cpp, LiteLLM, ...) works through **Custom endpoint**. Providers are plugins under `plugins/model-providers/`; drop your own into `~/.jettstui/plugins/model-providers/<name>/` to add or override one.

## Google Antigravity (Google AI Pro / Ultra)

Use the Antigravity quota of a Google AI Pro or Ultra plan for Gemini 3 and Claude models by signing in with your Google account; no API key is needed.

```bash
jettstui auth add antigravity     # sign in (browser)
jettstui model                    # Google Gemini → Google Antigravity, then pick a model
```

- **Desktop app:** pick **Google Antigravity (AI Pro / Ultra)** in the provider list. Sign-in finishes by itself after you approve in the browser; pasting the `localhost:51121/...` URL from the address bar also works.
- **SSH / remote:** the CLI prints the sign-in URL. After approving, copy the URL of the `localhost` page that fails to load and paste it back.
- **Models:** the picker lists what your account can use (for example `gemini-3.1-pro-high`, `gemini-3-flash`, `claude-sonnet-4-6`, `claude-opus-4-6-thinking`). `/reasoning` sets the Gemini thinking level or the Claude thinking budget.
- **Status:** `jettstui status` shows the signed-in account and plan. Tokens live in `auth.json` and refresh automatically; side tasks (titles, compression) stay on Antigravity too.
- **Own OAuth client:** set `ANTIGRAVITY_OAUTH_CLIENT_ID` and `ANTIGRAVITY_OAUTH_CLIENT_SECRET` in `.env` to override the built-in one.

> **Warning:** Antigravity is not a public API. Google's terms allow it only through Google's own Antigravity client, and some users of third-party integrations have reported account restrictions. Use an account you are prepared to risk; `gemini` (AI Studio key) and `vertex` are the supported routes.

## Resilience and routing

| Feature | Command / key |
| --- | --- |
| Fallback chain | `jettstui fallback add|list|remove|clear` |
| Multiple keys per provider | `jettstui auth add|list|remove|reset|status` |
| Sign out | `jettstui logout`, `jettstui auth logout` |
| Mixture of Agents | `jettstui moa configure`, `/moa` |
| Local proxy for OAuth providers | `jettstui proxy start` |
| Side-task models | `auxiliary.<task>` in `config.yaml` |
| Reasoning effort | `/reasoning`, `agent.reasoning_effort` |
| Retire deprecated models | `jettstui migrate` |
