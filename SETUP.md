# Setup Guide — n8n Ask Uncle Sleep

This document walks through deploying this workflow in your own n8n instance.

## Prerequisites

- n8n >= 1.0 (this workflow was built and tested with n8n 2.29.9)
- API keys for: OpenAI, Google Gemini (or OpenRouter as fallback), Google Sheets, Telegram
- A Google Sheet with theme data (see template below)

## Step 1: Get API keys

### OpenAI
1. Sign up at https://platform.openai.com
2. Create an API key at https://platform.openai.com/api-keys
3. Note: requires a paid account or trial credits

### Google Gemini
1. Sign up at https://aistudio.google.com
2. Create an API key at https://aistudio.google.com/app/apikey
3. Free tier available

### OpenRouter (optional)
1. Sign up at https://openrouter.ai
2. Create an API key at https://openrouter.ai/keys
3. Free tier available; pay-as-you-go for premium models

### Google Sheets
1. Create a Google Cloud project at https://console.cloud.google.com
2. Enable Google Sheets API
3. Create OAuth2 credentials
4. Or use a Service Account with a service-account JSON key

### Telegram
1. Message @BotFather on Telegram
2. `/newbot` → give it a name → copy the bot token
3. Get your chat_id: message the bot, then visit `https://api.telegram.org/bot<TOKEN>/getUpdates`

## Step 2: Create the Google Sheet

Create a sheet with this structure (row 1 = header, row 2+ = data):

| theme | status | opening | outro | title | master_script | image_prompts | created_at |
|-------|--------|---------|-------|-------|---------------|---------------|------------|
| How to negotiate salary | pending | | | | | | |
| Building a startup in 30 days | pending | | | | | | |

The workflow reads row 2 (first pending theme) and writes outputs back to columns C–H.

## Step 3: Create n8n credentials

In n8n: **Settings → Credentials → New**

For each service, create the credential and paste your API key. Name them descriptively (e.g., `OpenAI - Production`).

## Step 4: Import the workflow

1. **Workflows → Import from File**
2. Select `workflow.json`
3. The workflow imports with placeholder credential references
4. Open each credential-requiring node and assign the credential you created in Step 3

### Nodes that need credentials

- `Opening Writter` (OpenAI)
- `Outro` (OpenAI)
- `create_title` (Google Gemini)
- `master_writer` (OpenAI or OpenRouter)
- `Get_theme` (Google Sheets)
- Save-to-sheet nodes (Google Sheets)
- `Generate Image Prompts` (OpenAI)
- Telegram node

## Step 5: Configure the sheet ID

In the `Get_theme` node:
- Replace the placeholder spreadsheet ID with your actual sheet ID
- The ID is in the URL: `https://docs.google.com/spreadsheets/d/<THIS_PART>/edit`

## Step 6: Test

1. Add a theme to your Google Sheet (column A, status = `pending`)
2. Click **Execute Workflow** in n8n
3. Watch the execution log as each stage runs
4. Check the Telegram notification when complete
5. Verify outputs in the Google Sheet

## Troubleshooting

### "Invalid credentials"
Re-check the credential assignment on the failing node. n8n credentials are case-sensitive.

### "Sheet not found"
Make sure the spreadsheet ID is correct and the credential has read access.

### Telegram not delivering
- Verify the chat_id is correct (use `getUpdates` to find it)
- Make sure the bot isn't blocked by the user

### LLM output malformed
OpenAI/Gemini sometimes return malformed JSON. The Code nodes handle this — but if you see frequent failures, lower the temperature or add JSON-mode to the prompt.

---

## Customization ideas

- **Add a stage**: insert a new LLM call between `master_writer` and `assemble_final` (e.g., a fact-checker pass)
- **Swap models**: replace OpenAI with Anthropic by editing the model name
- **Schedule it**: replace `Manual Trigger` with `Schedule Trigger` (e.g., daily at 9am)
- **Multi-language**: add a "language" column to the sheet, pass it to prompts
- **Cost tracking**: add a Code node that sums token usage from each LLM call and writes to a separate sheet

---

## License

MIT.