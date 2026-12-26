# PaperDownloadManager (PDM)

A native Windows download manager written in Rust: multi-threaded chunked
downloads, breakpoint resume, a global rate limit and a task list that
survives restarts. Single executable, no installer, no runtime, no DLLs, no
registry keys, no services, no telemetry.

Everything in the repository is English: file names, identifiers, comments,
logs and documentation. Non-English text exists only as GUI data in
`pdm/src/i18n.rs`, because the application keeps eight selectable interface
languages.

## Download

**Latest release: <https://github.com/ccxx48/PDM/releases/latest>**

Download `PDM-Release.zip` from the release **Assets**, extract it and run
`PDM.exe`. The zip contains `UserGuide.txt`, `Uninstall.bat` and `SHA256.txt`.

Requires Windows 10 / 11, 64-bit. The Mica window material needs Windows 11
22H2 or newer with transparency effects enabled; older systems fall back to an
opaque dark window with no loss of functionality.

## Features

- Multi-threaded chunked downloads (1-96 threads) with live retuning; a slow
  CDN that queues Range requests triggers adaptive concurrency reduction for
  that task only.
- Breakpoint resume; the task list and progress survive a restart.
- Token-bucket global rate limit from the first second; elapsed time freezes
  while paused.
- Smoothed speed curve and a detailed view with an exactly-2 px actual
  progress line at the bottom.
- Duplicate links offer a numbered copy, download-and-replace, or cancel.
- Eight interface languages: Chinese, English, Japanese, French, Italian,
  German, Spanish, Korean.
- Failures report a specific reason and error code.
- Mica compositing in one pass, no black flash; window procedures only post
  commands, so a bad link never creates a blocking popup.

**Magnet links are not supported in 0.1.0.** The project defines a typed BT
boundary but ships no DHT, tracker, peer-wire or piece-hashing backend. This
is intentional: the product is a zero-dependency single file.

## Checksums and signing

This program is **not Authenticode-signed**. SmartScreen or an antivirus may
say "Unknown publisher" on first run. That is neither proof of harm nor proof
of safety; the check that matters is obtaining the file only from this
repository's Releases and verifying its SHA-256 against the published value.

```powershell
Get-FileHash .\PDM.exe -Algorithm SHA256
```

Each release attaches `SHA256SUMS.txt` and states both the zip and exe hashes
in the release description. When SmartScreen appears, choose
**More info -> Run anyway**. Do not disable system protection.

## What the program does

- Reads the clipboard only to auto-paste `http(s)://` links; never uploads or
  stores clipboard contents.
- Opens HTTP/HTTPS connections to links supplied by the user.
- Writes `settings.ini`, `tasks.dat` and an English `log.txt` under
  `%APPDATA%\PDM\`; temporary files use `.pdmpart` and `.pdmmeta`.
- No registry writes, no services or drivers, no telemetry.

For troubleshooting, press `Win + R` and enter `%APPDATA%\PDM\log.txt`; the
last 10 lines contain `CMD <name> begin/end` stage markers that locate a hang
to one command, plus `Stalled task` / `Concurrency reduced` lines for slow
CDNs.

## Uninstall

Run `Uninstall.bat` from the extracted package and confirm. It closes the
running program, deletes `PDM.exe` and `%APPDATA%\PDM\`, then cleans up the
package documents and itself. Downloaded files in your download directory are
never touched. Deleting those two items manually is equivalent.

## Build from source

The Rust source is in `pdm/`. See `BUILD.md` for the toolchain, then:

```powershell
cd pdm
cargo build --release --target x86_64-pc-windows-msvc
cargo test --target x86_64-pc-windows-msvc
```

No third-party crates; Win32 bindings are handwritten FFI, so the build works
offline once the toolchain is installed. `pdm/check.py` performs static
validation. `MakeRelease.ps1` builds the release zip and checksums.

## Repository contents

This repository ships the compiled release and user documentation. The Rust
source, `BUILD.md`, `DevNotes.md` and `SelfCheckReport.md` are for developers;
the previous C/Win32 build is archived under `legacy/` for comparison only.

No open-source license is attached. Only download content you are entitled to.
