# DAWN CLEANER — SYSTEM CONTROL CENTER

**Classic Pixel Edition · Windows x64 · v0.1.0**

[![Release](https://img.shields.io/badge/release-v0.1.0-263C78)](https://github.com/aiod2vn/DAWN-CLEANER-RELEASES/releases/tag/v0.1.0) ![Platform](https://img.shields.io/badge/platform-Windows%20x64-537BA8) ![Stack](https://img.shields.io/badge/stack-Rust%20%2B%20Tauri%202-555555)

[Download / Tải bộ cài](https://github.com/aiod2vn/DAWN-CLEANER-RELEASES/releases/download/v0.1.0/DAWN-CLEANER_0.1.0_x64-setup.exe) · [Releases](https://github.com/aiod2vn/DAWN-CLEANER-RELEASES/releases) · [Issues](https://github.com/aiod2vn/DAWN-CLEANER-RELEASES/issues)

## Overview

DAWN CLEANER is a local-first Windows storage analysis, maintenance and system monitoring application. Its Classic Pixel interface combines a retro desktop aesthetic with a Rust backend and a lightweight Tauri 2 shell. The project prioritizes explicit user consent, inspectable results, bounded resource usage and reversible cleaning where possible. No account is required for the current local tools.

## Current release and status

The initial signed NSIS release v0.1.0 was published on 10 December 2026. The developer reported 8/8 production acceptance checks and a successful in-app check against the release endpoint. The installer is approximately 3.33 MiB (excluding installed runtime requirements). These are results from one development machine, not a universal compatibility guarantee. An actual upgrade to a newer version has not yet been demonstrated.

| Feature | Current scope |
|---|---|
| System inventory | CPU, RAM, GPU, BIOS, motherboard, fixed drives, uptime and process information |
| Live monitor | Native Windows aggregate CPU/RAM sampling and short history |
| Disk analysis | Read-only directory traversal, large files and empty-folder candidates; cancellation |
| Smart Cleaner | Preview selected aged temporary and supported browser/cache files; quarantine rather than immediate deletion |
| Quarantine | List, restore without overwriting, or explicitly confirm permanent removal of an individual item |
| Developer and AI storage | Read-only inventory of supported default cache locations |
| Duplicate finder | Bounded SHA-256 comparison; no automatic deletion |
| Task Center | Frontend task lifecycle and session history; detailed backend progress is not universal |
| Update Center | Signed Tauri updater foundation and successful latest-version check |
| Appearance | Classic Pixel theme, light/dark mode, Vietnamese/English, configurable pixel cursor |

The master catalog contains 120 planned feature groups and 166 candidate repositories. These numbers describe the design scope, not the number of working tools. No external module is currently verified in the bootstrap registry.

## Installation and first use

1. Download the x64 NSIS installer from the release link above. Do not download signing keys or unofficial repacks.
2. Close any running development instance, run the installer and follow the Windows prompts. WebView2 Runtime is required.
3. Launch DAWN CLEANER from the installed shortcut. Inspect system inventory and run read-only scans first.
4. In Smart Cleaner, review paths and select only disposable files. Moving files into same-volume quarantine does not reclaim physical disk space. Restore if needed; permanent deletion is irreversible.
5. Open Settings → Update Center → Check for updates. Do not start an update while scans or cleaning tasks are active. An automatic active-task lock is still planned.

Windows SmartScreen may warn about the installer: the Tauri updater signature is not an Authenticode publisher certificate. Verify the origin rather than disabling Windows protection.

## Requirements

- Target: Windows 10/11 x64; tested development host Windows 10 Pro build 19045, Intel i5-4460, approximately 8 GB RAM.
- Microsoft Edge WebView2 Runtime; sufficient free storage for the installer, scans and quarantine.
- Internet access for update checks; existing local analysis tools do not require a cloud account.
- Development: Git, Node.js/npm, Rust stable MSVC toolchain, Visual Studio C++ Build Tools and Windows SDK. GitHub CLI is required only for publishing.
- Windows 11 compatibility, minimum RAM and performance targets require further testing. Do not interpret design targets as benchmark results.

## Architecture and repository layout

```text
apps/desktop/             React 19, TypeScript, Vite, Classic Pixel UI
  src/components/         Inventory, monitor, cleaner, tasks, updater
  src/lib/                IPC and frontend task lifecycle
  src-tauri/              Tauri commands, scanning, cleaner, core tools
crates/core-types/        Shared types and feature descriptors
crates/app-policy/        Safety policy defaults
crates/windows-native/    Isolated Windows native API bindings
.github/workflows/        Windows CI configuration
prompts/                  Phase-based development instructions
```

The frontend calls explicit Tauri IPC commands; blocking filesystem and inventory work is dispatched to background workers. Native Windows APIs supply supported counters; CIM remains available for inventory. SQLite, persistent task history, a verified module installer and a global backend task governor are planned, not shipped in v0.1.0.

## Build from source (maintainers)

Run in Windows CMD from the private source checkout. The public release repository contains distribution assets, not the full source.

```cmd
cd /d "E:\DAWN-CLEANER\DAWN-CLEANER-MASTER-KIT\apps\desktop"
npm.cmd ci
npm.cmd run typecheck
npm.cmd run lint
npm.cmd run build
npm.cmd run tauri -- dev
```

From the workspace root run `cargo test --workspace`. Keep Cargo jobs at 2 on an 8 GB machine; reduce to 1 if memory is constrained. Use `npm.cmd` rather than changing PowerShell execution policy. Keep build caches on a drive with adequate free space.

## Signed releases and updates

The application checks `https://github.com/aiod2vn/DAWN-CLEANER-RELEASES/releases/latest/download/latest.json`. The manifest specifies version, notes, UTC publication date and `windows-x86_64` download URL and signature. The embedded public key is used by Tauri to verify the update package.

Maintainer workflow: synchronize application versions in package.json, Cargo.toml and tauri.conf.json; run tests; build NSIS with `createUpdaterArtifacts: true` and the production signing key supplied via temporary environment variables; verify EXE and SIG; test the installed build; generate the manifest; publish the three matching assets; test upgrade from the previous release. Never commit the private key, password or token. Back up the production key securely. Do not rotate it casually after distribution. Full rollback and end-to-end upgrade validation remain pending.

## Safety and limitations

Preview before modifying files. Current cleaning is deliberately restricted to supported cache/temp roots and skips detected reparse points. It is not a general-purpose registry cleaner, security-disabling tool or arbitrary system-file remover. Close applications using targeted caches. Keep backups of important data; quarantine is not a backup. Filesystem races, permissions and locked files can prevent safe completion. Do not use permanent deletion on irreplaceable data. Report unexpected results before retrying. Unknown totals must use indeterminate progress rather than fabricated percentages.

## Roadmap

| Release | Planned work |
|---|---|
| v0.1.1 | Verified module download/install, SHA-256, persistent SQLite state, backend progress, task history, discovery, recovery, update protection, release automation |
| v0.2.0 | System Control Center: administration, diagnostics, repair, networking and security tools with risk gates |
| v1.0.0 | Ultimate acceptance: broader feature coverage, rollback, SDK, compatibility, security review, performance benchmarks and packaging |

The roadmap is aspirational; features require implementation and acceptance before being advertised as available.

## Troubleshooting and support

- Installer or startup failure: check WebView2 and Windows version; record the exact error.
- Update failure: check HTTPS connectivity and manifest availability; do not bypass signature verification.
- Scan failure: check permissions, locked files and available storage; cancel if necessary.
- Build failure: check MSVC, SDK, Rust and npm versions; retain the first compiler error.
- Report issues with app version, OS build, steps to reproduce, expected/actual behavior and redacted logs. Never attach private keys, tokens or personal file inventories.

## Project governance

Source maintainers should consult `MASTER_SPEC.md`, `ARCHITECTURE.md`, `SECURITY_MODEL.md`, `ROLLBACK_POLICY.md`, `MODULE_SECURITY.md`, `DOWNLOAD_POLICY.md`, `TEST_PLAN.md`, `ACCEPTANCE_CRITERIA.md`, `PROJECT_STATE.md` and `AGENTS.md`. Historical phase documents may lag the release. Use explicit acceptance evidence, not catalog counts, to report progress.

No open-source license is asserted by this README. Public release availability does not itself grant source redistribution rights. Third-party components remain subject to their own licenses. A formal distribution license and complete third-party notices should be established before broader distribution.
