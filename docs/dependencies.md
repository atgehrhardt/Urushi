# Dependencies & license policy

**Rule:** build in-house by default. Outside code is allowed only when it is
(a) substantial enough that owning it would be expensive, and
(b) under a **permissive license that allows free commercial use**.

`cargo deny check` enforces the allowlist in `deny.toml`. Each entry below records *why* we accepted the dependency, so we can revisit it later.

## Allowed licenses

MIT, MIT-0, Apache-2.0 (incl. LLVM exception), BSD-2-Clause, BSD-3-Clause, ISC, Zlib, 0BSD, CC0-1.0, Unicode-3.0, Unlicense, BSL-1.0.

`BSL-1.0` is the **Boost Software License** (permissive, OSI-approved). Don't confuse it with **BUSL** (the Business Source License), which is banned.
OFL-1.1 is allowed **for bundled font files only**.

**Never allowed:** GPL, LGPL, AGPL, MPL, EPL, CDDL, SSPL, BUSL, "Commons Clause", or "free for non-commercial use" licenses.
An exception requires an ADR and a matching `exceptions` entry in `deny.toml`.

External programs we *run but do not link or ship* (`git`, `tailscale`) are not dependencies in this sense. They are documented in `docs/architecture.md`.

## Approved Rust crates

| Crate | License | Used by | Why not in-house |
|---|---|---|---|
| `serde` | MIT/Apache-2.0 | core | Standard way to serialize data; writing our own derive macros isn't worth it. |
| `thiserror` | MIT/Apache-2.0 | libraries | Derive macro for error types; zero runtime cost. |
| `uuid` | MIT/Apache-2.0 | core, daemon | Standard UUID type. The daemon generates time-ordered v7 ids. |
| `proptest` *(dev)* | MIT/Apache-2.0 | tests | Property testing with automatic shrinking of failing cases. |
| `tokio` | MIT | daemon, client, mux | Async runtime. Writing our own isn't sensible. |
| `tracing`, `tracing-subscriber` | MIT | daemon, mux | Structured logging. |
| `anyhow` | MIT/Apache-2.0 | binaries only | Error context in `main`. |
| `clap` | MIT/Apache-2.0 | `urushid`, `urushi` | Flag and subcommand parsing with help output. |
| `prost`, `prost-build` | Apache-2.0 | proto | Protobuf code generation and encoding. |
| `protox` | MIT/Apache-2.0 | proto (build) | Pure-Rust `.proto` compiler, so builds don't need `protoc`. |
| `portable-pty` | MIT | mux | PTYs on Unix and Windows ConPTY. Behind the `Pty` trait. |
| `alacritty_terminal` | Apache-2.0 | mux | VT emulation. Behind the `Emulator` trait (ADR 0001). |
| `serde_json` | MIT/Apache-2.0 | daemon | Store document (ADR 0008) and the Tailscale CLI's JSON. |
| `sysinfo` | MIT | daemon | Exact arguments and working directories of pane processes, for restore points (ADR 0013). Reading them ourselves needs `unsafe` FFI on macOS (`KERN_PROCARGS2`) and Windows; `ps` loses argument boundaries. Only the `system` feature; its dependencies (`libc`, `objc2-*`, `windows`, `ntapi`, `memchr`) were already in the tree. |
| `snow` | Apache-2.0/MIT | proto (`lan` feature), so daemon and client | The Noise protocol for LAN connections (ADR 0041). It is small, pure Rust and builds for iOS and Android, unlike a TLS stack with `ring` or `aws-lc`. Writing a Noise handshake ourselves would be cryptography we must not hand-roll. Default features are off, and only ChaCha20-Poly1305, BLAKE2 and Curve25519 are on (`chacha20poly1305`, `blake2`, `curve25519-dalek`, BSD-3; all RustCrypto/dalek, MIT/Apache otherwise). `std` is off because it pulls in `ring`. RUSTSEC-2026-0620 (`curve25519-dalek`'s AVX-512 backend) is ignored in `deny.toml`: `snow` only does x-only X25519, which the advisory leaves out, and we never build with AVX-512 enabled. Drop the ignore once a fixed `curve25519-dalek` reaches `snow`. |
| `getrandom` | MIT/Apache-2.0 | proto (`lan`), daemon | The OS's random numbers, for pairing codes. Already in the tree through `uuid` and `snow`. |
| `if-addrs` | MIT/BSD-3-Clause | daemon | Lists this machine's interface addresses for LAN access (ADR 0041). The alternative is `getifaddrs` and `GetAdaptersAddresses` through `unsafe` FFI on each OS. Its dependencies (`libc`, `windows-sys`) were already in the tree. |
| `rustix` | Apache-2.0 WITH LLVM-exception/Apache-2.0/MIT | daemon (unix) | `getrlimit`/`setrlimit`, to raise the daemon's open-file limit at startup (UR-69, ADR 0052). Calling them ourselves needs `unsafe` FFI. Already in the tree through `alacritty_terminal` and `tempfile`, at the same version; only the `std` and `process` features. |
| `tempfile` *(dev)* | MIT/Apache-2.0 | tests | Temp dirs for git and daemon tests. |
| `winit` | Apache-2.0 | app | Windowing and input on all five platforms. |
| `android-activity` | MIT/Apache-2.0 | android (via winit's `android-native-activity` feature) | The `NativeActivity` glue: lifecycle, input queue, content rect. |
| `jni` | MIT/Apache-2.0 | android | Calls the `InputMethodManager` to open and close the soft keyboard (ADR 0042). Already in the tree through `android-activity`, at the same version. Hand-written JNI would be the same calls through raw `unsafe` function tables. |
| `wgpu` | MIT/Apache-2.0 | render | One GPU API over Metal, Vulkan, DX12 and GLES. |
| `cosmic-text` | MIT/Apache-2.0 | ui, render | Text shaping and rasterization (swash, fontdb). |
| `accesskit`, `accesskit_winit` | MIT/Apache-2.0 | ui, app | Screen reader support on every platform. |
| `bytemuck` | MIT/Apache-2.0/Zlib | render | Safe casts of vertex data to bytes. |
| `pollster` | MIT/Apache-2.0 | render | Blocks on wgpu's async setup calls. |
| `arboard` | MIT/Apache-2.0 | app (desktop) | System clipboard. Its Windows backend pulls in `clipboard-win` (BSL-1.0, Boost). |
| `image` | MIT/Apache-2.0 | daemon | Decoding attached PNG, JPEG, GIF and WebP images into thumbnails (ADR 0016). Image codecs are large and security-sensitive; not ours to write. Only the `png`, `jpeg`, `gif` and `webp` features, under `image::Limits`. Pulls in `png`, `fdeflate`, `flate2`/`miniz_oxide`, `zune-jpeg`/`zune-core`, `gif`/`weezl`, `image-webp`, `moxcms`/`pxfm` (all MIT, Apache-2.0, Zlib or BSD-3-Clause). |
| `notify-rust` | MIT/Apache-2.0 | app (desktop) | System notifications when an agent finishes or waits (ADR 0017). macOS (`mac-notification-sys`, MIT, compiles a small Objective-C file), Linux (`zbus`, MIT, pure-Rust D-Bus; feature `z`, never `d`/libdbus) and Windows (WinRT toasts) differ entirely; shelling out to `osascript` would show notifications as Script Editor's. Its `zbus` 6 sits next to the `zbus` 5 that `rfd`'s portal uses (a duplicate-version warning, not an error). |
| `rfd` | MIT | app (desktop) | Native folder and file pickers (adding repos, attaching files). Built with `xdg-portal` and `wayland` only; never enable `gtk3` (LGPL). |

## Tools

| Tool | License | Purpose |
|---|---|---|
| `cargo-deny` | MIT/Apache-2.0 | License, advisory and source audit |
| `buf` | Apache-2.0 | Protobuf lint and breaking-change checks |
| Android SDK build-tools (`aapt2`, `zipalign`, `apksigner`) and NDK (clang, `llvm-strip`) | Android SDK License (build tools; not shipped) | `scripts/build-android.sh` links, packages and signs the APK without Gradle. CI uses the copies preinstalled on GitHub's Ubuntu runners. |
| Xcode (`xcrun simctl`, `codesign`) | Apple system tools | `scripts/bundle-ios.sh` and `scripts/bundle-macos.sh` assemble the bundles without an `.xcodeproj` and ad-hoc sign the macOS and simulator ones. |
| `swift` + AppKit, `iconutil` | Apple system tools | `scripts/render-icons.swift` draws the app icon SVG (AppKit reads SVG on macOS 13+) and builds the `.icns`. Chosen over `rsvg-convert` (librsvg is LGPL) and `resvg` (MPL-2.0). The outputs are committed, so builds don't run it. |

## Assets

| Asset | License | Purpose |
|---|---|---|
| JetBrains Mono (Regular, Bold, Italic, Bold Italic) | OFL-1.1 (`assets/fonts/JetBrainsMono-OFL.txt`) | Terminal font |
| Inter 4.1 (Regular, Medium, SemiBold, Italic, SemiBold Italic) | OFL-1.1 (`assets/fonts/Inter-OFL.txt`) | UI font. The italic faces draw italic text in formatted thread notes (ADR 0058); they come from the same release as the others. |
| App icon and logo (`assets/icon/`) | Ours | Designed for Urushi; see `docs/platforms.md`. |
| Jira and GitHub marks (`assets/brands/*.svg`, from [Simple Icons](https://simpleicons.org) 16.35.0) | CC0-1.0 (the icon set); the marks are their owners' trademarks | A thread card's links to its Jira issue and pull request (ADR 0036). Used only to point at the brand's own pages, as [Atlassian's](https://atlassian.design/foundations/logos/) and [GitHub's](https://github.com/logos) guidelines allow; Simple Icons' disclaimer asks users to follow them. Rendered to white masks (`*-48.rgba`) by `scripts/render-icons.swift` and tinted by the app. Drawing our own look-alikes would be no less a use of the marks. |

## Written in-house instead of depending on a crate

| Need | Where | Why |
|---|---|---|
| Slugs / branch-name validation | `urushi-core::naming` | ~100 lines, and has to match our git ref rules exactly. |
| Per-OS data directories and socket paths | `urushi-proto::platform` | A few env-var lookups don't need a dependency. |
| Workspace persistence | `urushi-daemon::store` | One atomically-written JSON file; SQLite would add a C dependency (ADR 0008). |
| Git integration | `urushi-daemon::git` | We run the user's `git` binary; libgit2 is GPL with a linking exception (ADR 0004). |
| Tailscale integration | `urushi-daemon::tailscale` | We read the installed CLI's JSON output; nothing is linked (ADR 0005). |
| Key encoding (xterm) | `urushi-mux::keys` | A small table that depends on terminal modes. |
| HTTPS client | `urushi-daemon::http` | We run the system's `curl` with the request as a config on stdin; a TLS stack would be a large tree, and `webpki-roots` isn't on our license allowlist (ADR 0021). |
| Base64, percent-encoding | `urushi-daemon::http` | A few lines each, for Basic auth and query strings. |
| Atlassian Document Format ⇄ text | `urushi-daemon::jira::adf` | Only plain-text reading and paragraph writing are needed. |
| Markdown for thread notes | `urushi-core::markdown` | ~300 lines. We need per-line byte ranges of the source with the markup as spans, plus edits for the formatting controls, which document parsers such as pulldown-cmark don't give (ADR 0058). |
