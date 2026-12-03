# Changelog

All notable changes to Invic are listed here.
The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [0.1.0] - 2026-12-03

First public release.

### Added

- AI on the canvas: select shapes or text, describe the change, and Claude edits the Excalidraw canvas.
- The AI's edits go into a draft and land on the canvas as one step; one ⌘Z undoes them.
- Six canvas tools for the AI: read the scene, add, update and delete shapes, add a Mermaid diagram, and look at a picture of the canvas.
- Memory per note: earlier requests are kept in the note's own folder and compacted into a summary as they grow.
- Voice input: dictate a request with the microphone, turned into text by your own OpenAI-compatible speech-to-text service. The key is stored in your Keychain.
- Home screen with recent notes, and a sidebar listing the notes next to the open one.
- Autosave after a pause in editing.
- Light and dark appearance, following the system or set in Settings.
- Settings: theme, Claude Code model (Haiku, Sonnet, Opus) and voice input.
- Setup check at launch: tells you when Claude Code is missing or not signed in, and how to fix it.
- Runs on your own Claude plan through Claude Code: no account, no cloud service, a note is a folder on your Mac.

[0.1.0]: https://github.com/TingGeorge/note-with-ai/releases/tag/v0.1.0
