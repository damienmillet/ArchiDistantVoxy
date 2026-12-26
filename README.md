# ArchiDistantVoxy

Server → client LOD (Level Of Detail) streaming plugin for the [Pumpkin](https://github.com/Pumpkin-MC/Pumpkin) Minecraft server (Rust).

- **Phase 1**: **Distant Horizons 3.3.x** clients (network protocol no. 16).
- **Phase 2** (optional): **Voxy + LOD Server Support (LSS)** clients.

Full specification (scope, architecture, milestones, acceptance criteria, risks, decisions): [SPEC.md](SPEC.md).

## Workspace layout

| Crate | Description |
|---|---|
| `crates/lod-core` | Pure-Rust DH protocol 16 codec, LOD section (DTO) builder, two-level LOD cache (RAM LRU + persistent `BlobStore`, SQLite via the `sqlite` feature), transfer queue and bandwidth throttling. Fully unit-tested, no Pumpkin dependency. |
| `crates/archidistantvoxy` | Native Pumpkin plugin (`.so`/`.dll`/`.dylib`): handshake, session handling, custom-payload dispatch on `distant_horizons:msg`, per-player throttled transfers, persistent LOD cache at `plugins/data/archidistantvoxy/lod-cache.db`. |

## Pinned Pumpkin version

`0.3.1+26.4.1-26.70` (see `crates/archidistantvoxy/Cargo.toml`). Pumpkin has no stable API yet; every release of this project is built and validated against this exact tag.

## Download & install

CI builds and uploads a single prebuilt binary: **`archidistantvoxy-linux-arm64`** (`libarchidistantvoxy.so`, for Raspberry Pi 3/4/5 and other ARM64 Linux boards).

Grab it from *Actions → Release artifacts → latest successful run → Artifacts*, or from the [GitHub releases](https://github.com/damienmillet/ArchiDistantVoxy/releases) when a tag is published.

> **Other platforms** (linux x86_64, windows x86_64, macos arm64) are **not built by CI**. See [Building for other platforms](#building-for-other-platforms) below to compile them yourself — the plugin binary must always match the **server's** architecture, not the client's.

### Server setup

1. **Get Pumpkin** `0.3.1+26.4.1-26.70` (from [Pumpkin's releases](https://github.com/Pumpkin-MC/Pumpkin/releases), tag matching the pin) and run it once so the configs are generated, then stop it.
2. **Install the plugin**: drop `libarchidistantvoxy.so` into the server's `plugins/` folder. Native plugins load by extension; the plugins system is enabled by default (`[plugins] enabled = true` in the advanced configuration).
3. **Client setup**: vanilla Minecraft (26.4.1–26.70 supported by the pin) + **Distant Horizons 3.3.4** only. DH is the only tested path; Voxy answers its handshake but gets `NOT_GENERATED` for now.
4. **Join the server** and look at the horizon: DH should display distant terrain you never explored, filled progressively under the per-player throttle (defaults 500 KB/s for 2 minutes, then 200 KB/s).
5. **Check the logs**: `archidistantvoxy` target lines show the session init, config, requests and generations; `/lod status` in-game reports the cache hit-rate and queues; `/lod pregen 64` pre-fills around spawn.
6. **Restart the server** and confirm in the log that sections come from the persistent cache (`plugins/data/archidistantvoxy/lod-cache.db`) without regeneration.

Known first-run caveats: a section's first request pays the generation cost (~seconds per 64×64 section, off the tick); terrain divergence from vanilla rendering is expected to be minor but is exactly what this recette validates.

## Building

```bash
cargo test -p lod-core                              # protocol + throttling unit tests
cargo build -p archidistantvoxy --release           # produces the native plugin for the host target
```

Notes:

- The plugin depends on `pumpkin-core` **renamed to `pumpkin`**: the `#[plugin_impl]` macro emits `pumpkin::plugin::*` paths.
- `pumpkin-data` is a ~88 MB generated crate; building the plugin needs a machine with ≥ 8 GB RAM (or CI). Disable debug info (`CARGO_PROFILE_DEV_DEBUG=0`) to reduce rustc memory usage.
- The built library goes into the server's `plugins/` directory (native loader, enabled in Pumpkin's plugin config).

### Building for other platforms

CI only produces the **linux-arm64** binary. To build for another target, cross-compile on your machine or use a matching runner:

| Target | Triple | Output | Command |
|---|---|---|---|
| Linux x86_64 | `x86_64-unknown-linux-gnu` | `libarchidistantvoxy.so` | `cargo build -p archidistantvoxy --release --target x86_64-unknown-linux-gnu` |
| Linux ARM64 | `aarch64-unknown-linux-gnu` | `libarchidistantvoxy.so` | `cargo build -p archidistantvoxy --release --target aarch64-unknown-linux-gnu` |
| Windows x86_64 | `x86_64-pc-windows-msvc` | `archidistantvoxy.dll` | `cargo build -p archidistantvoxy --release --target x86_64-pc-windows-msvc` |
| macOS ARM64 | `aarch64-apple-darwin` | `libarchidistantvoxy.dylib` | `cargo build -p archidistantvoxy --release --target aarch64-apple-darwin` |

You will need the corresponding Rust target installed (`rustup target add <triple>`) and, for cross-compilation, the appropriate linker/toolchain for the target OS.

## Status

- **M0 (spike)**: done — handshake messages (init/config/level-init/session-config/reject/close) round-trip tested in `lod-core`; plugin wires `PlayerCustomPayloadEvent` to the DH channel.
- **M1 (MVP)**: done — persistent SQLite LOD cache (survives restarts, per-dimension), two-level RAM LRU cache, per-player throttled fragmented transfers, cancel support, update-only requests answered by timestamp comparison, clean refusal of unsupported protocols.
- **M2 (on-demand generation)**: in progress — incremental terrain capture, on-demand distant section generation via `pumpkin-world`'s `generate_single_chunk`, sampling of block states/biomes/heightmaps into DH materials, served through the throttled transfer queue on the Tokio blocking pool.
- **M3 (operations)**: done — `/lod status`, `/lod pregen <radius>`, `/lod resend <player>`, `/lod purge-cache`, permissions `lod.admin` / `lod.pregen`; block place/break invalidation with configurable policy (`immediate`/`periodic`/`disabled`); TOML config at `plugins/data/archidistantvoxy/config.toml`.
- **M4 (LSS/Voxy, minimal)**: done (protocol) — LSS wire protocol v20 ported in `lod-core::lss` (MIT © 2026 VoX, compatible with GPL-3.0); plugin routes `lss:*` channels and completes the v20 handshake. **Known gap**: batch requests currently answer `NOT_GENERATED` — per-chunk column encoding (16×16) still needs to be wired to the 64×64 DH cache, and real-client Voxy validation is pending.

## License

GPL-3.0-or-later (see [LICENSE](LICENSE)). The LodBuilder and protocol logic are ported from [DH Support](https://gitlab.com/distant-horizons-team/distant-horizons-server-plugin) (GPLv3+), which makes this project GPLv3 as a derivative work.
