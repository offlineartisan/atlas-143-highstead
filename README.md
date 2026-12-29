# atlas-143-highstead

**Variable state** · Sweep a pair of detuned oscillators through a state-variable filter.

![Atlas 143 Variable state CLAP editor with Pulse, Sweep, Notch and Resonance controls](docs/screenshot.png)

[More in Bass and leads](https://github.com/offlineartisan/gedk-atlas#bass-and-leads) · [Browse all 150 plugins](https://github.com/offlineartisan/gedk-atlas)

## Background

Built from [idlefoundry/highstead](https://github.com/idlefoundry/highstead) (Apache-2.0) as a real-time stereo CLAP plugin (Instrument / Synth) with an embedded software-rendered Arcade Phosphor UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

Upstream project description — Sibling to CA-72: SPICE circuit-modeled Oberheim SEM ('Highstead CA-74') in Rust

## Download (Linux & macOS CLAP)

Prebuilt CLAP binaries are published on the [Releases](https://github.com/offlineartisan/atlas-143-highstead/releases) page:

- **Linux (`x86_64`)**: `atlas-143-highstead-linux-x86_64.clap.tar.gz` — extract `atlas-143-highstead.clap` to `~/.clap/`
- **macOS (`arm64`)**: `atlas-143-highstead-macos-arm64.clap.tar.gz` — extract `atlas-143-highstead.clap` bundle to `~/Library/Audio/Plug-Ins/CLAP/`

## Build from Source

Requires Rust (edition 2024) and [GEDK](https://github.com/offlineartisan/gedk):

```bash
ATLAS_DEVICE_ID=143 cargo build --release --no-default-features --features clap
```

On Linux, copy `target/release/libatlas_143_highstead.so` to `atlas-143-highstead.clap`.
On macOS, package `target/release/libatlas_143_highstead.dylib` into `atlas-143-highstead.clap/Contents/MacOS/atlas-143-highstead`.

## Built With

- **[GEDK](https://github.com/offlineartisan/gedk)** — Rust audio DSP and UI toolkit
- Upstream attribution and third-party notices: [NOTICES.md](./NOTICES.md)
