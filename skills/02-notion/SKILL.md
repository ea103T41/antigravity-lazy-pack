---
name: antigravity-notion
description: 在 AntiGravity 連接 Notion MCP。說「連接 Notion」「設定 Notion」時載入。
---

# 連接 Notion（AntiGravity 版）

## 步驟

### 1. 建立 Notion 整合 (Integration)
1. 前往 [Notion Integrations](https://www.notion.so/my-integrations)。
2. 點擊 **Create new integration**。
3. 填寫名稱，選擇您的工作區 (Workspace)，並點擊 Submit。
4. 複製產生的 **Internal Integration Secret** (金鑰通常以 `secret_` 或 `ntn_` 開頭)。

### 2. 授權頁面與資料庫
為了讓 AI 有權限存取您的 Notion 資料：
1. 開啟您的 Notion，找到您希望 AI 存取的頁面或資料庫。
2. 點擊右上角的 **...** 按鈕或 **Share** 按鈕。
3. 選擇 **Add connections** (新增連線) 或在 Share 列表中尋找您剛才建立的整合名稱，並將其加入。

### 3. 註冊 Notion MCP
將設定寫入您的 AntiGravity MCP 設定檔中 (通常位於全域路徑 `~/.gemini/antigravity/mcp_config.json` 或專案路徑 `.agents/mcp_config.json`)：

```json
{
  "mcpServers": {
    "notion": {
      "command": "npx",
      "args": [
        "-y",
        "@notionhq/notion-mcp-server"
      ],
      "env": {
        "NOTION_TOKEN": "您的_NOTION_INTEGRATION_SECRET"
      }
    }
  }
}
```

### 4. 驗證
1. 重新啟動 AntiGravity，或在 Agent 面板上點選 **Refresh** 重新整理 MCP 伺服器列表。
2. 嘗試發送指令給 AI (例如：「搜尋 Notion 上面的文章」或「讀取 Notion 的特定頁面」) 測試連線是否成功。

⚠️ 安全提醒：**請勿**將包含您真實 `NOTION_TOKEN` 的設定檔或任何敏感 Notion 頁面內容 commit 到公開的 Git 儲存庫中。
