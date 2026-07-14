# Anti-Gravity 懶人包 #09：服務連接設定

> 版本：v1.0
> 更新日期：2026-07-14
> 語系偏好：繁體中文（Taiwan）

這份懶人包的目標，是讓 Anti-Gravity 使用者能安全連接 GitHub 與 Notion。

本文件只放可公開教學的設定流程，不放任何個人研究報告、帳號 token 或測試專案。

---

## 先備條件

- [ ] 已安裝 Anti-Gravity 或可使用 MCP 的 AI 編碼助理
- [ ] 已安裝 Git
- [ ] 已安裝 GitHub CLI（`gh`）
- [ ] 已安裝 Node.js / npm
- [ ] 有 GitHub 帳號
- [ ] 有 Notion 帳號並已建立 Integration

環境快速檢查：

```bash
git --version
gh --version
node --version
npm --version
```

---

## 一、連接 GitHub

### 登入 GitHub CLI

```powershell
gh auth status
gh auth login --web --git-protocol https
gh auth status
```

若登入流程卡住，請在可互動的 PowerShell 視窗完成瀏覽器授權，再回來驗證。

### 設定 Git 使用者

```powershell
git config --global user.name "你的名字"
git config --global user.email "your-email@example.com"
```

若不想公開個人信箱，可使用 GitHub no-reply email。

### 安全規則

- GitHub 與 GitHub Copilot 是不同服務；本流程只需要 GitHub 帳號、Git、GitHub CLI。
- 不把 GitHub token 寫進 Markdown、AGENTS、ANTIGRAVITY 或 repo。
- commit 前先檢查 diff，不要無差別提交。

---

## 二、連接 Notion

### 1. 建立 Notion 整合 (Integration)

1. 前往 [Notion Integrations](https://www.notion.so/my-integrations)。
2. 點擊 **Create new integration**。
3. 填寫名稱，選擇您的工作區 (Workspace)，並點擊 Submit。
4. 複製產生的 **Internal Integration Secret** (金鑰通常以 `secret_` 或 `ntn_` 開頭)。

### 2. 授權頁面與資料庫

為了讓 AI 有權限存取您的 Notion 資料，請至 Notion 網頁或 App：
1. 點擊您想讓 AI 存取的頁面或資料庫右上角的 **...** 按鈕或 **Share** 按鈕。
2. 選擇 **Add connections** (新增連線) 或搜尋您的整合名稱，並將其加入。

### 3. 註冊 Notion MCP

將以下設定寫入您的 AntiGravity MCP 設定檔中 (全域路徑 `~/.gemini/antigravity/mcp_config.json` 或專案路徑 `.agents/mcp_config.json`)：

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

完成後點選 Agent 面板上方的 **Refresh**，或者重啟環境。然後嘗試讓 AI 搜尋或讀取您的 Notion 頁面以確認連線成功。

---

## 完成回報格式

```markdown
## Anti-Gravity 懶人包設定完成

- GitHub：已登入 / 待登入 / 失敗
- Notion：已連接 / 待設定 / 失敗
- 下一步：
```

---

## 常見問題

| 問題 | 解法 |
|---|---|
| GitHub CLI 未登入 | `gh auth login --web --git-protocol https` |
| PowerShell 擋 `npm.ps1` / `npx.ps1` | 改用 `npm.cmd` / `npx.cmd` |
| Notion 讀寫失敗 | 請檢查是否已將該 Notion 頁面或資料庫 Share/Add connection 給建立的 Integration |

---

## 更新紀錄

| 日期 | 版本 | 更新內容 |
|---|---|---|
| 2026-07-14 | v1.0 | 初版 |
