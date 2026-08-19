<h1 align="center">NotebookLM</h1>

<p align="center">
  <a href="./README.md"><b>English</b></a> |
  <a href="./README.zh.md">繁體中文</a>
</p>

<p align="center">
  <a href="https://github.com/joneshong-skills/notebookllm/stargazers"><img src="https://img.shields.io/github/stars/joneshong-skills/notebookllm?style=flat-square" alt="GitHub Stars"></a>
  <a href="https://github.com/joneshong-skills/notebookllm/blob/main/LICENSE"><img src="https://img.shields.io/github/license/joneshong-skills/notebookllm?style=flat-square" alt="License"></a>
  <img src="https://img.shields.io/badge/version-1.2.0-blue?style=flat-square" alt="Version">
</p>

<p align="center">
  Automate Google NotebookLM via Playwright CLI -- upload sources, query via RAG chat, and generate Studio content (audio, slides, infographics, and more).
</p>

---

## Features

- **Source Management** -- add URLs, YouTube videos, text, and files (PDF, Markdown, audio) as notebook sources
- **RAG Chat** -- query your uploaded sources with natural language; all responses grounded in your data, not the open web
- **Studio Content Generation** -- generate audio overviews, video summaries, mind maps, reports, flashcards, quizzes, infographics, slide decks, and data tables
- **Content Download** -- extract generated infographics and slides via cookie-authenticated HTTP download
- **Browser Automation** -- fully automated via Playwright CLI with profile cloning for safe concurrent sessions
- **Self-Learning** -- records UI pattern changes and workarounds to a learnings file for continuous improvement

## Usage

### Trigger Phrases

> "use NotebookLM", "upload to NotebookLM", "add source to notebook", "generate audio overview", "create a notebook", "ask NotebookLM", "download infographic"

### Examples

```bash
# Session setup (required before any browser command)
eval "$(~/.claude/scripts/pw_session.py init)"

# Open NotebookLM homepage
npx @playwright/cli -s=${SID}-nblm open --headed --profile "$PW_PROFILE" "https://notebooklm.google.com/"

# Take a snapshot to inspect page state
npx @playwright/cli -s=${SID}-nblm snapshot

# Click an element by reference
npx @playwright/cli -s=${SID}-nblm click <ref>

# Fill a text field
npx @playwright/cli -s=${SID}-nblm fill <ref> "https://example.com"
```

## Workflow

```
CHECK_MEMORY --> CLASSIFY_ACTION --> ENSURE_NOTEBOOK_OPEN --> EXECUTE_FLOW --> VERIFY --> RECORD_LEARNINGS
```

1. **Check Memory** -- load accumulated learnings from previous sessions
2. **Classify Action** -- determine flow: create (A), open (B), add URL (C), add text (D), add file (E), chat (F), generate (G), or download (H)
3. **Ensure Notebook Open** -- verify a notebook is active before source/chat/studio operations
4. **Execute Flow** -- run the appropriate automation sequence via Playwright CLI
5. **Verify** -- snapshot to confirm success
6. **Record Learnings** -- persist any new UI patterns or workarounds

### Studio Content Types

| Type | Button (zh-TW) | Customizable |
|------|----------------|-------------|
| Audio Overview | 語音摘要 | Yes |
| Video Overview | 影片摘要 | Yes |
| Mind Map | 心智圖 | No |
| Report | 報告 | No |
| Flashcards | 學習卡 | Yes |
| Quiz | 測驗 | Yes |
| Infographic | 資訊圖表 | Yes |
| Slide Deck | 簡報 | Yes |
| Data Table | 資料表 | Yes |

## Integration

| Skill / Tool | Relationship |
|--------------|-------------|
| **smart-search** | Web research before uploading findings to NotebookLM as sources |
| **content-writer** | Generate written content from NotebookLM RAG responses |
| **stt** | Transcribe audio before uploading text to NotebookLM |

## Installation

1. Install Playwright CLI:
   ```bash
   npm install -g @playwright/cli
   ```
2. Set up the master browser profile at `~/.playwright-profiles/master` with Google authentication
3. Place `SKILL.md` in `~/.claude/skills/notebookllm/`

## License

[MIT](https://opensource.org/licenses/MIT)
