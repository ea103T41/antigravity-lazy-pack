---
name: antigravity-obsidian
description: 在 AntiGravity 連接 Obsidian MCP。說「連接 Obsidian」「設定 Obsidian」時載入。
---

# 連接 Obsidian（AntiGravity 版）

## 步驟

### 1. 找到 vault
請先確認 Obsidian vault 的實體路徑。常見位置：
- **Windows**: `C:\Users\<你>\Documents\<vault 名稱>`
- **macOS**: `/Users/<你>/Documents/<vault 名稱>`

### 2. 安裝 MCPVault
在終端機中執行安裝（Windows 使用 PowerShell / CMD，macOS 使用 Terminal）：
- **Windows**:
  ```powershell
  npm.cmd install -g @bitbonsai/mcpvault
  where.exe mcpvault
  ```
- **macOS**:
  ```bash
  npm install -g @bitbonsai/mcpvault
  which mcpvault
  ```

### 3. 註冊 Obsidian MCP
請依 AntiGravity 實際 MCP 設定方式加入設定檔：
- **Windows**:
  ```json
  "obsidian": {
    "type": "local",
    "command": [
      "C:\\Users\\<你>\\AppData\\Roaming\\npm\\mcpvault.cmd",
      "C:\\Users\\<你>\\Documents\\<vault 名稱>"
    ],
    "enabled": true
  }
  ```
- **macOS**:
  ```json
  "obsidian": {
    "type": "local",
    "command": [
      "mcpvault",
      "/Users/<你>/Documents/<vault 名稱>"
    ],
    "enabled": true
  }
  ```

如果使用 command / args 分開的格式：
- **macOS 範例**:
  ```json
  {
    "command": "mcpvault",
    "args": ["/Users/<你>/Documents/<vault 名稱>"]
  }
  ```

### 4. 驗證
重新啟動 AntiGravity，先測試讀取 vault 根目錄，並測試建立與讀回一篇測試筆記。

⚠️ 安全提醒：請勿將你的實體 vault 路徑或任何敏感筆記內容 commit 到公開儲存庫中。
