# Invic

**English** · [繁體中文](#繁體中文)

Take notes on an infinite canvas on your Mac. Select something, press the AI button, and the AI edits it right on the canvas, or adds a table, chart or mind map next to it.

Invic runs on your own Claude subscription through Claude Code. There is no account, no cloud service and no note database: a note is a folder on your Mac.

[![Invic launch film (60 s)](docs/images/launch-film.jpg)](https://youtu.be/0Wc2_lO0Euo)

| Home | Canvas |
| --- | --- |
| ![Home screen](docs/images/screen-home.png) | ![Canvas](docs/images/screen-canvas.png) |
| **Settings** | **Setup check** |
| ![Settings](docs/images/screen-settings.png) | ![Setup check](docs/images/screen-setup.png) |

## Features

- **AI on the canvas**: select shapes or text, describe the change, and the AI edits the canvas for you. The whole change lands at once and one ⌘Z undoes it.
- **Memory per note**: the AI remembers earlier requests in the same note, kept in the note's own folder.
- **Voice input**: dictate a request with the microphone (needs your own speech-to-text key).
- **Mac-native**: one window, your recent notes on Home, a sidebar with the other notes in the same folder as the open note, autosave, light and dark appearance.

## Requirements

- A Mac with Apple Silicon, running macOS 26 or later
- [Claude Code](https://claude.com/claude-code), installed and signed in. AI usage counts against your own Claude plan.
- Optional, for voice input: an OpenAI-compatible speech-to-text service and its API key (for example `https://api.openai.com/v1` with `whisper-1`), set in Settings ▸ Voice input. The key is stored in your Keychain.

## Install

### Download

1. Download `Invic-<version>-macOS-arm64.zip` from the [latest release](https://github.com/TingGeorge/note-with-ai/releases/latest) and unzip it.
2. Move `Invic.app` into `/Applications`.
3. Open it once. macOS says it cannot check the app and does not open it.
4. Open System Settings ▸ Privacy & Security, scroll down and click **Open Anyway** next to Invic, then confirm. You only do this once.

Why: Invic is signed ad hoc and not notarized by Apple, because the project has no Apple Developer ID. macOS stops the first launch of a downloaded app it cannot check this way. If you prefer Terminal, this does the same as step 4:

```bash
xattr -dr com.apple.quarantine /Applications/Invic.app
```

### Build from source

You need [Bun](https://bun.sh), Node (^20.19 or >=22.12) and Xcode 26 or later (Swift 6.2).

```bash
git clone https://github.com/TingGeorge/note-with-ai.git
cd note-with-ai
scripts/build-app.sh
open build/Invic.app
```

Move `build/Invic.app` into `/Applications` to keep it.

On first launch Invic checks that Claude Code is installed and signed in, and tells you what to fix if not.

## How it works

```text
mac/      Swift app shell: window, menus, open and save, settings, recording, starts the server
web/      React page in the app's WebView: the Excalidraw canvas and every screen around it
server/   Bun server inside the app: runs the Claude Agent SDK with canvas tools and per-note memory
scripts/  build-app.sh builds build/Invic.app
```

When you ask for a change, the page sends your request, the ids of the selected shapes and a screenshot to the server. The server runs Claude Code with six canvas tools (read the scene, add, update and delete shapes, add a Mermaid diagram, look at a picture of the canvas). The AI's edits go into a draft that lands on the canvas in one step when it finishes.

## Privacy

Invic has no account and no online service of its own. This is where your data goes.

- **When you ask the AI**: your request, the ids of the shapes you selected and a screenshot of the canvas go to your Claude Code, which sends them to Anthropic on your own Claude plan. While it works, the AI can read the whole canvas (shapes, text, the note's file path) and look at a picture of it. The note's memory goes along too, so the AI remembers earlier requests.
- **Note memory**: kept in `memory.jsonl` in the note's folder. It holds the conversation with the AI, pictures included, and file paths (the note drawing's full path, which shows your Mac user name and folder names). Claude Code may also write details such as your account email and some ids into it. If you share a note folder, leave that file out unless you mean to share it. When the memory grows, Claude (Haiku) summarizes the older part. Claude Code also keeps its own copy of the conversation under `~/.claude/projects`.
- **Voice input**: the recording goes only to the speech-to-text service you set in Settings. It is not kept: the temporary file is deleted before it is sent. The service's key is stored in your Keychain; while Invic runs, the app hands it to its built-in server.
- **Logs**: one file a day in `~/Library/Application Support/Invic/Logs/`, older files (over 30 days) are removed the next time Invic writes a log line. A line holds what you asked (typed or spoken), the AI's last reply, and details such as the model, the time taken and the tools used. Screenshots, audio, keys and the access token are never logged. Logs stay on your Mac.
- **The local server**: the AI server inside the app listens only on `127.0.0.1` (your own Mac) and answers only requests that carry a random token, new at each launch. The token keeps out other programs that do not have it.
- **No tracking**: Invic has no analytics, telemetry or update check, and Excalidraw's collaboration and share-link features are not included. Apart from Claude Code and your speech-to-text service, the app goes online only for what you put in a drawing or click: a web embed loads from its site, links open in your browser, and publishing a library goes online. What Claude Code and Anthropic do with what is sent follows your Claude account's privacy settings and Claude Code's own settings.

## Development

Building, the checks and the code style are in [CONTRIBUTING.md](CONTRIBUTING.md).

## How it was built

The development history is public in [better-ai-note](https://github.com/TingGeorge/better-ai-note): the design documents, plans, handoff notes, experiments, Figma exports and the launch-film project, built with Claude Code agents. This repository holds only what you need to build and use the app.

## Bugs and ideas

Open an [issue](https://github.com/TingGeorge/note-with-ai/issues). The Help dialog in the app links here too ("Found an issue? Submit").

## License

MIT, see [LICENSE](LICENSE). Invic is built on [excalidraw-mac](https://github.com/TingGeorge/excalidraw-mac) and bundles Excalidraw, fonts and other third-party software under their own licenses: see [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md). Invic is unofficial and not affiliated with the Excalidraw team.

---

## 繁體中文

在 Mac 的無限畫布上寫筆記。把內容選起來按 AI 按鈕，AI 直接在畫布上幫你改，或在旁邊加上表格、圖表、心智圖。

Invic 透過 Claude Code 使用你自己的 Claude 訂閱。沒有帳號、沒有雲端服務、沒有筆記資料庫：一份筆記就是 Mac 上的一個資料夾。

### 功能

- **畫布上的 AI**：選取圖形或文字，說要怎麼改，AI 直接改畫布。整次修改一次放上去，按一次 ⌘Z 就退回。
- **每份筆記的記憶**：AI 記得同一份筆記裡之前的要求，記憶存在筆記自己的資料夾。
- **語音輸入**：用麥克風說出要求（要自己的語音轉文字金鑰）。
- **原生 Mac 體驗**：單一視窗、首頁列出最近的筆記、側欄列出和目前筆記在同一個資料夾的其他筆記、自動存檔、淺色和深色外觀。

### 需要

- Apple Silicon 的 Mac，macOS 26 以上
- 裝好並登入 [Claude Code](https://claude.com/claude-code)。AI 的用量算在你自己的 Claude 方案上。
- 想用語音輸入的話：一個 OpenAI 相容的語音轉文字服務和它的 API 金鑰（例如 `https://api.openai.com/v1` 配 `whisper-1`），在「Settings ▸ Voice input」設定，金鑰存在鑰匙圈。

### 安裝

#### 下載

1. 到[最新版本](https://github.com/TingGeorge/note-with-ai/releases/latest)下載 `Invic-<版本>-macOS-arm64.zip`，解壓縮。
2. 把 `Invic.app` 搬到「應用程式」資料夾。
3. 打開一次。macOS 會說無法確認這個 App，不讓它打開。
4. 打開「系統設定 ▸ 隱私權與安全性」，往下捲，在 Invic 那裡按「強制打開」（Open Anyway），再確認一次。只要做這一次。

為什麼：Invic 只有 ad-hoc 簽章，沒有經過 Apple 公證（notarize），因為這個專案沒有 Apple 開發者 ID。下載來的 App 如果沒辦法這樣確認，macOS 第一次打開時都會擋下來。想用終端機的話，這行和第 4 步效果一樣：

```bash
xattr -dr com.apple.quarantine /Applications/Invic.app
```

#### 從原始碼 build

需要 [Bun](https://bun.sh)、Node（^20.19 或 >=22.12）和 Xcode 26 以上（Swift 6.2）。

```bash
git clone https://github.com/TingGeorge/note-with-ai.git
cd note-with-ai
scripts/build-app.sh
open build/Invic.app
```

要長期使用就把 `build/Invic.app` 搬到「應用程式」資料夾。

第一次打開時，Invic 會檢查 Claude Code 有沒有裝好、有沒有登入，沒有的話會告訴你要怎麼處理。

### 架構

`mac/` 是 Swift 外殼（視窗、選單、開檔存檔、設定、錄音、啟動伺服器），`web/` 是 App 裡顯示的畫布和所有畫面，`server/` 是包在 App 裡的 Bun 伺服器（Claude Agent SDK、畫布工具、每份筆記的記憶）。

運作方式：你要求修改時，畫面會把你的要求、選取圖形的 id 和一張截圖送給伺服器。伺服器用六個畫布工具執行 Claude Code：讀取畫面、新增／更新／刪除圖形、加入 Mermaid 圖表、看畫布的圖片。AI 的修改先進入草稿，做完才一次放上畫布。

### 隱私

Invic 沒有帳號，也沒有自己的雲端服務。你的資料會去這些地方：

- **問 AI 的時候**：你的要求、選取的圖形 id 和一張畫布截圖，會交給你的 Claude Code，再用你自己的 Claude 方案送到 Anthropic。AI 做事時可以讀整張畫布（圖形、文字、筆記的檔案路徑），也可以看畫布的圖。這份筆記的記憶也會一起送，AI 才記得之前的要求。
- **筆記的記憶**：存在筆記資料夾裡的 `memory.jsonl`。裡面是和 AI 的對話（圖片也在裡面）和檔案路徑（筆記畫布的完整路徑，會看到你的 Mac 使用者名稱和資料夾名稱）。Claude Code 也可能把你的帳號 email 和一些 id 之類的資料寫進去。把筆記資料夾分享給別人時，除非你有意分享，不然把這個檔拿掉。記憶變長時，Claude（Haiku）會把比較舊的部分整理成摘要。Claude Code 自己也會在 `~/.claude/projects` 留一份對話。
- **語音輸入**：錄音只會送到你在設定裡填的語音轉文字服務。錄音不會留下：暫存檔在送出前就刪掉了。服務的金鑰存在鑰匙圈；Invic 執行期間，App 會把它交給內建的伺服器。
- **紀錄檔**：每天一個檔，放在 `~/Library/Application Support/Invic/Logs/`，超過 30 天的舊檔會在 Invic 下次寫紀錄時刪掉。每一行記著你問了什麼（打字或用說的）、AI 最後的回答，還有像是用了哪個模型、花多久、用了哪些工具。截圖、錄音、金鑰和存取 token 都不會記。紀錄檔只留在你的 Mac 上。
- **本機伺服器**：App 裡的 AI 伺服器只聽 `127.0.0.1`（你自己的 Mac），而且只回應帶著隨機 token 的請求，這個 token 每次啟動都換新的。沒有這個 token 的其他程式進不來。
- **不追蹤**：Invic 沒有分析、遙測，也不會檢查更新；Excalidraw 的協作和分享連結功能也沒有放進來。除了 Claude Code 和你的語音轉文字服務，App 只有在你放進畫裡或點下去的東西才會連網：網頁嵌入會從它的網站載入，連結會在瀏覽器打開，發佈素材庫（library）也會連網。Claude Code 和 Anthropic 怎麼處理送出去的內容，依你的 Claude 帳號隱私設定和 Claude Code 自己的設定而定。

### 參與開發

build、檢查和程式風格寫在 [CONTRIBUTING.md](CONTRIBUTING.md)（英文）。

### 開發紀錄

完整的開發過程公開在 [better-ai-note](https://github.com/TingGeorge/better-ai-note)：設計文件、計畫、交接筆記、實驗、Figma 匯出和發佈影片的專案，都是和 Claude Code 的 agent 一起做的。這個倉庫只放 build 和使用 App 需要的東西。

### 回報問題

到 [Issues](https://github.com/TingGeorge/note-with-ai/issues) 開一則，App 的 Help 視窗裡的「Found an issue? Submit」也會連到這裡。

### 授權

MIT，見 [LICENSE](LICENSE)。Invic 以 [excalidraw-mac](https://github.com/TingGeorge/excalidraw-mac) 為基礎，內含 Excalidraw、字型和其他第三方軟體，各自的授權見 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。Invic 不是官方 App，和 Excalidraw 團隊沒有關係。
