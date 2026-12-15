# AI Studio Manifest — Velqu Slim

## Source
- Canonical repo: ther12k/velqu, master `2b4a8f41761f27694cf289fa9d382d8a7bc142e0`
- This repo (zulcoding/velqu-rust-slim) is a trimmed snapshot for AI Studio import (1000-file limit; full repo import truncated at 991 files, 1660 skipped).
- Never sync/push AI Studio changes to ther12k/velqu. Useful results return via manual PR + review gate there.

## Included (455 files)
- `crates/` 116 — all 14 Rust crates, src + tests (24 Rust test files)
- `packages/` 157 — all TS packages, src + tests
- `examples/` 29, `scripts/` 97, `benchmarks/harness/` 22
- `docs/specs/` + 3 top-level docs (13), `.github/workflows/` 7
- Root configs: Cargo.toml/lock, rust-toolchain.toml, package.json, bun.lock, tsconfig*, AGENTS.md, LICENSE, Dockerfile, docker-compose.beta.yml

## Excluded
website, benchmarks results/evidence, docs/beta|reports|browser-wasm|okf|production, dist, node_modules, generated qpack/manifests.

## Dependencies / toolchains
- Rust pinned in rust-toolchain.toml (1.96.0), Bun 1.4.0, TypeScript 5.9.3 (see package.json / AGENTS.md)
- QuickJS-NG via rquickjs; Postgres capability needs a live Postgres for live tests (skipped unless VELQU_PG_LIVE_TEST=1)

## Commands
- `cargo metadata --no-deps` — workspace sanity
- `cargo check --workspace` — Rust compile check
- `cargo test -p <crate>` — targeted Rust tests
- `bun install --frozen-lockfile && bun run verify` — full verification (canonical gate)

## Constraints
- Trusted code only; not a multi-tenant/hostile-code sandbox; not GA (beta).
- Do not weaken tests/fixtures; no performance claim without matched reproducible evidence.
- AI Studio may lack cargo — if so, treat this as read/edit context only and report that.
