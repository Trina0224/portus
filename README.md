# portus

*portus (Latin): a harbor. Every connection comes home.*

[English](#english) · [日本語](#日本語) · [繁體中文](#繁體中文)

## English

A native SSH, SFTP and serial terminal for the Mac, built so people and AI agents can share one screen: in the open, with a hand on the Stop button.

**Free to use, at home or at work. Selling it, charging for it or building it into a product needs permission. See [LICENSE](LICENSE).**

### Download

Get `portus-<version>.dmg` from [Releases](https://github.com/Trina0224/portus/releases).
Needs macOS 14 (Sonoma) or later, on Apple silicon or Intel. The current installer is signed with Apple Developer ID and notarized by Apple.

### Install

1. Open the DMG and drag **portus** onto **Applications**.
2. Open portus from Applications or Launchpad.
3. If macOS asks to let portus find devices on your local network, choose **Allow**.

### What it does

- Tabs for SSH hosts, this Mac's shell and serial consoles
- Files panel (SFTP): drag in and out, double-click to edit, saves go back to the host
- Keep session alive: sessions survive a dropped network (needs tmux on the host)
- Select to copy, right-click to paste, ⌘F to search, type in several tabs at once
- Logs, colors, text size, transparency, background pictures
- AI agents through MCP, with rules, confirmations and a Stop button

### Privacy

No account, no cloud, no telemetry, no automatic updates. Your keys and passwords stay on your Mac.

### Feedback

This is a beta. Report problems in [Issues](https://github.com/Trina0224/portus/issues), with what happened and a screenshot.

## 日本語

macOS ネイティブの SSH・SFTP・シリアル端末です。ChatGPT や Claude などの AI エージェントと同じ画面で作業し、操作の一つひとつを確認しながら、いつでも Stop ボタンで停止できます。

**個人利用・業務利用ともに無料です。販売、有償提供、製品への組み込みには許可が必要です。詳細は [LICENSE](LICENSE) をご覧ください。**

### ダウンロード

[Releases](https://github.com/Trina0224/portus/releases) から `portus-<version>.dmg` をダウンロードしてください。macOS 14（Sonoma）以降、Apple Silicon および Intel Mac に対応しています。現在のインストーラは Apple Developer ID で署名され、Apple の公証（Notarization）を受けています。

### インストール

1. DMG を開き、**portus** を **Applications**（アプリケーション）フォルダにドラッグします。
2. 「アプリケーション」または Launchpad から portus を起動します。
3. macOS がローカルネットワーク上のデバイスの検出を許可するか尋ねた場合は、**許可** を選びます。

### 主な機能

- SSH ホスト、Mac のローカルシェル、シリアルコンソールのマルチタブ
- SFTP ファイルパネル：ドラッグ＆ドロップで転送、ダブルクリックで編集、保存時に接続先へ自動アップロード
- セッション維持：ネットワーク切断後もセッションを保持（接続先に tmux が必要）
- 選択範囲の自動コピー、右クリックで貼り付け、⌘F 検索、複数タブへの同時入力
- ログ、配色、文字サイズ、透明度、背景画像
- MCP による AI エージェントの操作、操作ルール、確認ダイアログ、Stop ボタン

### プライバシー

アカウント登録、クラウドサービス、テレメトリ、自動更新はありません。鍵とパスワードは Mac 内に保存されます。

### フィードバック

ベータ版です。不具合を見つけた場合は、発生した状況とスクリーンショットを添えて [Issues](https://github.com/Trina0224/portus/issues) に報告してください。

## 繁體中文

Mac 上的 SSH、SFTP、序列埠終端機。AI agent（ChatGPT、Claude…）可以在妳看得到的視窗裡幫忙操作，每一步都看得到，隨時可以按 Stop。

**免費使用，在家或上班都可以。未經同意不得販賣、收費或包進產品。詳見 [LICENSE](LICENSE)。**

### 下載

到 [Releases](https://github.com/Trina0224/portus/releases) 下載 `portus-<版本>.dmg`。需要 macOS 14 以上，Apple 晶片和 Intel 都可以。目前的安裝檔已通過 Apple Developer ID 簽署及公證。

### 安裝

1. 打開 DMG，把 **portus** 拖到 **Applications**（應用程式）。
2. 從「應用程式」或 Launchpad 打開 portus。
3. macOS 問「允許 portus 尋找區域網路上的裝置」時，選 **允許**。

### 功能

- 多分頁：SSH、本機 shell、序列埠
- 檔案面板（SFTP）：拖放上傳下載、雙擊直接編輯、存檔自動傳回
- 斷線不斷（主機要有 tmux）
- 選取即複製、右鍵貼上、⌘F 搜尋、一次打給多個分頁
- 記錄檔、配色、字體大小、透明度、背景圖
- AI agent 透過 MCP 操作，有規則、確認視窗和 Stop

### 隱私

不用帳號、不連雲端、不收集資料、不會自己更新。金鑰和密碼只留在妳的 Mac。

### 回饋

這是 Beta。遇到問題請到 [Issues](https://github.com/Trina0224/portus/issues) 回報，附上發生什麼事和截圖。
