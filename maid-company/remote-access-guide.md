# 外出用手機控制家裡電腦的 Claude Code CLI
> 目標：人在外面，用手機連回 Windows 電腦，操作那個本機 `claude` session

---

## ⚠️ 先搞懂一個關鍵觀念（不然會白忙）

**手機上的 Claude App / claude.ai 網頁版，不能控制你家裡的電腦。**

它跟雲端 session 一樣，是在 Anthropic 的伺服器上另外開一個沙箱：
- ✅ 碰得到 GitHub repo
- ❌ 碰不到你電腦裡的本機檔案、本機 CLI session

所以「外出控制家裡電腦的 Claude Code」= **遠端連線回自己的電腦**，
在電腦的終端機裡跑 `claude`，手機只是當遠端鍵盤 / 螢幕。

---

## 方案 A：SSH + Tailscale（推薦，穩定、安全、省流量）

手機打指令進電腦，像坐在電腦前打字一樣。

### 需要的東西

| 元件 | 裝在哪 | 作用 |
|------|--------|------|
| Tailscale | 電腦 + 手機 | 建立加密私人網路，免開路由器埠、免固定 IP |
| OpenSSH Server | Windows | 讓手機能連進來下指令 |
| Termius（或 Blink） | 手機 | SSH 客戶端 |

### 步驟

**1. 電腦端：開啟 SSH 伺服器**

Windows 設定 → 系統 → 選用功能 → 新增功能 → 搜尋並安裝 **OpenSSH 伺服器**。
安裝後開 PowerShell（系統管理員）執行：

```powershell
Start-Service sshd
Set-Service -Name sshd -StartupType Automatic
```

**2. 兩邊都裝 Tailscale**

- 到 https://tailscale.com 下載，電腦和手機都裝
- **用同一個帳號登入**（Google/Microsoft 皆可）
- 登入後，電腦會得到一個固定內網 IP，長得像 `100.x.x.x`
  （在 Tailscale 視窗或手機 App 裡看得到）

**3. 手機端：用 Termius 連進去**

- App Store / Play Store 裝 **Termius**
- 新增主機（New Host）：
  - Address：電腦的 Tailscale IP（`100.x.x.x`）
  - Username：你的 Windows 使用者名稱
  - Password：Windows 登入密碼
- 連上後，就是你電腦的終端機。輸入：

```bash
claude
```

即可操作。

---

## 讓 session 斷線也不會死（重要）

本機 CLI 一斷線就停，外出網路不穩會很痛苦。
解法：讓 `claude` 跑在一個「掛得住」的終端裡。

### 最推薦：WSL + tmux

1. 電腦裝 **WSL（Ubuntu）**：PowerShell（系統管理員）執行 `wsl --install`，重開機
2. 進 WSL 裝 tmux：`sudo apt update && sudo apt install tmux`
3. 開一個持久 session：

```bash
tmux new -s x587      # 建立名為 x587 的 session
claude                # 在裡面跑 claude
# 要離開時按 Ctrl+b 再按 d（detach，session 繼續在背景跑）
```

4. 手機重連後，回到原本畫面：

```bash
tmux attach -t x587
```

→ 斷線、換網路、關手機都不影響，session 一直活著。

---

## 方案 B：遠端桌面（無腦、快，10 分鐘搞定）

不想碰指令，只想手機看到電腦畫面直接點。

| 工具 | 特點 |
|------|------|
| **Chrome Remote Desktop** | 免費、最簡單，用 Google 帳號串接 |
| **RustDesk** | 開源、免費、可自架 |
| **Parsec** | 低延遲，適合畫面流暢需求 |

以 Chrome Remote Desktop 為例：
1. 電腦：Chrome 開 https://remotedesktop.google.com/access → 設定遠端存取 → 設一組 PIN
2. 手機：裝「Chrome 遠端桌面」App，登入同一個 Google 帳號
3. 手機點選你的電腦 → 輸入 PIN → 看到 Windows 桌面，直接遙控那個 CLI 視窗

**缺點**：吃流量、要整個桌面串流。但設定最無腦。

---

## 怎麼選？

| 你的情況 | 選 |
|----------|-----|
| 想穩定、省流量、專業，願意花 30 分鐘設定一次 | **方案 A（SSH + Tailscale）** |
| 只想快點能用，不在乎流量 | **方案 B（Chrome Remote Desktop）** |
| 想外出斷線也不中斷 session | 方案 A + **WSL + tmux** |

---

## 安全提醒

- **一定用 Tailscale 或 VPN**，不要把 Windows SSH（22 埠）直接對外網開放 → 會被掃描攻擊
- SSH 建議改用 **金鑰登入**取代密碼（Termius 可產生金鑰）
- 遠端桌面務必設**強 PIN / 密碼**
- 不用時把 Tailscale / 遠端桌面關掉

---
> 撰寫：女僕AI公司技術文件 · 給主人 LEON 的外出遠端操作指南
