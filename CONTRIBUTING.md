# Contributing to Invic

Thanks for helping. Bug reports, ideas and pull requests are all welcome.

## Build

You need a Mac with Apple Silicon on macOS 26 or later, [Bun](https://bun.sh), Node (^20.19 or >=22.12) and Xcode 26 or later (Swift 6.2).

```bash
scripts/build-app.sh
open build/Invic.app
```

The layout is in the README's [How it works](README.md#how-it-works): `mac/` is the Swift shell, `web/` the React page with the canvas, `server/` the Bun server that runs the Claude Agent SDK.

## Checks

Run these before you open a pull request:

```bash
(cd web && bun install --frozen-lockfile && bun run build && bun run typecheck && bun run test)
(cd server && bun install --frozen-lockfile && bun test && bun run typecheck)
(cd mac && swift build && swift test)
```

- The canvas tests drive the real page in Chromium: build `web/dist` first, and install `chromium-headless-shell` with `bunx playwright-core install chromium-headless-shell` (or point `PW_CHROMIUM` at Chrome).
- Node must be on your PATH: the web build and tests run on Node.
- **Do not run `web/test/*-mac*` or `web/test/mouse.swift` on your own Mac.** They send keys and clicks to the frontmost app, and are meant for CI runners.

## Code style

- Formatting and lint use [Biome](https://biomejs.dev) (`biome.json`): 4-space indent, 100-character lines, double quotes, semicolons. Run `bun run check` in `server/` and `web/`; `bun run format` fixes the formatting.
- Swift uses 4-space indent too (`.editorconfig`); match the code around it.
- `server/src` is split into module folders (`canvas/`, `generate/`, `memory/`, `transcribe/`). Each has one main file, `index.ts`; the other files in the folder are helpers used only inside that module. Other modules import only the `index.ts`.
- Server tests live in `server/test/` and mirror `src/` (for example `src/memory/store.ts` is tested in `test/memory/store.test.ts`). They use `bun:test`.
- Keep changes small and focused. No new dependency unless it is really needed.

## Bugs and security

- Bugs and ideas: open an [issue](https://github.com/TingGeorge/note-with-ai/issues).
- Security problems: do not open a public issue. See [SECURITY.md](SECURITY.md) and report it privately through GitHub's [private vulnerability reporting](https://github.com/TingGeorge/note-with-ai/security/advisories/new).

## Pull requests

Pull requests are welcome. Give them a short description: what changed and why, and which checks you ran. For a UI change, a screenshot helps.
