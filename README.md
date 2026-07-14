# Anti-Gravity 懶人包

這個 repo 只放 Anti-Gravity 使用者可公開套用的懶人包文件，不放個人研究產物、生成圖片、測試專案或任何帳號資料。

## 目前檔案

- `09-AntiGravity專屬懶人包.md`：主懶人包，整理 GitHub、Notion 與 Obsidian 連接流程及專屬 Skill。
- `.gitignore`：排除本機設定、生成圖片、測試 app、API key 與暫存資料。

## 使用方式

### 方式一：直接叫 AI 幫你裝（最簡單）

把這行貼給你的 AI agent：

```
這是 AntiGravity 懶人包 https://github.com/ea103T41/antigravity-lazy-pack
請讀取 repo 內容，列出所有可用的懶人包，問我要裝哪些。
```

AI 會自動讀取 `SKILL.md`（安裝入口），列出可用的技能，問你要裝哪些，然後自動安裝。

### 方式二：手動開啟 MD 檔

1. 開啟 `09-AntiGravity專屬懶人包.md`
2. 把文件內容交給 Anti-Gravity 或 AI 編碼助理
3. 依序完成環境檢查、GitHub 登入、Notion MCP 設定與 Obsidian MCP 設定

## 安全原則

- 不把 API key 或 GitHub token 寫進 Markdown 或 GitHub。
- 提交前先檢查 diff，只提交本次相關檔案，不使用無差別 `git add .`。

