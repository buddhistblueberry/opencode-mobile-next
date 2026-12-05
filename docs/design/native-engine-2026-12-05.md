# Spec: Bundled native OpenCode engine — M2

Status: proposed
Date: 2026-12-05
Fork: `buddhistblueberry/opencode-mobile-next` (independent; no upstream PRs)
Issue: [#2](https://github.com/buddhistblueberry/opencode-mobile-next/issues/2)
Map: `docs/design/capability-map-2026-12-05.md`

## Objective

Ship the native Bionic OpenCode build from `bd-loser/opencode-bionic` inside the APK, start it as a local server, and let the app connect to it. No Termux, no proot, no Ubuntu.

This is the second phone option. The Termux path stays (issue #1).

## Verified facts

Release `v2.4.5`, checked 2026-12-05:

- MIT license.
- `opencode` raw binary: 201,132,296 bytes.
- `opencode_2.4.5_aarch64.deb`: 71,235,564 bytes.
- `SHA256SUMS` provided.
- aarch64 only, Android 10 or newer.
- `opencode serve` starts the server. `OPENCODE_SERVER_PASSWORD` sets a fixed password.
- Self-contained Bun runtime; no proot.

## Constraint: exec on modern Android

The app targets SDK 36. Android 10+ forbids executing a file from the app's writable data directory for apps targeting API 29+.

Therefore:

- The binary must ship in the APK as a native library: `libopencode.so` under `jniLibs/arm64-v8a/`.
- The app runs it from `applicationInfo.nativeLibraryDir`.
- `android:extractNativeLibs="true"` and `useLegacyPackaging = true`, so the file exists on disk and is executable.
- Downloading the binary later and running it from app storage is not possible on this target SDK.

## Design

### Packaging

- New module: `native/android/nativeengine` (Android library) plus a Gradle task that fetches and verifies the pinned binary at build time.
- Pin `OPENCODE_BIONIC_VERSION = 2.4.5` and its SHA-256. CI fails on mismatch.
- Only the `arm64-v8a` variant carries the library. Other ABIs build without M2.
- Update `THIRD_PARTY_NOTICES.md` and `LICENSES/` for the bundled binary.

### Runtime

- Foreground service, same lifecycle rules as `BuiltinServerService`.
- Command: `<nativeLibraryDir>/libopencode.so serve --hostname 127.0.0.1 --port 4098`.
- Environment: `HOME` and `XDG_*` under app storage, dedicated engine directory.
- Password: the app generates a secret and passes `OPENCODE_SERVER_PASSWORD`. No stdout parsing.
- Username: `opencode`.
- Health check before saving the profile.
- Stop on user action, on engine switch, and on app exit policy.

### Shell and tools

The engine is one child process of the app. There is no separate shell binary inside the app.

When the agent runs a command, it starts `sh`/`bash` from the engine's `PATH`, with the engine's `HOME` and working directory. The app's own terminal screen is separate and does not host that shell.

The `full` flavor has no Ubuntu rootfs. Its `PATH` can point at Android's `/system/bin` (toybox: `sh`, `ls`, `cp`, `sed`, `grep`, …), but there is no `git`, `rg`, `node`, `npm` or package manager.

Decision: bundle a minimal userland in the `full` flavor.

| Tool | Approx size | Why |
|---|---|---|
| `ripgrep` static aarch64 | ~5 MB | search |
| `git` | ~15 MB | commits, diffs |
| `busybox` | ~1–2 MB | fills toybox gaps |
| `curl` | ~1 MB | network tasks |

That is roughly +20–25 MB on top of the engine. Node is not needed; the binary carries Bun.

Root and Shizuku are deferred. They are an optional future path for people who need deeper device access, not part of V1. Shizuku does not provide a userland, and root adds risk for no coding benefit.

### Profile

- Managed profile labelled `OpenCode (native)`.
- Must not be treated as the built-in Linux server (`PhoneServerProfile.managedOnPhone`).
- Port `4098` keeps it distinct from Termux `4097` and from the app's own server port.

### Preflight

- Requires Android 10+ and `arm64-v8a`.
- RAM floor `1024 MB` for this engine (issue #3). Built-in Ubuntu keeps `1800 MB`.
- Space check covers the installed library size.

### Engine updates

The bundled binary sits in `nativeLibraryDir`, which is read-only and system-managed. On target SDK 36 the app cannot download a newer binary and execute it from app storage.

Therefore:

- A new engine version arrives **only with a new app release**. The app shows a "bundle" format for the engine, so the size is part of the app download.
- The app can check `bd-loser/opencode-bionic` releases and say "a newer engine is available in a newer app build". It must not download and run it.
- The Termux path updates independently: `pkg upgrade opencode`.
- If independent engine updates become mandatory, the honest route is a separate helper package with a lower target SDK (the Termux pattern), not this bundled path.

App update flow already exists: Settings > This app > Updates.

### Release automation, `full` flavor

We do not rebuild OpenCode. We consume `bd-loser/opencode-bionic` releases.

1. Pin engine version and SHA-256 in `native/engine-pin.json`.
2. A scheduled workflow checks stable releases from `bd-loser/opencode-bionic`.
3. On a newer stable version: download the `.deb` or raw binary, verify `SHA256SUMS`, update the pin, bump the app version code, build `full`, publish a draft release.
4. `lite` rebuilds only on app code changes.
5. The dev channel is ignored; hourly builds would spam releases.
6. Every build is pinned and verified, so the supply chain is explicit.

Cadence: to be decided — every stable engine release, or a periodic check.

## Non-goals

- Replacing the built-in Linux engine.
- Termux control.
- x86_64 emulator support.
- Downloading or updating the engine outside app releases (V1).
- Web UI from the binary; the app is the client.

## Commands

```bash
cd native
./gradlew :android:nativeengine:test
./gradlew :feature:phone:desktopTest
./gradlew :quality:test
```

No local build on this phone. Use GitHub Actions on the fork.

## Project structure

| Path | Role |
|---|---|
| `native/android/nativeengine/` | Process start/stop, environment, health |
| `native/android/nativeengine/src/main/jniLibs/arm64-v8a/libopencode.so` | Pinned binary, fetched at build |
| `native/engine/linuxsetup/.../SetupPreflight.kt` | Per-engine RAM floor |
| `native/feature/phone/` | Setup entry and state |
| `native/feature/servers/` | Reuse the server editor and check |
| `THIRD_PARTY_NOTICES.md`, `LICENSES/` | Attribution |

## Testing strategy

- Unit: preflight floor selection, ABI gate, port rule, env construction.
- Instrumented: start the real binary on an arm64 device, health check, send a prompt, stop, verify no process remains.
- CI: binary checksum verification; APK size report.
- Device: Android 10 and Android 15, low-RAM phone, app restart.

## Boundaries

- **Always:** loopback only; pinned and verified binary; kill the process on stop; notices updated.
- **Ask first:** new permissions, a foreground service type, CI workflow changes, shipping the engine to all variants.
- **Never:** root, proot, unverified downloads, upstream PRs.

## Success criteria

1. On an arm64 Android 10+ phone, the app starts the bundled server with no Termux and no proot.
2. The app connects, sends a prompt and approves a command.
3. Stop leaves no engine process running.
4. A 1024 MB phone can run it; built-in Ubuntu still requires 1800 MB.
5. The APK contains the binary, its SHA-256 is verified in CI, and notices are updated.

## Out of scope (deferred)

- Engine self-update.
- Root and Shizuku integration (optional future).
- Stripping the embedded web UI.
- x86_64 support.
- Running both engines at once.

## Packaging decision: two flavors

Owner decision: publish two builds from the same release.

| Flavor | Contains | ABIs | Size |
|---|---|---|---|
| `full` | Built-in Linux + Termux + native engine | `arm64-v8a` only | roughly +68 MB download, +192 MB installed |
| `lite` | Built-in Linux + Termux | all current ABIs | current APK size |

- Same package name and signing key. Installing `lite` over `full` keeps data but removes the native engine.
- Release notes state which file to download and what is lost when switching.
- Both flavors share the same version code and tag.
- `full` cannot exist for `x86_64`; the bionic binary is aarch64 only.

## Open questions

1. Is +192 MB installed and ~+68 MB download acceptable for the `full` flavor?
2. Keep port `4098`?
4. Password: generated per install, or fixed per profile?
5. Allow engine and built-in Linux profiles side by side, or one phone engine at a time?
