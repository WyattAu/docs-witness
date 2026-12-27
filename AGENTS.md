# AGENTS.md — docs-witness

<!-- gen-agents-md v1 managed: begin (regenerate with scripts/gen-agents-md.py) -->
Generated 2026-12-09 from engineering-standards/estate.yml.

**What this is**: Rust, Apache-2.0. Deterministic WASI execution witnesses: fresh wasmtime engine per run, fuel-bounded, capacity-bounded stdout, serializable payload with engine provenance. wasmtime >=36.0.3 (RUSTSEC-2025-0118 blocking; profiling/threads features off so no shared memories exist). docs-core extension program (REQ-W). Published 0.1.0 2026-11-10.

| Registry | |
|---|---|
| area | docs |
| status | support |
| crates.io | `docs-witness` |
| site | https://docs-witness.wyattau.com/ |
| docs tier | k |

**Canon**: validation ladder and invariants live in engineering-standards/
AGENTS.md; fleet rules in ~/.config/opencode/instructions/; key pattern
in the estate-keys skill. Dogfood before writing: `gh search code --owner WyattAu`.
<!-- gen-agents-md v1 managed: end -->

<!-- hand-authored: preserved on regeneration -->
## Hard rules

- (repo-specific rules; what would break if an agent ignored them?)

## Known traps

- (lessons that cost real debugging time)
<!-- end hand-authored -->

## Where the truth lives

| Concern | File |
|---|---|
| Crate manifest | `Cargo.toml` |
| Implementation | `src/` |
| Tests (integration) | `tests/` |
| Pattern adoption notes | `PATTERN_ADOPTION.md` |
| Supply-chain policy | `deny.toml` |
| Imports registry | `supply-chain/imports.lock` |
| History | `CHANGELOG.md` |
