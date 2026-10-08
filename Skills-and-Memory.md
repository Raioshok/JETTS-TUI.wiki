# Skills & memory

## Skills

A skill is a folder with a `SKILL.md` that teaches the agent a procedure. Run one with `/<skill-name>` or `jettstui -s <skill>`; the agent also loads them on its own and can write new ones.

```bash
jettstui skills browse            # browse the hub
jettstui skills install official/<category>/<skill>
jettstui skills list | check | update | audit | uninstall
jettstui bundles create <alias> <skill> <skill> ...
jettstui curator status | run | pin | archive | restore | rollback
```

JettsTUI ships **71 bundled skills** (active by default) and **111 optional skills** in 21 categories (autonomous-ai-agents, blockchain, communication, creative, data-science, devops, dogfood, email, finance, gaming, health, mcp, migration, mlops, payments, productivity, research, security, software-development, web-development, yuanbao) that you install explicitly.

## Bundled skills

### apple

| Skill | Description |
| --- | --- |
| `apple-notes` | Manage Apple Notes via memo CLI: create, search, edit. |
| `apple-reminders` | Apple Reminders via remindctl: add, list, complete. |
| `findmy` | Track Apple devices/AirTags via FindMy.app on macOS. |
| `imessage` | Send and receive iMessages/SMS via the imsg CLI on macOS. |

### autonomous-ai-agents

| Skill | Description |
| --- | --- |
| `claude-code` | Delegate coding to Claude Code CLI (features, PRs). |
| `codex` | Delegate coding to OpenAI Codex CLI (features, PRs). |
| `computer-use` | \| |
| `jettstui` | Use, configure, theme, extend, and orchestrate JettsTUI. |
| `opencode` | Delegate coding to OpenCode CLI (features, PR review). |
| `token-efficient-work` | Plan and execute expensive or repeated agent work with explicit budgets, narrow delegation, concise reporting, persistent preferences, and resumable progress. |

### creative

| Skill | Description |
| --- | --- |
| `architecture-diagram` | Dark-themed SVG architecture/cloud/infra diagrams as HTML. |
| `ascii-art` | ASCII art: pyfiglet, cowsay, boxes, image-to-ascii. |
| `ascii-video` | ASCII video: convert video/audio to colored ASCII MP4/GIF. |
| `baoyu-infographic` | Infographics: 21 layouts x 21 styles (信息图, 可视化). |
| `claude-design` | Design one-off HTML artifacts (landing, deck, prototype). |
| `comfyui` | Generate images, video, and audio via diffusion workflows. |
| `design-md` | Author/validate/export Google's DESIGN.md token spec files. |
| `excalidraw` | Hand-drawn Excalidraw JSON diagrams (arch, flow, seq). |
| `humanizer` | Humanize text: strip AI-isms and add real voice. |
| `manim-video` | Manim CE animations: 3Blue1Brown math/algo videos. |
| `p5js` | p5.js sketches: gen art, shaders, interactive, 3D. |
| `popular-web-designs` | 54 real design systems (Stripe, Linear, Vercel) as HTML/CSS. |
| `pretext` | Build creative browser demos with DOM-free text layout. |
| `sketch` | Throwaway HTML mockups: 2-3 design variants to compare. |
| `songwriting-and-ai-music` | Songwriting craft and Suno AI music prompts. |
| `touchdesigner-mcp` | Control TouchDesigner via twozero MCP. |

### email

| Skill | Description |
| --- | --- |
| `himalaya` | Himalaya CLI: IMAP/SMTP email from terminal. |

### github

| Skill | Description |
| --- | --- |
| `codebase-inspection` | Inspect codebases w/ pygount: LOC, languages, ratios. |
| `github-auth` | GitHub auth setup: HTTPS tokens, SSH keys, gh CLI login. |
| `github-code-review` | Review PRs: diffs, inline comments via gh or REST. |
| `github-issues` | Create, triage, label, assign GitHub issues via gh or REST. |
| `github-pr-workflow` | GitHub PR lifecycle: branch, commit, open, CI, merge. |
| `github-repo-management` | Clone/create/fork repos; manage remotes, releases. |

### media

| Skill | Description |
| --- | --- |
| `gif-search` | Search/download GIFs from Tenor via curl + jq. |
| `songsee` | Audio spectrograms/features (mel, chroma, MFCC) via CLI. |
| `youtube-content` | YouTube transcripts to summaries, threads, blogs. |

