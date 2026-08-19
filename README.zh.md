<h1 align="center">NotebookLM</h1>

<p align="center">
  <a href="./README.md">English</a> |
  <a href="./README.zh.md"><b>繁體中文</b></a>
</p>

<p align="center">
  <a href="https://github.com/joneshong-skills/notebookllm/stargazers"><img src="https://img.shields.io/github/stars/joneshong-skills/notebookllm?style=flat-square" alt="GitHub Stars"></a>
  <a href="https://github.com/joneshong-skills/notebookllm/blob/main/LICENSE"><img src="https://img.shields.io/github/license/joneshong-skills/notebookllm?style=flat-square" alt="License"></a>
  <img src="https://img.shields.io/badge/version-1.2.0-blue?style=flat-square" alt="Version">
</p>

<p align="center">
  透過 Playwright CLI 自動化操作 Google NotebookLM -- 上傳來源、RAG 問答聊天，以及產生 Studio 內容（語音、簡報、資訊圖表等）。
</p>

---

## 功能特色

- **來源管理** -- 將網址、YouTube 影片、文字與檔案（PDF、Markdown、音訊）加入為筆記本來源
- **RAG 問答** -- 以自然語言查詢已上傳的來源；所有回應皆以你的資料為依據，不搜尋開放網路
- **Studio 內容產生** -- 產生語音摘要、影片摘要、心智圖、報告、學習卡、測驗、資訊圖表、簡報與資料表
- **內容下載** -- 透過 Cookie 認證的 HTTP 下載擷取已產生的資訊圖表與簡報
- **瀏覽器自動化** -- 透過 Playwright CLI 全自動操作，Profile 複製機制確保並行對話安全
- **自我學習** -- 將 UI 模式變化與解決方案記錄至 learnings 檔案，持續改進

## 使用方式

### 觸發語句

> 「用 NotebookLM」、「上傳到 NotebookLM」、「新增來源到筆記本」、「產生語音摘要」、「建立筆記本」、「問 NotebookLM」、「下載資訊圖表」

### 範例

```bash
# 對話設定（任何瀏覽器指令前必須執行）
eval "$(~/.claude/scripts/pw_session.py init)"

# 開啟 NotebookLM 首頁
npx @playwright/cli -s=${SID}-nblm open --headed --profile "$PW_PROFILE" "https://notebooklm.google.com/"

# 擷取快照以檢查頁面狀態
npx @playwright/cli -s=${SID}-nblm snapshot

# 透過參考值點擊元素
npx @playwright/cli -s=${SID}-nblm click <ref>

# 填入文字欄位
npx @playwright/cli -s=${SID}-nblm fill <ref> "https://example.com"
```

## 工作流程

```
CHECK_MEMORY --> CLASSIFY_ACTION --> ENSURE_NOTEBOOK_OPEN --> EXECUTE_FLOW --> VERIFY --> RECORD_LEARNINGS
```

1. **檢查記憶** -- 載入前次對話累積的學習紀錄
2. **分類動作** -- 判定流程：建立（A）、開啟（B）、新增網址（C）、新增文字（D）、新增檔案（E）、聊天（F）、產生（G）、或下載（H）
3. **確保筆記本已開啟** -- 在來源/聊天/Studio 操作前確認筆記本為活躍狀態
4. **執行流程** -- 透過 Playwright CLI 執行對應的自動化序列
5. **驗證結果** -- 擷取快照確認操作成功
6. **記錄學習** -- 持久化任何新發現的 UI 模式或解決方案

### Studio 內容類型

| 類型 | 按鈕（繁體中文） | 可自訂 |
|------|-----------------|--------|
| 語音摘要 | 語音摘要 | 是 |
| 影片摘要 | 影片摘要 | 是 |
| 心智圖 | 心智圖 | 否 |
| 報告 | 報告 | 否 |
| 學習卡 | 學習卡 | 是 |
| 測驗 | 測驗 | 是 |
| 資訊圖表 | 資訊圖表 | 是 |
| 簡報 | 簡報 | 是 |
| 資料表 | 資料表 | 是 |

## 整合

| 技能 / 工具 | 關係 |
|-------------|------|
| **smart-search** | 先進行網路研究，再將研究成果上傳至 NotebookLM 作為來源 |
| **content-writer** | 從 NotebookLM RAG 回應產生書面內容 |
| **stt** | 先轉錄音訊，再將文字上傳至 NotebookLM |

## 安裝

1. 安裝 Playwright CLI：
   ```bash
   npm install -g @playwright/cli
   ```
2. 在 `~/.playwright-profiles/master` 設定帶有 Google 認證的主瀏覽器 Profile
3. 將 `SKILL.md` 放置於 `~/.claude/skills/notebookllm/`

## 授權

[MIT](https://opensource.org/licenses/MIT)
