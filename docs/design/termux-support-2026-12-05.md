# Spec: Termux support via opencode-bionic — V1

Status: proposed
Date: 2026-12-05
Fork: `buddhistblueberry/opencode-mobile-next` (independent; no upstream PRs)
Issue: [#1](https://github.com/buddhistblueberry/opencode-mobile-next/issues/1)

## Objective

Let a user run OpenCode on the phone inside Termux, using the native Bionic build from `bd-loser/opencode-bionic`, and use this app as the client.

This restores a phone engine choice that 2.1.5 removed, without proot and without glibc.

## Background

- 2.1.5 removed the Termux integration (commit `2245cd5`, owner decision, 2026-11-07). The old code was Flutter and is not in the native tree.
- Native 3.x runs agents on the phone only through the app's built-in Ubuntu (proot), or connects to a computer.
- `bd-loser/opencode-bionic` is MIT, aarch64 only, Android 10 or newer. It publishes package `opencode` through a signed apt repository, tracks upstream (stable `2.4.5` on 2026-12-05), and provides `opencode serve` and `opencode pair`.
- The app already accepts OpenCode 2 servers over plain HTTP when the host is loopback (`docs/ubuntu-host.md`). Pairing reads the JSON payload printed by `opencode pair` (`PairingPayload.kt`).
- The app treats loopback on its own managed port as the built-in phone server (`PhoneServerProfile.managedOnPhone`). Termux must listen on a different port.

## Assumptions

1. The pairing payload from `opencode pair` in the bionic build matches the payload the app already parses. Must be verified on a device before code changes.
2. Termux can keep `opencode serve` alive while the user switches to this app, with battery unrestricted and `termux-wake-lock`.
3. Phase A needs no Android permission and no Termux package query.

## Approaches considered

| Approach | What it does | Cost | Trade-off |
|---|---|---|---|
| A. Guided connect | Docs, a Termux card, install and serve commands, pairing paste, probe | Small | No start/stop automation |
| B. Managed bridge | `RUN_COMMAND` starts, stops and reports the server | Large | Needs `com.termux.permission.RUN_COMMAND` and `allow-external-apps=true`; Termux setting is manual anyway |
| C. Docs only | One page under `docs/` | Smallest | No discovery in the app; user must know the port and pairing flow |

**Decision: A for V1, B deferred.** B still requires a manual Termux property change, so it does not remove the hard setup step. A proves the connection first.

## V1 behavior

1. Phone setup offers a **Termux** option next to built-in Linux and computer.
2. The Termux page shows, with copy buttons:
   - install one-liner from `bd-loser/opencode-bionic`;
   - `opencode serve --hostname 127.0.0.1 --port 4097`;
   - `opencode pair`.
3. The page explains that Termux must stay running, battery must be unrestricted, and `termux-wake-lock` helps.
4. **Check connection** probes `http://127.0.0.1:4097` with the app's existing connection check.
5. **Paste pairing code** uses the existing pairing inbox.
6. The saved profile is labelled `Termux` and behaves as an ordinary server. It must not be classified as the built-in phone server.

## Non-goals

- Installing or upgrading Termux packages from the app.
- Starting or stopping the Termux server automatically (Phase B).
- Proot, chroot or root.
- Changing the built-in Linux engine.
- Sending anything to the upstream repository.

## Commands

Per `CONTRIBUTING.md`, run only the modules touched:

```bash
cd native
./gradlew :feature:servers:desktopTest
./gradlew :quality:test
./gradlew :tools:strings:test   # when copy changes
```

Do not build on this phone. Use GitHub Actions on the fork.

## Project structure

| Path | Role |
|---|---|
| `native/feature/servers/src/commonMain/.../termux/` | New Termux setup page and view model |
| `native/feature/servers/src/commonMain/.../presentation/` | Connection check reuse |
| `native/ui/words` + `native/tools/strings` | New copy and translations |
| `docs/termux-bionic.md` | User guide |
| `docs/design/termux-support-2026-12-05.md` | This spec |

## Code style

Follow the surrounding Kotlin: features arrange kit parts from `native/ui/kit*`, no direct drawing in a feature, `StateFlow` out and suspend commands returning `Outcome` in.

## Testing strategy

- Unit tests: port rule (4097 is not the managed phone port), address validation (loopback only), pairing payload acceptance.
- Desktop UI tests: the Termux page renders steps and copy actions; disabled state until the connection check passes.
- Device check: fresh Termux, install from the bionic repo, serve on 4097, pair, send one prompt, approve one command, restart the app and reconnect.

## Boundaries

- **Always:** loopback only for plain HTTP; strings through the pipeline; tests named `B-AREA-NNN what it proves`.
- **Ask first:** any new Android permission, `RUN_COMMAND`, CI workflow changes, a new dependency.
- **Never:** root, proot, silent package installs, upstream PRs or pushes.

## Success criteria

1. A user with Termux and `opencode` from the bionic repo connects through the pairing code in four steps or fewer.
2. The saved profile is labelled `Termux`, survives an app restart, and reconnects.
3. A server on `127.0.0.1:4097` is not treated as the built-in phone server.
4. V1 adds no Android permissions.
5. The guide works copy-paste on a fresh Termux install.

## Out of scope (deferred)

- Phase B: `RUN_COMMAND` start, stop and status.
- Automatic install or upgrade of `opencode`.
- Termux:API integration.
- AI Team on Termux.
- Importing old Termux-era profiles.

## Open questions

1. Is Phase B wanted in V1, or is guided connect enough?
2. Keep port `4097`, or another number?
3. Show the Termux card always, or only when Termux is installed?
4. Label the profile `Termux` or `opencode-bionic`?
5. Should the app ship the apt one-liner, or link to the bionic README only?
