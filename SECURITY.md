# Security Policy

## Supported versions

Only the latest release of Invic receives security fixes.

## Reporting a vulnerability

Please report vulnerabilities privately through GitHub's private vulnerability reporting:
<https://github.com/TingGeorge/note-with-ai/security/advisories/new>

Do not open a public issue for a security problem.

Please include:

- What the problem is and what an attacker could do with it
- Steps to reproduce, or a small proof of concept
- The Invic version (Invic > About Invic), your macOS version, and your Claude Code version
- Any logs that help (remove personal content first)

Invic is a one-person project, so replies are best effort. I will try to acknowledge a report
and fix confirmed problems as soon as I can.

## Scope

In scope:

- The local server inside the app (`server/`). It listens only on `127.0.0.1` and rejects every
  request that does not carry the correct bearer access token. A way around either protection
  is in scope.
- The app's second local listener, the Unix socket `~/Library/Application Support/Invic/bridge.sock`. It is protected only by its 0600 file mode, with no token. Through it a caller can read the scene, export images and change the canvas.
- The canvas tools the AI can call (`server/src/canvas/`), for example a way to make them read
  or change something outside the open note.
- The Mac app shell (`mac/`), including how it starts the server and handles the token.

Out of scope:

- Claude Code and Anthropic's services themselves. Report those to Anthropic.
- Excalidraw upstream. Report those to the Excalidraw project.
