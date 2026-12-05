# Quill Terminal

Quill Terminal is a local Markdown prompt workspace for terminal-first AI
workflows. Compose and review structured prompts beside Claude Code, Codex,
Anthropic/OpenAI APIs, or a normal shell; save reusable Markdown briefs; and
keep prompt files, templates, and history on your machine.

[Website](https://quillterminal.app) ·
[14-day free trial](https://quillterminal.app/pricing?utm_source=github&utm_medium=release_hub) ·
[Documentation](https://quillterminal.app/docs) ·
[Downloads](https://quillterminal.app/download?utm_source=github&utm_medium=release_hub) ·
[Latest release](https://github.com/arafayrs95/quill-terminal-releases/releases/latest)

![Quill Terminal: writing a structured prompt with live Markdown preview](media/quill-terminal-demo.gif)

## What it includes

- A real multiline editor and live Markdown preview inside the terminal.
- Embedded Claude Code and Codex CLI terminals, plus Anthropic and OpenAI API
  targets and a normal shell.
- Local Markdown files, templates, drafts, history, images, large-paste chips,
  find, undo/redo, layouts, themes, and keyboard-first navigation.
- Pipe input into a new or already-running Quill instance.
- macOS Intel/Apple Silicon, Windows x64/ARM64, and Linux x64/ARM64 builds.
- A 14-day full-product free trial with no card, then USD 7.99 a month or
  USD 49.99 a year (Paddle is the merchant of record and adds any sales tax).

Quill does not rewrite a prompt before sending it. It gives you an editing
surface to structure, inspect, and revise the same brief yourself.

## Install

```sh
# macOS and Linux
curl -fsSL https://quillterminal.app/install.sh | sh

# Homebrew (macOS and Linux)
brew install arafayrs95/tap/quill
```

```powershell
# Windows (PowerShell)
irm https://quillterminal.app/install.ps1 | iex
```

Native installers (`.pkg`, Setup `.exe`, `.deb`, `.rpm`) are on the signed-in
download page: <https://quillterminal.app/download>. Then run `quill`, sign in
with your browser and click **Approve this device**. Setup guide:
<https://quillterminal.app/docs>.

## Verify

Every release publishes SHA-256 checksums, a Sigstore bundle, a CycloneDX SBOM,
and native acceptance evidence. macOS and Windows builds are intentionally
unsigned during the demand-validation launch, so Gatekeeper or SmartScreen may
show a first-launch warning. The download page documents the exact approval
steps and checksum verification.

## Demo

- The animation above shows Compose and live Preview in Quill 1.0.1.
- [Compose and Preview loop (MP4)](https://quillterminal.app/media/quill-compose-preview-loop.mp4)
- More screenshots and the full guide: <https://quillterminal.app/docs>

## Use it as Claude Code's external editor

Claude Code opens `$VISUAL` (then `$EDITOR`) when you press Ctrl+G. Point it at
`quill` to write the prompt with live preview, then save with Ctrl+S and
return with Ctrl+Q. Platform examples are in the
[docs](https://quillterminal.app/docs).

## Support and issues

Use this repository's issue tracker for reproducible product bugs and feature
requests. For licenses, billing, account access, private logs, or security
reports, email [support@quillterminal.app](mailto:support@quillterminal.app)
instead of posting sensitive information publicly. Support replies within 3
business days, usually sooner.

The commercial source code is private. This public repository is the release,
support, changelog, and security-policy home for customers and reviewers.
