# Portus SSH & SFTP for Windows — Privacy Policy / 隱私權政策

- Publisher / 發布者: Trina Shih
- Effective date / 生效日期: 2026-12-22 (UTC)
- Privacy and support / 隱私與支援聯絡方式: [Portus Support](https://github.com/Trina0224/portus/issues)

## English

### Scope

This policy explains how the Windows version of portus handles information. portus is a desktop SSH, SFTP and serial terminal with local PowerShell sessions, SSH tunnels, and optional integration with AI agent applications. It does not require a portus account.

### Information processed on your PC

portus processes connection details, terminal input and output, and files as needed to provide the features you use. It stores host names and addresses, user names, connection options, key-file paths, tunnel settings, appearance preferences and agent rules locally, normally in `%USERPROFILE%\.portus\data`. It also reads your SSH configuration and reads or updates known-host information under `%USERPROFILE%\.ssh`.

SSH passwords and private-key passphrases entered in portus are held in process memory for the associated connection's use and are not deliberately saved by portus to its settings files. SSH password authentication sends the password to the SSH host over the SSH connection. Private keys are read from the files you select, or used through the SSH agent you configure; portus does not upload private-key files to the publisher. Do not put secrets into saved host names, commands or other settings fields.

### Connections and file transfers

portus connects to the hosts, jump hosts and devices you configure. Those systems receive the authentication information and traffic needed for the connection. Commands run on a remote host and files transferred with SFTP are sent to or received from that host. SSH tunnels forward traffic to the destinations you or your applications select. Services reached through a tunnel apply their own data-handling practices; a tunnel does not change the privacy policy of the destination service.

Remote editing downloads a local working copy, normally under `%USERPROFILE%\.portus\edit`, and sends saved changes back to the host while remote editing is active. Your chosen editor can also access that copy. Other downloads are saved to the locations you choose.

### AI agent integrations

Agent integration is optional. The included `portus-mcp` and `portusctl` tools communicate with portus through a local named pipe restricted to the same Windows user. The control pipe itself is not a network service.

When you enable and configure an agent application, it can request terminal text, command output, connection information and file contents, and can request commands or file operations subject to portus's configured rules and confirmations. That application may send information it receives to an AI provider or another service under its own settings and privacy policy. A local MCP connection does not mean the connected agent processes everything locally. portus does not provide an AI model or an AI subscription.

At your request, Set Up Agents can add portus's MCP entry to supported applications' configuration files outside AppData, creating a backup where applicable. For applications whose settings are in AppData, including Claude Desktop and VS Code, the Store version provides instructions and a copyable configuration for you to add in the application's own settings. Claude Code can be configured using its own MCP command. These configuration files remain on your PC. Older portus settings may be copied to the new data directory on first launch, leaving the existing files intact. You can disable agent control in portus and remove the integration from the agent application's configuration. Stop can halt ongoing supported agent operations and block further operations on the affected tab; it cannot retract information already returned to an agent or undo completed commands or transfers.

### Logs and retention

Agent operations create a local audit log, normally `%USERPROFILE%\.portus\data\audit.jsonl`. It can include agent names, host names, command text, paths, decisions, timestamps and result summaries. Some argument fields with secret-like names are redacted, but portus does not guarantee removal of secrets embedded in commands or other text.

If you enable Log to file, terminal output is saved locally, normally in your Documents folder under `portus-logs`. Logs, downloaded files, remote-edit copies and configuration backups may contain personal or confidential information. These files are not automatically uploaded to the publisher. Copies in a folder managed by your backup or cloud-sync software may be copied by that software according to its settings.

Saved settings and files remain until removed or cleaned up; portus does not promise automatic expiration of all local data. Uninstalling may leave files outside the package's private storage. To remove data, first stop related sessions or editing, then remove the relevant settings, logs, working copies, downloads and configuration backups. Remove portus's entry from other applications if you no longer use the integration. This does not delete remote-host logs, remote tmux sessions, AI-provider records, backups or copies held by other services.

### Publisher, Microsoft and support

The current Windows app does not include publisher-operated analytics, advertising or automatic telemetry uploads. It does not send terminal sessions, connection lists or files to the publisher as part of normal operation, and the publisher does not sell that information. Microsoft Store handles acquisition and updates and may process information under [Microsoft's Privacy Statement](https://privacy.microsoft.com/privacystatement). GitHub, external links, editors and agent services have their own privacy practices.

If you contact support or submit a GitHub issue, the information you choose to provide is received through that service and used to investigate and respond. Public issues and attachments are publicly visible. Remove passwords, tokens, private keys, host addresses and confidential output before sharing diagnostics. For questions about this policy or information you supplied to the publisher, including access or deletion requests where applicable, use Portus Support above. If a request needs private details, first ask for a private contact method without posting those details publicly. The publisher cannot directly delete files stored only on your PC or records held by independent services.

### Changes

We will update this page and its effective date when this policy changes. Review the current policy when installing an update or enabling a new integration.

## 繁體中文

### 適用範圍

本政策說明 Windows 版 portus 如何處理資訊。portus 是桌面 SSH、SFTP 與序列埠終端機，也提供本機 PowerShell、SSH 通道及選用的 AI agent 整合。使用 portus 不需要建立 portus 帳號。

### 電腦上的資料

portus 會為了提供你使用的功能，處理連線資訊、終端輸入輸出與檔案。主機名稱與位址、使用者名稱、連線選項、金鑰檔案路徑、通道設定、外觀與 agent 規則通常存放在本機 `%USERPROFILE%\.portus\data`。程式也會讀取 `%USERPROFILE%\.ssh` 下的 SSH 設定，並讀取或更新已知主機資訊。

在 portus 輸入的 SSH 密碼與金鑰密語會保留在相關連線使用的程序記憶體中；portus 不會刻意把它們存入設定檔。使用 SSH 密碼驗證時，密碼會透過 SSH 連線傳給該主機。私鑰由你指定的檔案讀取，或透過你設定的 SSH agent 使用，不會由 portus 上傳給發布者。請勿把秘密資訊放入會儲存的主機名稱、指令或其他設定欄位。

### 連線、檔案傳輸與編輯

portus 會連到你設定的主機、跳板機或裝置，將驗證和連線所需資訊傳給對方。遠端指令與 SFTP 檔案會傳至相應主機；SSH 通道會轉送你或應用程式指定的流量。通道目的地服務仍依自己的方式處理資料，使用通道不會改變該服務的隱私權政策。

遠端編輯會下載本機工作副本，通常放在 `%USERPROFILE%\.portus\edit`，並在遠端編輯啟用期間將儲存的變更傳回主機。你選擇的編輯器也能存取該副本。其他下載檔案會存到你選擇的位置。

### AI agent 整合

agent 整合是選用功能。隨附的 `portus-mcp` 與 `portusctl` 透過限制為同一 Windows 使用者的本機 named pipe 與 portus 溝通；控制通道本身不是網路服務。

當你啟用並設定 agent 應用程式後，該程式可要求取得終端文字、指令輸出、連線資訊與檔案內容，也能依 portus 設定的規則及確認流程要求執行指令或檔案操作。它可能依自己的設定與政策，將取得的資料傳給 AI 供應商或其他服務。本機 MCP 連線不代表 agent 的所有處理都在本機完成。portus 本身不提供 AI 模型或 AI 訂閱。

依你要求執行 Set Up Agents 時，portus 可在支援的應用程式位於 AppData 以外的設定檔加入自己的 MCP 項目，並在適用時建立備份。對於設定存於 AppData 的程式（包括 Claude Desktop 與 VS Code），Store 版會提供操作步驟及可複製的設定，讓你在該程式自己的設定介面加入。Claude Code 可使用其本身的 MCP 指令設定。這些設定檔均存放在本機。首次啟動新版時，舊版 portus 設定可能會複製至新資料夾，原本檔案會保留。你可以停用 portus 的 agent 控制，並從 agent 應用程式移除整合設定。Stop 可以停止支援中且進行中的 agent 操作，並阻止受影響分頁接受後續操作；它不能收回已傳給 agent 的資料，也不能復原已完成的指令或傳輸。

### 記錄與保存

agent 操作會產生本機稽核紀錄，通常為 `%USERPROFILE%\.portus\data\audit.jsonl`，可能包含 agent 名稱、主機名稱、指令、路徑、允許或拒絕決定、時間與結果摘要。部分名稱看起來像秘密資訊的參數欄位會被遮蔽，但不能保證移除指令或其他文字中夾帶的秘密。

啟用 Log to file 後，終端輸出會存成本機記錄檔，預設位於「文件」資料夾的 `portus-logs`。記錄、下載檔案、遠端編輯副本和設定備份可能包含個人或機密資訊，不會自動上傳給發布者。如果所在資料夾由備份或雲端同步軟體管理，該軟體可能依其設定複製檔案。

已儲存資料會保留到被移除或清理；portus 不保證所有本機資料都會自動到期刪除。解除安裝可能留下套件私人儲存區之外的檔案。要移除資料，請先停止相關連線或編輯，再移除設定、記錄、工作副本、下載和設定備份；不再使用整合時，也請從其他應用程式移除 portus 項目。這不會刪除遠端主機紀錄、遠端 tmux 工作階段、AI 供應商紀錄、備份或其他服務持有的副本。

### 發布者、Microsoft 與支援

目前 Windows 版未內建由發布者營運的分析、廣告或自動遙測上傳功能。正常使用時，不會將終端內容、主機清單或檔案傳給發布者，發布者也不販售這些資訊。Microsoft Store 負責取得與更新，可能依 [Microsoft 隱私權聲明](https://privacy.microsoft.com/privacystatement) 處理資料。GitHub、外部連結、編輯器與 agent 服務各有自己的資料處理方式。

如果你聯絡支援或提交 GitHub issue，你主動提供的資訊會透過該服務接收，用於調查和回覆。公開 issue 與附件任何人都能看見；請先移除密碼、token、私鑰、主機位址與機密輸出。政策問題或你提供給發布者的資料相關請求，包括適用的存取或刪除請求，請使用上方 Portus Support。如需提供私人資料，請先詢問私下聯絡方式，不要把內容貼在公開 issue。發布者無法直接刪除僅存在你電腦上的檔案，或由獨立服務持有的紀錄。

### 政策更新

政策變更時，我們會更新本頁與生效日期。安裝更新或啟用新整合時，請查看當時的政策。
