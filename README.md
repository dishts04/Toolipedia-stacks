# Toolipedia Stacks — n8n Workflow Templates

Free, importable n8n workflow templates for stacks recommended by [Toolipedia](https://dishts04.github.io/Toolipedia).

Run your advisor analysis → get your stack → download the matching template → import into n8n → add your API keys → done.

---

## Templates

### 🎬 Content Creator Stack
**File:** `content-creator-stack.json`  
**Tools:** Notion → ElevenLabs → Google Drive  
**What it does:** Watches for new Notion pages. Sends the content to ElevenLabs for text-to-speech. Saves the audio file to Google Drive automatically.  
**Best for:** YouTubers, podcasters, and content creators who write in Notion and want audio versions of their content without manual steps.

**Env variables needed:**
```
NOTION_DATABASE_ID=your_notion_database_id
ELEVENLABS_API_KEY=your_elevenlabs_api_key
GOOGLE_DRIVE_FOLDER_ID=your_drive_folder_id
```

---

### 🎙️ Meeting Notes Stack
**File:** `meeting-notes-stack.json`  
**Tools:** Fathom → Claude → Notion  
**What it does:** Receives a Fathom webhook after each meeting. Sends the transcript to Claude for structured notes (decisions, action items, summary). Creates a new Notion page with the results.  
**Best for:** Teams who use Fathom for meeting recording and want structured notes in Notion without manual copy-paste.

**Env variables needed:**
```
ANTHROPIC_API_KEY=your_anthropic_api_key
NOTION_MEETINGS_DB=your_notion_database_id
```
**Setup:** In Fathom settings → Integrations → Webhooks, add your n8n webhook URL.

---

### 📈 Sales Stack
**File:** `sales-stack.json`  
**Tools:** Fireflies.ai → Claude → HubSpot  
**What it does:** Receives a Fireflies webhook after a sales call. Claude extracts pain points, next steps, blockers, and follow-up dates. Creates a note on the HubSpot contact record automatically.  
**Best for:** Sales teams using Fireflies for call recording who want CRM notes without manual data entry after every call.

**Env variables needed:**
```
ANTHROPIC_API_KEY=your_anthropic_api_key
HUBSPOT_PRIVATE_APP_TOKEN=your_hubspot_token
```
**Setup:** In Fireflies settings → Integrations → Webhooks, add your n8n webhook URL.

---

## How to import a template

1. Open your n8n instance
2. Click **+ New workflow**
3. Click the menu (⋯) → **Import from file**
4. Select the JSON template file
5. Add your credentials (Notion, ElevenLabs, Claude, etc.) in the credential nodes
6. Set your environment variables in n8n Settings → Variables
7. Activate the workflow

---

## Coming soon

- Research Stack — Perplexity → NotebookLM → Notion daily brief  
- Developer Stack — GitHub issue → Claude → Slack summary  
- Agency Stack — Brief input → Jasper → Grammarly → Google Doc  
- RAG Pipeline Starter — Unstructured.io → Pinecone → LangChain

---

## Contributing

Found a bug? Have a stack that works well? Open a PR or an issue.  
Templates are MIT licensed — use them however you want.

---

Built by [@dishts04](https://github.com/dishts04) alongside [Toolipedia](https://dishts04.github.io/Toolipedia) — the AI tools advisor that takes you from goal to working stack.
