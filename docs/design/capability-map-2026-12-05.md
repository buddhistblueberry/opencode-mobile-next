# Capability map: Termux and native engine

Status: proposed
Date: 2026-12-05
Fork: `buddhistblueberry/opencode-mobile-next`

Decision from the owner: ship **both** phone options, so users choose. Termux for a small APK, bundled native engine for no-Termux setup.

## Modules

| ID | Capability | Issue | Depends on | Size |
|---|---|---|---|---|
| M3 | Preflight policy: try-anyway, per-engine RAM floor, ABI and space | #3 | none | S |
| M1 | Termux guided connect: install and serve commands, address/password editor | #1 | M3 for the floor | S |
| M2 | Bundled native engine: ship the bionic binary, start and stop its server | #2 | M3, M1 shares the server editor | L |

## Build order

1. **M3** — small, shared by both engines, no new permissions.
2. **M1** — cheap path, proves the server editor and profile rules.
3. **M2** — largest, adds 192 MB to the APK and a new process lifecycle.

M1 and M2 are independently shippable. M2 does not block M1.

## Shared rules

- Plain HTTP only to loopback.
- The app's managed port stays reserved for the built-in Linux server.
- Each engine gets a distinct port: Termux `4097`, native `4098`.
- No root, no proot for either path.
- No upstream PRs; this fork is independent.

## Module specs

- M3: `docs/design/ram-gate-2026-12-05.md` (to write)
- M1: `docs/design/termux-support-2026-12-05.md` (rev 2, proposed)
- M2: `docs/design/native-engine-2026-12-05.md` (proposed)
