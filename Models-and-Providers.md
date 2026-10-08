# Models & providers

```bash
jettstui model                      # interactive picker
jettstui -m anthropic/claude-sonnet-4.6 --provider openrouter
/model openrouter:anthropic/claude-sonnet-4.6   # inside a conversation
```

## Built-in providers (44)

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
