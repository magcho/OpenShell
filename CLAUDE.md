# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

@AGENTS.md

## Build and Development Commands

All task orchestration uses `mise`. Do not use `make`, `just`, or direct `docker build`.

```bash
# Build
cargo build --workspace                  # Build all Rust crates
mise run build:release                   # Release build

# Lint and format
mise run fmt                             # Format Rust + Python
mise run lint                            # Full lint (license headers, rustfmt, clippy, ruff, helm)
mise run license:update                  # Add/update SPDX headers on source files

# Tests
mise run test                            # All unit tests (Rust + Python)
mise run test:rust                       # Rust only: cargo test --workspace
mise run test:python                     # Python only: uv run pytest python/

# Single Rust test
cargo test -p openshell-policy test_name # Single test in a crate
cargo test -p openshell-sandbox -- test_name --exact  # Exact match

# Single Python test
uv run pytest python/openshell/path_to_test.py::test_function

# E2E (requires running cluster)
mise run e2e                             # All E2E tests
mise run e2e:rust                        # Rust CLI E2E
mise run e2e:python                      # Python E2E
cargo test --manifest-path e2e/rust/Cargo.toml --features e2e --test sync  # Single Rust E2E

# Full CI (run before opening a PR)
mise run ci                              # lint + compile/type checks + tests

# Proto generation
mise run python:proto                    # Regenerate Python protobuf stubs from proto/
```

## Binaries and Entry Points

The workspace produces three binaries:

| Binary | Crate | Runs where |
|--------|-------|------------|
| `openshell` | openshell-cli | Developer's machine — CLI for sandbox/gateway management |
| `openshell-server` | openshell-server | Inside the gateway container — gRPC control plane |
| `openshell-sandbox` | openshell-sandbox | Inside each sandbox pod — container supervisor |

The local dev shortcut `scripts/bin/openshell` builds and runs the CLI binary. Mise adds `scripts/bin/` to PATH automatically.

## Crate Dependency Graph

```
openshell-cli ──┬── openshell-bootstrap (cluster setup, Docker/SSH deployment, mTLS PKI)
                ├── openshell-core (shared protos, config, errors)
                ├── openshell-policy (YAML ↔ proto policy conversion, validation)
                ├── openshell-providers (credential discovery for Claude, GitHub, etc.)
                └── openshell-tui (ratatui dashboard)
                    └── [gRPC client calls to openshell-server]

openshell-server ──┬── openshell-core
                   ├── openshell-policy
                   └── openshell-router (inference route resolution, backend proxy)

openshell-sandbox ──┬── openshell-core
                    ├── openshell-policy
                    └── openshell-router
```

## Key Data Flows

**Sandbox creation**: CLI → gRPC CreateSandbox → Server creates K8s pod with openshell-sandbox → Sandbox loads policy (from server or `/etc/openshell/policy.yaml`) → Sets up OPA-based network proxy + process isolation + SSH server → Spawns user command.

**Policy enforcement**: Outbound connection → L4 proxy intercepts → OPA evaluates policy rules (endpoint + binary match) → Optional L7 inspection (REST method/path, SQL command) → SSRF check → Forward or deny.

**Policy hot-reload**: CLI `policy set` → Server UpdateSandboxPolicy → Sandbox polls GetSandboxPolicy → Validates → Reloads OPA engine → Reports status back.

## Proto and Code Generation

Protobuf definitions live in `proto/`. Rust stubs are generated at build time by `tonic-build` in `openshell-core/build.rs`. Python stubs must be regenerated manually with `mise run python:proto` after proto changes — output goes to `python/openshell/_proto/`.

## Test Conventions

- Rust unit tests: inline `#[cfg(test)] mod tests` blocks, use `#[tokio::test]` for async
- Rust integration tests: `crates/*/tests/*_integration.rs`
- Python unit tests: `*_test.py` suffix (not `test_*` prefix), co-located in `python/openshell/`
- Python E2E tests: `test_*.py` prefix in `e2e/python/`
- E2E tests create real sandboxes via fixtures in `e2e/python/conftest.py`

## Style Notes

- All source files require SPDX license headers (`mise run license:update` to add them)
- Rust: strict Clippy lints (pedantic + nursery) configured in workspace Cargo.toml
- Python: ruff for linting/formatting, ty for type checking
- CLI output: blank line after headings, 2-space indented key-value fields, dimmed labels, cyan bold headings
- Commits require `Signed-off-by` line (DCO): use `git commit -s`

## Toolchain

Managed via `mise.toml`: Rust stable (1.88+), Python 3.13, protoc 29.6, uv, kubectl, helm, sccache. Run `mise trust` on first clone.
