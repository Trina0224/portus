# portus

*portus (Latin): a harbor. Every connection comes home.*

A native SSH, SFTP and serial terminal for the Mac, built so people and AI
agents can share one screen: in the open, with a hand on the Stop button.

Mac 上的 SSH、SFTP、序列埠終端機。AI agent（ChatGPT、Claude…）可以在妳看得到的
視窗裡幫忙操作，每一步都看得到，隨時可以按 Stop。

**Free to use, at home or at work. Selling it, charging for it or building it into a product needs permission. See [LICENSE](LICENSE).**
**免費使用，在家或上班都可以。未經同意不得販賣、收費或包進產品。詳見 [LICENSE](LICENSE)。**

## Download · 下載

Get `portus-<version>.dmg` from [Releases](../../releases).
Needs macOS 14 (Sonoma) or later, on Apple silicon or Intel.

到 [Releases](../../releases) 下載 `portus-<版本>.dmg`。需要 macOS 14 以上，Apple 晶片和 Intel 都可以。

## Install · 安裝

1. Open the DMG and drag **portus** onto **Applications**.
2. Open portus from Applications or Launchpad.
3. If macOS asks to let portus find devices on your local network, choose **Allow**.

1. 打開 DMG，把 **portus** 拖到 **Applications**（應用程式）。
2. 從「應用程式」或 Launchpad 打開 portus。
3. macOS 問「允許 portus 尋找區域網路上的裝置」時，選 **允許**。

## What it does · 功能

- Tabs for SSH hosts, this Mac's shell and serial consoles · 多分頁：SSH、本機 shell、序列埠
- Files panel (SFTP): drag in and out, double-click to edit, saves go back to the host · 檔案面板：拖放上傳下載，雙擊直接編輯
- Keep session alive: sessions survive a dropped network (needs tmux on the host) · 斷線不斷（主機要有 tmux）
- Select to copy, right-click to paste, ⌘F to search, type in several tabs at once · 選取即複製、右鍵貼上、⌘F 搜尋、一次打給多個分頁
- Logs, colors, text size, transparency, background pictures · 記錄檔、配色、字體大小、透明度、背景圖
- AI agents through MCP, with rules, confirmations and a Stop button · AI agent 透過 MCP 操作，有規則、確認視窗和 Stop

## Privacy · 隱私

No account, no cloud, no telemetry, no automatic updates. Your keys and passwords stay on your Mac.

不用帳號、不連雲端、不收集資料、不會自己更新。金鑰和密碼只留在妳的 Mac。

## Feedback · 回饋

This is a beta. Report problems in [Issues](../../issues), with what happened and a screenshot.

這是 beta。遇到問題請到 [Issues](../../issues) 回報，附上發生什麼事和截圖。
