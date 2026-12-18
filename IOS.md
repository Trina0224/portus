# Portus for iPhone and iPad — Support and Privacy

**Portus SSH & SFTP** · Trina Shih · Last updated December 18, 2026

[English](#english) · [日本語](#日本語) · [繁體中文](#繁體中文)

## English

Portus is an SSH terminal and SFTP client for iPhone and iPad. Connect to an SSH server you have permission to access, using its host address and your own credentials.

### Support

- Add an SSH host with **New Host**, enter the hostname, username and port, and confirm its host-key fingerprint when you first connect.
- Open the Files panel to browse and transfer files. Downloaded files are available in the Files app under Portus.
- If you need help, report an issue or request a feature in [Portus Support](https://github.com/Trina0224/portus/issues). Do not include your SSH password, private key, sensitive terminal output or confidential file contents in a public issue.

### Privacy policy

Portus does not require a Portus account and does not collect data on behalf of the developer. It includes no advertising, analytics or tracking service.

- **Device storage:** Host settings and preferences are stored on your device. Passwords you choose to save and the device-generated SSH private key are stored in the device's Keychain. Downloaded files are stored locally.
- **Connections:** Portus connects directly to the SSH servers you configure. The server receives the authentication information, terminal input and files required for the operations you initiate. Your server operator's own privacy and logging practices apply.
- **Sharing:** You decide if and when to share a downloaded file or public SSH key. Portus does not transmit your SSH private key to a Portus server.
- **Data management:** You can remove a saved password through the host editor or by deleting its corresponding host. You can replace the SSH key through Settings and remove independently saved files using the Files app.
- **Third parties:** The app uses open-source networking and terminal libraries, including SwiftNIO SSH and SwiftTerm. It does not use them to provide a Portus cloud service or to track users.
- **Questions and updates:** For privacy or support questions, use [Portus Support](https://github.com/Trina0224/portus/issues). Changes to this policy will be reflected on this page.

## 日本語

PortusはiPhoneとiPad向けのSSHターミナル・SFTPクライアントです。アクセス権限のあるSSHサーバーに、接続先とご自身の認証情報を使って接続できます。

### サポート

- **New Host**から接続先のホスト名、ユーザー名、ポートを登録し、初回接続時にホスト鍵のフィンガープリントを確認してください。
- ファイルパネルからリモートファイルを閲覧・転送できます。ダウンロードしたファイルは「ファイル」アプリ内のPortusフォルダで確認できます。
- ご質問や不具合、機能のご要望は[Portusサポート](https://github.com/Trina0224/portus/issues)へお寄せください。公開Issueにパスワード、秘密鍵、機密性のあるターミナル出力やファイル内容を記載しないでください。

### プライバシーポリシー

Portus専用のアカウント登録は不要です。開発者はアプリを通じて利用者のデータを収集しておらず、広告、分析、トラッキングサービスも使用していません。

- **端末内の保存:** ホスト設定や環境設定は端末に保存されます。保存を選択したパスワードと端末で生成したSSH秘密鍵は、端末のKeychainに保存されます。ダウンロードしたファイルも端末内に保存されます。
- **通信:** 設定したSSHサーバーへ直接接続します。認証情報、ターミナル入力、ファイルはユーザーが実行する操作に必要な範囲で接続先に送信されます。接続先サーバーのプライバシーやログの取り扱いは、その運営者の方針に従います。
- **共有:** ダウンロードしたファイルやSSH公開鍵を共有するかどうかはユーザーが選択します。SSH秘密鍵がPortusのサーバーへ送信されることはありません。
- **データ管理:** ホスト編集画面、またはホストの削除によって保存済みパスワードを削除できます。SettingsからSSH鍵を作り直すこともでき、保存したファイルは「ファイル」アプリから個別に削除できます。
- **第三者ライブラリ:** SwiftNIO SSHやSwiftTermなどのオープンソースライブラリを使用しています。これらを利用したPortusクラウドサービスやユーザーのトラッキングはありません。
- **お問い合わせ・更新:** プライバシーに関するご質問は[Portusサポート](https://github.com/Trina0224/portus/issues)へお寄せください。ポリシーの変更はこのページに反映します。

## 繁體中文

Portus 是專為 iPhone 與 iPad 打造的 SSH 終端機及 SFTP 用戶端。請使用你有權存取的 SSH 伺服器及自己的連線認證資訊。

### 使用支援

- 透過 **New Host** 新增主機名稱、使用者名稱及連接埠，首次連線時確認主機金鑰指紋。
- 開啟檔案面板以瀏覽及傳輸檔案，下載的檔案可在「檔案」App 的 Portus 資料夾中找到。
- 如有問題或功能建議，請至 [Portus 支援](https://github.com/Trina0224/portus/issues) 回報。請勿在公開 Issue 貼出 SSH 密碼、私鑰、敏感終端輸出或機密檔案內容。

### 隱私權政策

Portus 無須註冊 Portus 帳號，開發者不透過 App 收集使用者資料，App 內也沒有廣告、分析或追蹤服務。

- **裝置內儲存：** 主機設定與偏好設定保存在裝置中。由你選擇儲存的密碼，以及裝置產生的 SSH 私鑰，存放於裝置的 Keychain。下載的檔案也保存在裝置內。
- **連線：** Portus 直接連線至你設定的 SSH 伺服器。認證資訊、終端機輸入與檔案會依你執行的操作傳送到連線主機，該主機的資料處理與記錄則適用其管理者的政策。
- **分享：** 你可以自行決定何時分享下載的檔案或 SSH 公鑰。Portus 不會將 SSH 私鑰傳送至 Portus 伺服器。
- **資料管理：** 可以在主機編輯畫面刪除儲存的密碼，或直接刪除對應主機。在 Settings 可以重新產生 SSH 金鑰，也能透過「檔案」App 刪除已儲存的檔案。
- **第三方程式庫：** App 使用 SwiftNIO SSH、SwiftTerm 等開放原始碼程式庫作為網路及終端機功能，沒有利用這些程式庫提供 Portus 雲端服務或追蹤使用者。
- **聯絡與更新：** 隱私權相關問題請透過 [Portus 支援](https://github.com/Trina0224/portus/issues) 聯絡。政策如有變更，將更新此頁面。
