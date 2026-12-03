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
- **Mac-native**: one window, a sidebar of recent notes, autosave, light and dark appearance.

## Requirements

- A Mac with Apple Silicon, running macOS 26 or later
- [Claude Code](https://claude.com/claude-code), installed and signed in. AI usage counts against your own Claude plan.
- Optional, for voice input: an OpenAI-compatible speech-to-text service and its API key (for example `https://api.openai.com/v1` with `whisper-1`), set in Settings ▸ Voice input. The key is stored in your Keychain.

## Install

There is no prebuilt download yet; build the app from source. You need [Bun](https://bun.sh), Node (^20.19 or >=22.12) and Xcode 26 or later (Swift 6.2).

```bash
git clone https://github.com/TingGeorge/note-with-ai.git
cd note-with-ai
scripts/build-app.sh
open build/Invic.app
```

Move `build/Invic.app` into `/Applications` to keep it. On first launch Invic checks that Claude Code is installed and signed in, and tells you what to fix if not.

## How it works

```text
mac/      Swift app shell: window, menus, open and save, settings, recording, starts the server
web/      React page in the app's WebView: the Excalidraw canvas and every screen around it
server/   Bun server inside the app: runs the Claude Agent SDK with canvas tools and per-note memory
scripts/  build-app.sh builds build/Invic.app
```

When you ask for a change, the page sends your request, the selected shapes and a screenshot to the server. The server runs Claude Code with six canvas tools (read the scene, add, update and delete shapes, add a Mermaid diagram, look at a picture of the canvas). The AI's edits go into a draft that lands on the canvas in one step when it finishes.

## Development

```bash
cd server && bun install && bun test && bun run typecheck
cd web && bun install --frozen-lockfile && bun run build && bun run typecheck && bun run test
cd mac && swift build && swift test
```

The canvas tests drive the real page in Chromium: build `web/dist` first, and install `chromium-headless-shell` with `bunx playwright-core install chromium-headless-shell` (or point `PW_CHROMIUM` at Chrome). Do not run `web/test/*-mac*` or `web/test/mouse.swift` on your own Mac: they send keys and clicks to the frontmost app, and are meant for CI runners.

Formatting and lint: `bun run check` in `server/` and `web/` (Biome).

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
- **原生 Mac 體驗**：單一視窗、最近筆記的側欄、自動存檔、淺色和深色外觀。

### 需要

- Apple Silicon 的 Mac，macOS 26 以上
- 裝好並登入 [Claude Code](https://claude.com/claude-code)。AI 的用量算在你自己的 Claude 方案上。
- 想用語音輸入的話：一個 OpenAI 相容的語音轉文字服務和它的 API 金鑰（例如 `https://api.openai.com/v1` 配 `whisper-1`），在「Settings ▸ Voice input」設定，金鑰存在鑰匙圈。

### 安裝

目前還沒有現成的下載檔，要從原始碼 build。需要 [Bun](https://bun.sh)、Node（^20.19 或 >=22.12）和 Xcode 26 以上（Swift 6.2）。

```bash
git clone https://github.com/TingGeorge/note-with-ai.git
cd note-with-ai
scripts/build-app.sh
open build/Invic.app
```

要長期使用就把 `build/Invic.app` 搬到「應用程式」資料夾。第一次打開時，Invic 會檢查 Claude Code 有沒有裝好、有沒有登入，沒有的話會告訴你要怎麼處理。

### 架構

`mac/` 是 Swift 外殼（視窗、選單、開檔存檔、設定、錄音、啟動伺服器），`web/` 是 App 裡顯示的畫布和所有畫面，`server/` 是包在 App 裡的 Bun 伺服器（Claude Agent SDK、畫布工具、每份筆記的記憶）。AI 改的東西先放在草稿，做完才一次放上畫布。

### 開發紀錄

完整的開發過程公開在 [better-ai-note](https://github.com/TingGeorge/better-ai-note)：設計文件、計畫、交接筆記、實驗、Figma 匯出和發佈影片的專案，都是和 Claude Code 的 agent 一起做的。這個倉庫只放 build 和使用 App 需要的東西。

### 回報問題

到 [Issues](https://github.com/TingGeorge/note-with-ai/issues) 開一則，App 的 Help 視窗裡的「Found an issue? Submit」也會連到這裡。

### 授權

MIT，見 [LICENSE](LICENSE)。Invic 以 [excalidraw-mac](https://github.com/TingGeorge/excalidraw-mac) 為基礎，內含 Excalidraw、字型和其他第三方軟體，各自的授權見 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。Invic 不是官方 App，和 Excalidraw 團隊沒有關係。
