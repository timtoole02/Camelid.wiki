# Installation & Platforms

> Every way to install Camelid, what each platform gets, how acceleration is selected, and how to build it yourself.

**Contents**

- [Distribution matrix](#distribution-matrix)
- [Desktop app](#desktop-app)
- [Engine archives](#engine-archives)
- [Acceleration](#acceleration)
- [Build from source](#build-from-source)
- [Where things live](#where-things-live)
- [Updating](#updating)

## Distribution matrix

| Platform | Distributions | Acceleration | Notes |
|---|---|---|---|
| **Windows x86_64** | Desktop installer (signed, per-user), portable ZIP, engine archive | CUDA on validated paths; CPU fallback | CUDA runtime bundled with the installer; an NVIDIA driver is still required |
| **macOS Apple Silicon** | Desktop DMG, engine archive | Metal and CPU | macOS 12+; the DMG is ad-hoc signed, not notarized |
| **Linux x86_64** | Engine archive | CUDA compiled into the default build; CPU fallback | No desktop bundle |

The desktop app is an add-on that wraps the same engine binary as a sidecar — it changes no engine behavior. See [`camelid-desktop/README.md`](https://github.com/timtoole02/Camelid/blob/main/camelid-desktop/README.md) and decision D11 in [`DECISIONS.md`](https://github.com/timtoole02/Camelid/blob/main/docs/architecture/DECISIONS.md).

## Desktop app

### Windows

```powershell
irm https://raw.githubusercontent.com/timtoole02/Camelid/main/scripts/get-desktop-windows.ps1 | iex
```

Installs per user, bundles the CUDA runtime, and is code-signed. Requires the **WebView2 runtime** — preinstalled on current Windows 10/11; the Tauri bundle ships the bootstrapper if it is missing. In-place upgrades are supported; see the desktop README for the upgrade and signing details.

### macOS

```bash
curl -fsSL https://raw.githubusercontent.com/timtoole02/Camelid/main/scripts/get-desktop-macos.sh | bash
```

Downloads `camelid-desktop-macos-arm64.dmg`, verifies its published SHA-256, installs `/Applications/Camelid Desktop.app`, and launches it. No toolchain required. Pin a version by passing a tag:

```bash
curl -fsSL https://raw.githubusercontent.com/timtoole02/Camelid/main/scripts/get-desktop-macos.sh | bash -s -- v0.4.5
```

> [!WARNING]
> The macOS bundle is **ad-hoc signed and not notarized**. A DMG downloaded in a browser gets a quarantine attribute and Gatekeeper blocks the first launch — approve it under **System Settings → Privacy & Security** (macOS 12: **System Preferences → Security & Privacy → General**), or run `xattr -cr "/Applications/Camelid Desktop.app"`. The install script sidesteps this entirely, because command-line downloads carry no quarantine attribute.

**From source**, on an Apple Silicon Mac with Xcode Command Line Tools, Rust, and Node.js 22:

```bash
./scripts/install-macos-desktop.sh
```

This builds the frontend, release engine, app bundle, and DMG; cleanly closes any running instance; installs to `/Applications`; verifies the ad-hoc signature; and launches. It uses `sudo` only when `/Applications` is not writable.

## Engine archives

Portable engine archives for all three platforms are attached to the [latest release](https://github.com/timtoole02/Camelid/releases/latest). The web UI is baked into the binary, so an archive is self-contained.

```bash
# macOS (Apple Silicon)
curl -L https://github.com/timtoole02/Camelid/releases/latest/download/camelid-macos-arm64.tar.gz | tar -xz
cd camelid-macos-arm64
xattr -d com.apple.quarantine ./camelid 2>/dev/null || true
./camelid pull tinyllama
./camelid serve --model models/tinyllama-1.1b-chat-v1.0.Q8_0.gguf
```

Linux x86_64 uses `camelid-linux-x86_64.tar.gz`; Windows ships a portable ZIP. Check the release page for the exact asset names on the version you want.

## Acceleration

Camelid selects an execution lane automatically and reports what it picked. `GET /api/capabilities` exposes the live `execution_plan` — `selected_backend`, `prefill_path`, `decode_path` — so you can always confirm which lane a request actually ran on.

| Lane | Where | How it is chosen |
|---|---|---|
| **Metal (GPU-resident)** | macOS Apple Silicon | Auto-selected when a Metal device is present. Q8_0 weights are mapped for the GPU to read in place rather than read-and-copied, so reloads are quick and peak memory stays lower. |
| **CUDA (GPU-resident)** | Windows x86_64, Linux x86_64 | Compiled into the default build on both; from-scratch NVRTC kernels, no vendored llama.cpp. Weights upload once and cache across requests. `--gpu auto\|on\|off` controls it. |
| **CPU** | Everywhere | The correctness reference, and the fallback whenever a GPU lane is unavailable or a row is not admitted to it. |

> [!IMPORTANT]
> **A GPU lane is validated per row, per recorded GPU.** CUDA parity evidence names the exact GPU, driver, and CUDA version it was recorded on — f32 reduction order is GPU-specific, so other cards are not covered by those bundles. Compiling the CUDA path into a build is a build-wiring fact, not a support claim. Read [[Compatibility & Evidence]] before relying on a specific GPU/model/quant combination.

Contexts beyond a card's VRAM-sized resident KV cap fall back to CPU per-token by design. Larger rows can use an automatic VRAM + host-RAM offload split, where some layers stay resident and the rest stream from system RAM each token, computing on the GPU with identical math.

For a bit-exact, reduction-order-stable CPU run (the whole GPU fast stack forced off):

```bash
camelid serve --model <gguf> --deterministic
```

## Build from source

```bash
git clone https://github.com/timtoole02/Camelid.git
cd Camelid
(cd frontend && npm ci && npm run build)
cargo build --release --locked --bin camelid
```

**Prerequisites:** the toolchain pinned in [`rust-toolchain.toml`](https://github.com/timtoole02/Camelid/blob/main/rust-toolchain.toml) (currently Rust 1.95.0) and Node.js with npm for the frontend. On Ubuntu hosts that expose an older distro `cargo` on `/usr/bin`, either `source "$HOME/.cargo/env"` first or run `scripts/with-rustup-cargo.sh build`.

CUDA is compiled into the default build on Windows and x86_64 Linux. Other targets opt in:

```bash
cargo build --release --features cuda
```

macOS uses Metal and needs no feature flag.

See [[Contributing & Validation]] for the full validation gate and [`docs/CONTRIBUTOR_QUICKSTART.md`](https://github.com/timtoole02/Camelid/blob/main/docs/CONTRIBUTOR_QUICKSTART.md) for the shortest safe development path.

## Where things live

**Models.** `camelid pull` downloads into `./models`. The models directory is resolved as the first existing of `<exe dir>/models` or `./models`, and can be overridden:

```bash
camelid serve --models-dir /path/to/gguf --model my-model.gguf
```

or with `CAMELID_MODELS_DIR`. That directory is what the Models page scans (`/api/models/local`), the target for catalog downloads, and the fallback base for *relative* model paths sent to the load endpoints. Absolute paths, and relative paths that resolve against the working directory, are used as given.

The desktop app keeps models in an Application Support directory that survives updates and reinstalls.

**Recommended practice:** keep local GGUFs out of version control, and use stable local paths during validation so commands and artifacts stay reproducible.

## Updating

- **Desktop, Windows:** re-run the install command; in-place upgrades are supported.
- **Desktop, macOS:** re-run the install command. Models and settings are preserved.
- **Engine archive:** download the new archive and replace the binary. Your `models/` directory is untouched.

---

Next: [[Quick Start]] · [[Model Catalog]] · [[Configuration & Deployment]]
