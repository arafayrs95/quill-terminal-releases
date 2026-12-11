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
- Press Ctrl+G in Claude Code or Codex CLI to write that prompt in Quill, then
  save and return it to the CLI.
- A 14-day full-product free trial with no card, then USD 7.99 a month,
  USD 49.99 a year, or a USD 79.99 one-time licence, on up to 3 of your own
  devices (Paddle is the merchant of record and adds any sales tax).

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
download page: <https://quillterminal.app/download>. Then run `quill`. New here?
Press `T` on the first screen to start the free trial with your email.
Already bought? Press `Enter`, sign in with your browser and click
**Approve this device**. Setup guide: <https://quillterminal.app/docs>.

To update, use the same method again: rerun the installer command, run
`brew upgrade arafayrs95/tap/quill`, or install the new native package. Keep one
copy of `quill`; Quill 1.0.2 and later warn at startup if another copy is
installed.

## Verify

Every release publishes SHA-256 checksums, a Sigstore bundle, a CycloneDX SBOM,
and native acceptance evidence. macOS and Windows builds are intentionally
unsigned during the demand-validation launch, so Gatekeeper or SmartScreen may
show a first-launch warning. The download page documents the exact approval
steps and checksum verification.

## Demo

- The animation above shows Compose and live Preview in Quill 1.0.1; the Ctrl+G
  animations below show the real Claude Code and Codex CLI.
- [Compose and Preview loop (MP4)](https://quillterminal.app/media/quill-compose-preview-loop.mp4)
- More screenshots and the full guide: <https://quillterminal.app/docs>

## Press Ctrl+G in Claude Code or Codex

Claude Code and Codex CLI open `$VISUAL` (then `$EDITOR`) when you press
Ctrl+G. Point both at `quill`:

```sh
export VISUAL=quill
export EDITOR=quill
```

Write the prompt with live preview, save with Ctrl+S, then press Ctrl+Q and
Enter. The text goes back into the CLI's input for you to review and send.
To use Quill only for one CLI, add `alias claude='VISUAL=quill claude'` (or the
same for `codex`) to your shell profile instead. Windows and other examples are
in the [docs](https://quillterminal.app/docs#external-editor).

![Claude Code: Ctrl+G opens the prompt in Quill Terminal](media/quill-claude-ctrl-g.gif)

![Codex CLI: Ctrl+G opens the prompt in Quill Terminal](media/quill-codex-ctrl-g.gif)

## Support and issues

Use this repository's issue tracker for reproducible product bugs and feature
requests. For licenses, billing, account access, private logs, or security
reports, email [support@quillterminal.app](mailto:support@quillterminal.app)
instead of posting sensitive information publicly. Support replies within 3
business days, usually sooner.

The commercial source code is private. This public repository is the release,
support, changelog, and security-policy home for customers and reviewers.
