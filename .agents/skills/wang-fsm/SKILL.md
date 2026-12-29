---
name: wang-fsm
description: "Build guarded deterministic finite-state transitions with priorities and audit log."
---

<!-- wang-library-agent-skill:v1 -->
# wang-fsm

Use the exact package API, not a guessed standard-library equivalent.

- Package: `wang-fsm`, manifest version `0.1.0`, entry `src/lib.wang`.
- Source revision: `4d1593affc8a560fb71a551abeb2446cc9684425` (reviewed source, not a release tag).
- Catalog source evidence: `not catalogued (not a runtime proof)` (historical proof may differ from the source revision).
- Declared dependency aliases: wjson. Preserve a checked lock and the configured shared cache.
- Read `wang.toml`, `src/lib.wang`, and `README.md` before implementing a consumer; exact signatures and limitations live there. Relative imports are case-sensitive.
- For a new consumer, the named-ref descriptor is `fsm = { git = "https://github.com/neko233-com/wang-fsm", branch = "main" }` under `[dependencies]`. Verify the resolved commit against the source you reviewed and retain its exact lock. Import with `import fsm;`. Do not silently update an existing lock.

## Choose the API

`New`, `AddState`, `AddTransition`, `SetGuard`, `Start`, `Send`

- Define states and transitions before Start; guard explicitly and inspect CanSend/log when testing priorities and wildcard ties.

## Boundaries

- Deterministic lightweight FSM, not distributed workflow engine or automatic external actions.

## Local validation

- Start with `wang check .`; run only the affected existing test group(s): `tests/Fixture.test.wang`, `tests/Fsm.test.wang`, `tests/Resources.test.wang`.
- Example from repo root: `wang test tests/Fixture.test.wang --strict -j 1` and `wang test tests/Fixture.test.wang --strict --native -j 1`. These are commands, not new verification receipts. Use only the changed test group during development; use explicit synthetic/local service fixtures and remove only owned scratch processes/files.
- If the checked compiler or dependency rejects older syntax, migrate intentionally with tests; never disable ownership to hide a diagnostic. Do not claim TLS, live service, platform or production acceptance beyond actual evidence.
