# atlas-135-guitarvocoder

**Talking strings** · Make a string carrier follow speech formants.

![Atlas 135 Talking strings Factory Control editor with Pickup, Decay, Formant and Blend controls](docs/screenshot.png)

[More in Modulation and pitch](https://github.com/offlineartisan/gedk-atlas#modulation-and-pitch) · [Browse all 150 plugins](https://github.com/offlineartisan/gedk-atlas)

## Background

Built from [duncanwold/GuitarVocoder](https://github.com/duncanwold/GuitarVocoder) (MIT) as a real-time stereo CLAP and VST3 plugin (Audio Effect) with an embedded software-rendered Factory Control UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

Upstream project description — Dedicated talking-guitar cross-synthesis vocoder imprinting mic voice onto guitar carrier

## Download

Choose a format from [GitHub Releases](https://github.com/offlineartisan/atlas-135-guitarvocoder/releases). Extract the archive and copy the entire file or bundle to the folder shown. Rescan in your host.

| Platform | CLAP | VST3 |
|---|---|---|
| Linux x86-64 | `~/.clap/` | `~/.vst3/` |
| macOS Apple silicon | `~/Library/Audio/Plug-Ins/CLAP/` | `~/Library/Audio/Plug-Ins/VST3/` |

The [complete VST3 suite](https://github.com/offlineartisan/gedk-atlas/releases) includes this device. Install either the suite or individual VST3s to avoid duplicate class IDs. The Mac builds are ad hoc signed and unnotarized. Gatekeeper may block downloaded bundles.

## Editor

The **Factory Control** panel uses GEDK’s native controls. Drag vertically to adjust a macro, hold Shift for finer changes, scroll to step, or right-click to restore its default.

## Build from Source

Use the [Atlas 0.5 build kit](https://github.com/offlineartisan/gedk-atlas/tree/659b10b50d8a095da327afb5d6cd53f6c7f653f0/build-kit) with Rust 1.95+ and Python 3.9+. From this checkout, run

```bash
git clone https://github.com/offlineartisan/gedk-atlas.git ../gedk-atlas
git -C ../gedk-atlas checkout --detach 659b10b50d8a095da327afb5d6cd53f6c7f653f0
bash ../gedk-atlas/build-kit/build.sh .
```

The helper builds both formats in `dist/` using the pinned GEDK sources and dependencies.

## Built With

- [GEDK](https://github.com/offlineartisan/gedk) provides Rust DSP and UI controls.
- [Project credits](NOTICES.md) and [adapter licenses](ADAPTER-NOTICES.md)
