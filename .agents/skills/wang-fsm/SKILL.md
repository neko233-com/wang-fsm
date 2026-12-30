---
name: wang-fsm
description: "Build guarded deterministic finite-state transitions with priorities and audit log."
---

<!-- wang-library-agent-skill:v1 -->
# wang-fsm

Use the exact package API, not a guessed standard-library equivalent.

- Package: `wang-fsm`, manifest version `0.1.0`, entry `src/Lib.wang`.
- Historical reviewed source revision: `4d1593affc8a560fb71a551abeb2446cc9684425` (reviewed source, not a release tag).
- Catalog source evidence: `not catalogued (not a runtime proof)` (historical proof may differ from the source revision).
- Declared dependency alias: WangJson, exact v3 pinned commit 773cb30ac82968053c8108b3193bffce6f522b84. Preserve a checked lock and the configured shared cache.
- Read `wang.toml`, `src/Lib.wang`, and `README.md` before implementing a consumer; exact signatures and limitations live there. Relative imports are case-sensitive.
- For a new consumer, the named-ref descriptor is `Fsm = { git = "https://github.com/neko233-com/wang-fsm", branch = "main" }` under `[dependencies]`. Verify the resolved commit against the source you reviewed and retain its exact lock. Import with `import Fsm;`. Do not silently update an existing lock.

## Choose the API

`New`, `AddState`, `AddTransition`, `SetGuard`, `Start`, `Send`

- Define states and transitions before Start; guard explicitly and inspect CanSend/log when testing priorities and wildcard ties.

## Boundaries

- Deterministic lightweight FSM, not distributed workflow engine or automatic external actions.

## Local validation

- Start with `wang check .`; run only the affected existing test group(s): `tests/Fixture.test.wang`, `tests/Fsm.test.wang`, `tests/Resources.test.wang`.
- Example from repo root: `wang test tests/Fixture.test.wang --strict -j 1` and `wang test tests/Fixture.test.wang --strict --native -j 1`. These are commands, not new verification receipts. Use only the changed test group during development; use explicit synthetic/local service fixtures and remove only owned scratch processes/files.
- If the checked compiler or dependency rejects older syntax, migrate intentionally with tests; never disable ownership to hide a diagnostic. Do not claim TLS, live service, platform or production acceptance beyond actual evidence.

All state-mutating operations are owning Machine receiver methods. Exact state outranks wildcard state, then exact event, then signed Int32 priority; ties keep declaration order, no score arithmetic or overflow. Invalid Start and Send do not modify machine/log; empty event and literal "*" state are not admitted.

Canonical migration acceptance: compiler SHA-256 f8303db48a093b74e3ba1adf12b2ecd46d1b04853b11157df075572e2818b3c2, Mac arm64 source VM, strict ownership zero, 7/7 tests including resource validation with the normal installed v3 WangJson lock. Other backends not rerun. Optional package-graph inspection returned E_GIT_PACKAGE_SCOPE, not a supported receipt.
