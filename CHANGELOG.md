# Public changelog

The latest customer-facing release notes are published with each immutable
[GitHub release](https://github.com/arafayrs95/quill-terminal-releases/releases) and on
the [Quill Terminal download page](https://quillterminal.app/download).

## 1.0.3 — 2026-12-11

- Ctrl+G with Claude Code and Codex CLI is covered in Help and
  `quill --help`: set `VISUAL`/`EDITOR` to `quill`, press Ctrl+G, save with
  Ctrl+S, then Ctrl+Q and Enter.
- Windows: with Quill open, the PowerShell installer stops before downloading
  with a plain message instead of an error.
- Updating with the install script says your sign-in and settings are kept.
- The `.deb` update command now matches the package file name.
- Dependency security update (`serde_json` 1.0.157).

## 1.0.2 — 2026-12-06

- Start the 14-day free trial from Quill's first screen: press T and type your
  email. No website sign-in or card first.
- Quill warns at startup when another copy of `quill` is installed and shows
  which one runs and how to remove the other. The shell installer stops rather
  than add a second copy next to a `.pkg`, `.deb` or `.rpm` installation.
- The account panel shows a one-time licence as "Lifetime licence".
- Help & Feedback and the crash notice link this repository.

## 1.0.1 — 2026-12-03

- Windows: updating a Setup installation with `install.ps1` also renames its
  entry in Settings > Apps; Setup's shortcuts open a window titled Quill
  Terminal; `quill --help` lists the license audit log.
- Dependency security update (`ed25519-dalek` 3, `curve25519-dalek` 5.1.0 for
  RUSTSEC-2026-0620). Earlier releases were not affected.

## 1.0.0 — 2026-11-27

The first stable release.

- Macs and Linux computers appear under their own name in the account's
  device list.
- A computer removed from the account explains how to ask support to restore
  it or reset it as a new device. `QUILL_RESET_DEVICE=1` for the uninstallers
  resets the device while keeping settings, prompts, history and API keys.
- The installers name any other copy of Quill on the computer and which one
  runs, and never remove it themselves.

## 0.12.12 — 2026-11-25

- Support for the free trial: the account panel shows the time left, and an
  ended trial offers the plans. A trial is limited to one computer at a time.
- Open, Save and Save As start with an editable path and keyboard/mouse
  controls; native pickers stay available through Browse.
- Fixes for `command | quill` on macOS, pipe delivery after a crash, UTF-8
  byte-order marks, Windows paths and paste performance, Ctrl+Home/Ctrl+End,
  and stopping an already-exited provider on macOS.
- Dependency and security updates; building from source needs Rust 1.89.

## 0.12.3 – 0.12.11

Releases between August 25 and October 6, 2026 hardened Windows activation and
credential storage, provider handoff and Shell workflows, and the editor. See
<https://quillterminal.app/download> for current downloads.

## 0.12.2 — 2026-08-24

- Added a guarded, exact-deployment hosted customer journey covering Paddle
  Sandbox checkout, purchase email, license activation, native use/restart,
  plan changes, device replacement, cancellation, refund, support delivery,
  authenticated downloads, and expired-access enforcement.
- Expanded Admin with currency-aware revenue, chargeback-fee accounting,
  recent adjustments, unresolved webhook visibility, purchase-email delivery
  detail, acquisition sources, 14-day trial metrics, and explicit metric scope.
- Preserved grandfathered subscriptions during Paddle price rotation while
  keeping new checkout and plan changes pinned to current prices.
- Added branded sign-in error and magic-link states, Facebook launch-source
  attribution, safer email-link attribution continuity, narrow-screen docs,
  keyboard/focus accessibility, reduced-motion handling, and clearer privacy
  disclosure for non-secret feedback metadata.
- Added guarded production/staging migrations and the founder operations guide
  for release, billing, refund, email, Admin, and incident procedures.
- Published all six native targets with enforced licensing, installers,
  SHA-256 checksums, Sigstore evidence, CycloneDX SBOM, and native acceptance.

## 0.12.1 — 2026-08-20

- Completed the native TUI launch audit across editor, provider, Unicode,
  overlay, keyboard, pipe handoff, licensing, and terminal-restoration paths.
- Added robust pipe-to-new-instance and pipe-to-active-instance workflows.
- Improved keyboard-only navigation and consistent large History, Templates,
  and information overlays.
- Fixed overlay rendering with complex emoji, glyph, CJK, and bidirectional
  compose content.
- Improved Codex CLI input-background fidelity inside the embedded terminal.
- Published native installers/archives for six OS/architecture targets with
  checksums, Sigstore evidence, SBOM, and post-publication acceptance.

Earlier release notes remain available from the GitHub Releases page.
