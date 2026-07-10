# n8n Ask Uncle Sleep — Modular Script Generation Pipeline

> A modular, multi-stage n8n pipeline that generates structured podcast scripts using chained LLM calls, code transforms, and Google Sheets as a database.

**Use case**: Generate complete podcast episodes on a recurring schedule — opening, outro, theme extraction, master script, image generation, video prompts, Telegram notification, all orchestrated in one workflow.

---

## What this workflow does

This is a **production-grade n8n workflow** that generates a full podcast episode from a theme pulled from Google Sheets. The pipeline is broken into modular stages (each stage is a separate LLM or transform call), so you can swap models, change prompts, or insert new stages without rewriting the whole thing.

**Trigger**: Manual (one-click) or Scheduled
**Output**: Theme → Master Script → Opening → Outro → Image Prompts → Telegram notification
**Persistence**: Each run is logged to Google Sheets so you can review/edit/redo

---

## Architecture

```
┌─────────────────┐
│  Manual Trigger │
└────────┬────────┘
         │
         ▼
┌─────────────────────┐
│ Get theme from      │
│ Google Sheets       │
└────────┬────────────┘
         │
         ▼
┌─────────────────────┐     ┌──────────────┐
│ Opening Writter     │────▶│ Code: format │
│ (OpenAI / Gemini)   │     │ + cleanup    │
└─────────────────────┘     └──────┬───────┘
                                  │
                                  ▼
                         ┌──────────────────┐
                         │ Save to Sheet    │
                         └──────┬───────────┘
                                │
        ┌───────────────────────┴───────────────────────┐
        │                                               │
        ▼                                               ▼
┌─────────────────────┐                      ┌─────────────────┐
│ Outro (LLM)         │                      │ Title (Gemini)  │
└────────┬────────────┘                      └────────┬────────┘
         │                                            │
         ▼                                            ▼
┌─────────────────────┐                      ┌─────────────────┐
│ master_writer (LLM) │◀─────────────────────│ Combine all     │
└────────┬────────────┘                      └─────────────────┘
         │
         ▼
┌─────────────────────┐
│ Code: assemble      │
│ final script        │
└────────┬────────────┘
         │
         ▼
┌─────────────────────┐
│ Save to Google Sheet│
└────────┬────────────┘
         │
         ▼
┌─────────────────────┐
│ Generate Image      │
│ Prompts (OpenAI)    │
└────────┬────────────┘
         │
         ▼
┌─────────────────────┐
│ Telegram: notify    │
│ "Episode ready"     │
└─────────────────────┘
```

The full workflow has **31 nodes** with multiple parallel branches for opening/outro generation. Each stage can be edited independently.

---

## Stack

| Component | Purpose |
|-----------|---------|
| **n8n** | Workflow orchestration |
| **OpenAI** | Master script writer, image prompt generation |
| **Google Gemini** | Title generation (parallel branch) |
| **OpenRouter** | Alternative LLM routing (some branches) |
| **Google Sheets** | Theme database + run history |
| **Telegram** | Notification when episode is ready |
| **Code (JavaScript)** | Format transforms, script assembly |

---

## Why modular

Most "AI content generation" workflows are monolithic: one giant prompt that does everything. That breaks the moment you want to:

- **Swap the writer LLM** (OpenAI → Anthropic → local Ollama) without rewriting prompts
- **Re-run just one stage** (regenerate the outro without touching the master script)
- **Insert quality checks** (Code node validates JSON, retries on failure)
- **Track cost per stage** (each stage logs token usage separately)
- **A/B test prompts** (run opening_writer_v1 vs v2 against the same theme)

This workflow demonstrates all five patterns.

---

## Setup

### 1. Import the workflow

```bash
# In n8n UI
Workflows → Import from File → select workflow.json
```

### 2. Configure credentials

Create these credentials in n8n (Settings → Credentials):

| Service | Type | How to get |
|---------|------|------------|
| OpenAI | `openAiApi` | https://platform.openai.com/api-keys |
| Google Gemini | `googlePalmApi` | https://aistudio.google.com/app/apikey |
| OpenRouter | `httpHeaderAuth` | https://openrouter.ai/keys |
| Google Sheets | `googleSheetsOAuth2Api` | OAuth2 flow |
| Telegram | `telegramApi` | Bot via @BotFather |

Then in the workflow, click each node and assign its credential.

### 3. Create the Google Sheet

The workflow expects a sheet with at least these columns:

| Column | Example |
|--------|---------|
| theme | "How to negotiate salary" |
| status | pending / writing / done |
| opening | (output) |
| outro | (output) |
| title | (output) |
| master_script | (output) |
| image_prompts | (output) |
| created_at | 2026-07-09T22:00:00Z |

Populate column 1 with themes; the workflow reads the first pending one.

### 4. Run it

Manual Trigger fires the workflow. Or replace with a Schedule Trigger for daily runs.

---

## File structure

```
n8n-ask-uncle-sleep/
├── README.md                   # This file
├── workflow.json               # Complete sanitized n8n workflow (31 nodes)
├── .gitignore                  # Excludes editor state
└── SETUP.md                    # Detailed credential setup guide
```

---

## What I learned building this

- **Modular > monolithic** — keeping each stage small (one prompt, one transform) lets you debug and iterate.
- **Google Sheets as a state machine** — much simpler than a real database for low-volume human-in-the-loop workflows.
- **Parallel branches** — running title generation and outro generation in parallel cuts wall-clock time by ~50%.
- **Code nodes for transforms** — sometimes a 5-line JavaScript function is faster and more reliable than another LLM call.

---

## About the author

Built by [Shawn Pan](https://github.com/shawn137080). See [n8n-portfolio](https://github.com/shawn137080/n8n-portfolio) for more workflows.

Self-hosted n8n workflow that demonstrates modular AI content generation, parallel branching, and Google Sheets as a state store.

---

## License

MIT. Self-hosted, no vendor lock-in.