### mlops

| Skill | Description |
| --- | --- |
| `evaluating-llms-harness` | lm-eval-harness: benchmark LLMs (MMLU, GSM8K, etc.). |
| `weights-and-biases` | W&B: log ML experiments, sweeps, model registry, dashboards. |
| `huggingface-hub` | HuggingFace hf CLI: search/download/upload models, datasets. |
| `llama-cpp` | llama.cpp local GGUF inference + HF Hub model discovery. |
| `serving-llms-vllm` | vLLM: high-throughput LLM serving, OpenAI API, quantization. |

### note-taking

| Skill | Description |
| --- | --- |
| `obsidian` | Read, search, create, and edit notes in the Obsidian vault. |

### productivity

| Skill | Description |
| --- | --- |
| `airtable` | Airtable REST API via curl. Records CRUD, filters, upserts. |
| `docx` | Create, read, edit Word .docx documents and templates. |
| `google-workspace` | Gmail, Calendar, Drive, Docs, Sheets via gws CLI or Python. |
| `maps` | Geocode, POIs, routes, timezones via OpenStreetMap/OSRM. |
| `nano-pdf` | Edit text in existing PDFs via natural-language prompts. |
| `notion` | Notion API + ntn CLI: pages, databases, markdown, Workers. |
| `ocr-and-documents` | Extract text from PDFs/scans (pymupdf, marker-pdf). |
| `pdf` | Create, merge, split, fill, and secure PDF files. |
| `powerpoint` | Create, read, edit .pptx decks, slides, notes, templates. |
| `teams-meeting-pipeline` | Teams meeting summaries, job replay, Graph subscriptions. |
| `xlsx` | Create, read, edit Excel .xlsx spreadsheets and CSVs. |

### research

| Skill | Description |
| --- | --- |
| `arxiv` | Search arXiv papers by keyword, author, category, or ID. |
| `blogwatcher` | Monitor blogs and RSS/Atom feeds via blogwatcher-cli tool. |
| `llm-wiki` | Karpathy's LLM Wiki: build/query interlinked markdown KB. |
| `polymarket` | Query Polymarket: markets, prices, orderbooks, history. |
| `research-paper-writing` | Write ML papers for NeurIPS/ICML/ICLR: design→submit. |

### smart-home

| Skill | Description |
| --- | --- |
| `openhue` | Control Philips Hue lights, scenes, rooms via OpenHue CLI. |

### social-media

| Skill | Description |
| --- | --- |
| `xurl` | X/Twitter via xurl CLI: raw post search, posting, DM, media. |

### software-development

| Skill | Description |
| --- | --- |
| `dogfood` | Exploratory QA of web apps: find bugs, evidence, reports. |
| `inspecting-jettstui-desktop-dom` | Read the live JettsTUI desktop DOM/CSS over CDP. |
| `jettstui-skill-authoring` | Author in-repo SKILL.md files: frontmatter and structure. |
| `node-inspect-debugger` | Debug Node.js via --inspect + Chrome DevTools Protocol CLI. |
| `plan` | Write a markdown plan to .jettstui/plans/; no execution. |
| `python-debugpy` | Debug Python: pdb REPL + debugpy remote (DAP). |
| `requesting-code-review` | Pre-commit review: security scan, quality gates, auto-fix. |
| `simplify-code` | Parallel 4-agent cleanup of recent code changes. |
| `spike` | Throwaway experiments to validate an idea before build. |
| `systematic-debugging` | 4-phase root cause debugging: understand bugs before fixing. |
| `test-driven-development` | TDD: enforce RED-GREEN-REFACTOR, tests before code. |

## Memory

- **Built-in** — `MEMORY.md` (agent notes) and `USER.md` (what it knows about you), edited by the `memory` tool.
- **External providers** — Honcho, Mem0, Supermemory, ByteRover, Hindsight, Holographic, OpenViking, RetainDB. Configure with `jettstui memory setup`; check with `jettstui memory status`.
- **Session search** — every conversation is indexed with SQLite FTS5 and searchable by the agent.
- **Journey** — `jettstui journey` shows what was learned and when.
- **Sessions** — `jettstui sessions list|browse|export|rename|prune|archive|stats`.
