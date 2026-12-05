# Spec: Termux support via opencode-bionic — V1

Status: proposed (rev 2)
Date: 2026-12-05
Fork: `buddhistblueberry/opencode-mobile-next` (independent; no upstream PRs)
Issue: [#1](https://github.com/buddhistblueberry/opencode-mobile-next/issues/1)

## Objective

Let a user run OpenCode on the phone inside Termux, using the native Bionic build from `bd-loser/opencode-bionic`, and connect this app to it as an ordinary OpenCode 2 server.

This restores a phone engine choice removed in 2.1.5, with no proot and no glibc.

## Background

- 2.1.5 removed the Termux integration (commit `2245cd5`, 2026-11-07). The old code was Flutter and is not in the native tree.
- Native 3.x runs agents on the phone only through built-in Ubuntu (proot), or connects to a computer.
- `bd-loser/opencode-bionic` is MIT, aarch64 only, Android 10+. It publishes package `opencode` from a signed apt repo, tracks upstream (stable `2.4.5` on 2026-12-05), and provides `opencode serve`.
- The app accepts OpenCode 2 over plain HTTP when the host is loopback (`docs/ubuntu-host.md`).
- The app's server editor takes address, username and secret (`ServerEditorInput` in `ServerEditorPort.kt`).

## Correction from device testing (2026-12-05)

The pairing route does not work:

- The app's pairing inbox expects the payload printed by `opencode2 pair`.
- The bionic build has no `opencode2` command. Its `opencode pair` output is not accepted.
- What works: `opencode serve`, then add the printed address and password in the app's normal server editor.

V1 therefore uses **manual address entry**, not pairing.

## Assumptions

1. The server editor accepts `http://127.0.0.1:4097` with username `opencode` and the password printed by `opencode serve`. User confirmed the address route works.
2. Termux can keep `opencode serve` alive while the user switches to this app, with battery unrestricted and `termux-wake-lock`.
3. Phase A needs no Android permission and no Termux package query.

## Approaches considered

| Approach | What it does | Cost | Trade-off |
|---|---|---|---|
| A. Guided address connect | Docs, a Termux card, install and serve commands, address/password entry, probe | Small | No start/stop automation; user copies the password |
| B. Managed bridge | `RUN_COMMAND` starts, stops and reports the server | Large | Needs `com.termux.permission.RUN_COMMAND` and `allow-external-apps=true` |
| C. Docs only | One page under `docs/` | Smallest | No discovery in the app |

**Decision: A for V1, B deferred.** B still needs a manual Termux property change, so it does not remove the hard step. A proves the connection first.

## V1 behavior

1. Phone setup offers a **Termux** option next to built-in Linux and computer.
2. The Termux page shows, with copy buttons:
   - install one-liner from `bd-loser/opencode-bionic`;
   - `opencode serve --hostname 127.0.0.1 --port 4097`.
3. The page explains: keep Termux running, set battery unrestricted, run `termux-wake-lock`.
4. The page says to copy the password that `opencode serve` prints.
5. **Open server editor** prefills address `http://127.0.0.1:4097` and username `opencode`; the user pastes the password.
6. **Check connection** uses the existing connection check.
7. The saved profile is labelled `Termux` and behaves as an ordinary server. It must not be classified as the built-in phone server.

Do not show or depend on pairing for this path.

## Non-goals

- Pairing code support for the bionic build.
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
| `native/feature/servers/src/commonMain/.../presentation/ServerEditorViewModel.kt` | Prefill address, username and label |
| `native/feature/servers/src/commonMain/.../presentation/ServerEditorPort.kt` | Existing editor input; reuse, no new credential storage |
| `native/ui/words` + `native/tools/strings` | New copy and translations |
| `docs/termux-bionic.md` | User guide |
| `docs/design/termux-support-2026-12-05.md` | This spec |

## Code style

Follow surrounding Kotlin: features arrange kit parts from `native/ui/kit*`, no direct drawing in a feature, `StateFlow` out and suspend commands returning `Outcome` in.

## Testing strategy

- Unit tests: port rule (`4097` is not the managed phone port), loopback-only address validation, editor prefill values.
- Desktop UI tests: Termux page renders both commands and the password hint; the button opens the editor prefilled.
- Device check: fresh Termux, install from the bionic repo, serve on 4097, add address and password, send one prompt, approve one command, restart the app and reconnect.

## Boundaries

- **Always:** loopback only for plain HTTP; strings through the pipeline; tests named `B-AREA-NNN what it proves`.
- **Ask first:** any new Android permission, `RUN_COMMAND`, CI workflow changes, a new dependency.
- **Never:** root, proot, silent package installs, upstream PRs or pushes.

## Success criteria

1. A user with Termux and `opencode` from the bionic repo connects through address, username and password in four steps or fewer.
2. The saved profile is labelled `Termux`, survives an app restart, and reconnects.
3. A server on `127.0.0.1:4097` is not treated as the built-in phone server.
4. V1 adds no Android permissions and no pairing dependency.
5. The guide works copy-paste on a fresh Termux install.

## Out of scope (deferred)

- Phase B: `RUN_COMMAND` start, stop and status.
- Pairing support for the bionic build.
- Automatic install or upgrade of `opencode`.
- Termux:API integration.
- AI Team on Termux.
- Importing old Termux-era profiles.

## Open questions

1. Is Phase B wanted in V1, or is guided connect enough?
2. Keep port `4097`, or another number?
3. Show the Termux card always, or only when Termux is installed?
4. Label the profile `Termux` or `opencode-bionic`?
5. Ship the apt one-liner, or link the bionic README only?
