# atlas-062-tsumiki

**Split tuning** · Play custom divisions and Scala tunings.

![Atlas 062 Split tuning CLAP editor with Division, Degree, FM and Pulse controls](docs/screenshot.png)

[More in MIDI and tuning](https://github.com/offlineartisan/gedk-atlas#midi-and-tuning) · [Browse all 150 plugins](https://github.com/offlineartisan/gedk-atlas)

## Background

Built from [mino-ri/Tsumiki](https://github.com/mino-ri/Tsumiki) (MIT) as a real-time stereo CLAP plugin (Instrument / Synth) with an embedded software-rendered Arcade Phosphor UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

Upstream project description — Microtonal virtual-analog / FM synthesizer (C# NativeAOT)

## Download (Linux & macOS CLAP)

Prebuilt CLAP binaries are published on the [Releases](https://github.com/offlineartisan/atlas-062-tsumiki/releases) page:

- **Linux (`x86_64`)**: `atlas-062-tsumiki-linux-x86_64.clap.tar.gz` — extract `atlas-062-tsumiki.clap` to `~/.clap/`
- **macOS (`arm64`)**: `atlas-062-tsumiki-macos-arm64.clap.tar.gz` — extract `atlas-062-tsumiki.clap` bundle to `~/Library/Audio/Plug-Ins/CLAP/`

## Build from Source

Requires Rust (edition 2024) and [GEDK](https://github.com/offlineartisan/gedk):

```bash
ATLAS_DEVICE_ID=62 cargo build --release --no-default-features --features clap
```

On Linux, copy `target/release/libatlas_062_tsumiki.so` to `atlas-062-tsumiki.clap`.
On macOS, package `target/release/libatlas_062_tsumiki.dylib` into `atlas-062-tsumiki.clap/Contents/MacOS/atlas-062-tsumiki`.

## Built With

- **[GEDK](https://github.com/offlineartisan/gedk)** — Rust audio DSP and UI toolkit
- Upstream attribution and third-party notices: [NOTICES.md](./NOTICES.md)
