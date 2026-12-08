# Solid-Outliner
> A block-based outliner, based on .md files, and a note-taking app.
<img width="2049" height="1720" alt="image" src="https://github.com/user-attachments/assets/c4f58c61-d076-4a90-a36c-ea49b9a75065" />

>[!note]
> Builds are currently **unsigned**. Downloadable builds are available for Windows (x86_64), macOS (Apple Silicon) and Linux (x86_64, optional / community-tier). ARM64 Windows and ARM64 Linux are not supported.

## Download and install

- Please access the `Releases` section on the right-hand side and download the file for your platform:
  - **Windows:** `solid-outliner_<version>_x64-setup.exe` (NSIS installer, x86_64)
  - **macOS:** `solid-outliner_<version>_aarch64.dmg` (Apple Silicon)
  - **Linux:** `solid-outliner_<version>_amd64.deb` or `solid-outliner_<version>_amd64.AppImage` (x86_64)
- Builds are **unsigned** — code-signing certificates are paid, so signing is deferred until the project matures:
  - **Windows:** SmartScreen shows a warning on first launch — click **More info**, then **Run anyway**.
  - **macOS:** Gatekeeper blocks the first open — go to **System Settings → Privacy & Security → Open Anyway**, or run `xattr -dr com.apple.quarantine solid-outliner.app` (right-click → Open no longer bypasses Gatekeeper on macOS 15+).
  - **Linux:** install the `.deb` with `sudo dpkg -i <file>.deb`; for the AppImage, `chmod +x` and run it (use `--appimage-extract-and-run` where FUSE is unavailable).
- **Updates:** the app checks for updates on startup and offers a one-click in-app update (signed `latest.json`). Installing a newer version over the existing one also works. In-app updates cover the Windows installer build, the macOS build and the AppImage; replace the `.deb` manually.
- Whilst it is designed to be compatible with Obsidian and Logseq, there may be bugs at this stage, so please ensure you make a backup and import it strictly as a **copy**.

### About this repository / app

- This repository is for release purposes. It is scheduled to be made available as open source at a later date.

---

# Solid-Outliner (Japanese)
> ブロック単位 アウトライナー x .mdファイルベース x ノートアプリ。
<img width="1696" height="1730" alt="image" src="https://github.com/user-attachments/assets/6a36aeb3-2386-484c-a2fc-9ebd3d6ea57a" />

>[!note]
> 現在のビルドは**未署名**です。ダウンロード版は Windows (x86_64)、macOS (Apple Silicon)、Linux (x86_64・任意のコミュニティ枠) 向けに提供しています。Windows / Linux の ARM64 には対応していません。

## ダウンロードとインストール

- 右側の `Releases` よりアクセスし、お使いの環境のファイルをダウンロードしてください。
  - **Windows:** `solid-outliner_<version>_x64-setup.exe`（NSIS インストーラー、x86_64）
  - **macOS:** `solid-outliner_<version>_aarch64.dmg`（Apple Silicon）
  - **Linux:** `solid-outliner_<version>_amd64.deb` または `solid-outliner_<version>_amd64.AppImage`（x86_64）
- ビルドは**未署名**です。コード署名証明書は有償のため、プロジェクトの成熟まで署名は見送っています:
  - **Windows:** 初回起動時に SmartScreen の警告が表示されます — **詳細情報** をクリックし、**実行** を選択してください。
  - **macOS:** 初回起動時に Gatekeeper がブロックします — **システム設定 → プライバシーとセキュリティ → このまま開く** を選択するか、`xattr -dr com.apple.quarantine solid-outliner.app` を実行してください（macOS 15 以降、右クリック → 開くでは回避できません）。
  - **Linux:** `.deb` は `sudo dpkg -i <file>.deb` でインストールします。AppImage は `chmod +x` して直接実行してください（FUSE が利用できない環境では `--appimage-extract-and-run`）。
- **アップデート:** アプリは起動時に更新を確認し、ワンクリックのアプリ内アップデートを提供します（署名済み `latest.json`）。新しいバージョンを上書きインストールすることもできます。アプリ内アップデートは Windows インストーラー版、macOS 版、AppImage 版が対象です。`.deb` は手動で置き換えてください。
- Obsidian / Logseq 互換として設計されていますが、現時点では不具合の可能性があるため、バックアップをとり、あくまで **コピー** として読みこませるようにしてください。

### このレポジトリ / アプリについて

- このレポジトリは、リリース用です。後ほどオープンソースとして公開予定です。

---