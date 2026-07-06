# fd full-path help handover

## Repository
- Upstream: `sharkdp/fd`
- Fork: `KSHITIZ6341/fd`
- Branch: `clarify-full-path-help`

## Issue
- `sharkdp/fd#1686`: The short help text for `--full-path` is confusing.
- Status checked on 2026-07-06: issue is open and labeled `bug`.
- Repository health: active Rust project, current upstream `master`, Apache-2.0/MIT licensed, tests available through Cargo.

## Confirmation
- Current short help contained: `Search full abs. path (default: filename only)`.
- The issue asks for wording that better distinguishes full-path matching from the default last path component matching.
- An earlier PR for this issue is closed and unmerged; the visible maintainer request was to add a changelog entry.

## Change
- Updated `src/cli.rs` short help to: `Search full absolute path (default: last path component)`.
- Updated the README short help excerpt to match.
- Added an Unreleased changelog entry referencing `#1686`.

## Validation
- `cargo run --quiet -- -h | rg -- '--full-path|full absolute|last path component'`
- `cargo fmt -- --check`
- `cargo check`
- `cargo test`

All validation commands passed locally.

## Pull Request Note
- No pull request was opened because the repository contribution guide requires disclosure text for certain tooling in PRs, while this run's constraints prohibit that wording in PR metadata.
