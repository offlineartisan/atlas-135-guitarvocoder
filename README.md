# atlas-135-guitarvocoder

Dedicated talking-guitar cross-synthesis vocoder imprinting mic voice onto guitar carrier

## Background

Built from [duncanwold/GuitarVocoder](https://github.com/duncanwold/GuitarVocoder) (MIT) as a real-time stereo CLAP plugin (Audio Effect) with an embedded software-rendered Arcade Phosphor UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

## Download (Linux & macOS CLAP)

Prebuilt CLAP binaries are published on the [Releases](https://github.com/offlineartisan/atlas-135-guitarvocoder/releases) page:

- **Linux (`x86_64`)**: `atlas-135-guitarvocoder-linux-x86_64.clap.tar.gz` — extract `atlas-135-guitarvocoder.clap` to `~/.clap/`
- **macOS (`arm64`)**: `atlas-135-guitarvocoder-macos-arm64.clap.tar.gz` — extract `atlas-135-guitarvocoder.clap` bundle to `~/Library/Audio/Plug-Ins/CLAP/`

## Build from Source

Requires Rust (edition 2024) and [GEDK](https://github.com/offlineartisan/gedk):

```bash
ATLAS_DEVICE_ID=135 cargo build --release --no-default-features --features clap
```

On Linux, copy `target/release/libatlas_135_guitarvocoder.so` to `atlas-135-guitarvocoder.clap`.
On macOS, package `target/release/libatlas_135_guitarvocoder.dylib` into `atlas-135-guitarvocoder.clap/Contents/MacOS/atlas-135-guitarvocoder`.

## Built With

- **[GEDK](https://github.com/offlineartisan/gedk)** — Rust audio DSP and UI toolkit
- Upstream attribution and third-party notices: [NOTICES.md](./NOTICES.md)
