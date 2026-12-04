# CLAUDE.md

Rules for Claude Code working in this repository. They supplement the
organisation's shared agent rules, which the session's environment attaches as
a private repository. If that repository is not attached, say so before the
first commit and stop until the user confirms.

## Non-negotiable rules

These hold whether or not the shared rules are loaded.

- Never commit to `main`. Branch from a freshly fetched `origin/main`.
- Never merge, approve or close a pull request: open it, return the URL, and
  recommend closure.
- Stop and report before any commit, amend or push, and wait for "go",
  "commit and push" or "commit and pr".
- Commits are signed as the agent's GitHub account, never as
  `noreply@anthropic.com`. Check `git var GIT_AUTHOR_IDENT` before the first
  commit.
- Report a security finding privately, never in a public issue, PR, comment, doc
  or commit message. Say nothing public about it, not even that one exists.
- Never print a token or key.

## Overview

**link-bridge** is a small Rust library for creating URL redirects: short names
that generate static HTML pages redirecting to longer links on a website. It
ships one crate, `link-bridge`, to crates.io. It has no database or external
service: it writes HTML files and a registry of the redirects it has made.

`AGENT.md` has a shorter guide for coding assistants. Where it disagrees with the
tree, the tree wins: it names `src/` paths without the `crates/link-bridge/`
prefix and lists fewer dependencies than the crate uses.

## Architecture

```
crates/link-bridge/
├── src/
│   ├── lib.rs                # public interface
│   ├── redirector.rs         # redirect logic and HTML generation
│   └── redirector/url_path.rs
└── release.toml, release-hook.sh
```

- `deny.toml` (workspace root) is the single source of truth for advisory
  ignores and license policy.
- `pcu.toml` holds the `verify-signatures` policy. It is read from `main`, never
  from the branch under review. Only GitHub App bot addresses go in its allow
  list; people are trusted by being collaborators with write access.
- `PRLOG.md` and the crate's `CHANGELOG.md` are generated from the Conventional
  Commit titles: do not edit them.

## Development commands

```bash
just test            # clippy + check + doc + unit tests
just fmt             # nightly rustfmt, then the stable check (rustfmt.toml: max_width 100)
just audit           # cargo deny check advisories bans licenses sources
cargo clippy --all --tests --all-features -- -D warnings
cargo test --workspace --all-features
cargo test --doc
cargo audit -D warnings
cargo msrv verify    # workstation tool
```

## Repository-specific rules

- Edition 2021. `rust-version` is 1.81: keep it in step with `min_rust_version`
  in `.circleci/config.yml` and the `Rust 1.81+` badge in both `README.md` files
  (the root one and `crates/link-bridge/README.md`).
- Tag prefix: crate `link-bridge-v<VERSION>`. `release.toml` consolidates the
  release commits and signs the commit and tag.
- A release rewrites the `link-bridge = "x.y.z"` version text in
  `crates/link-bridge/README.md` and `crates/link-bridge/src/lib.rs`: do not edit
  those version strings by hand.
- Run `just fmt` before a PR and revert format drift onto unrelated files.

## CI/CD

CircleCI, 3-file model (`.circleci/{config.yml,release.yml,update_prlog.yml}`)
on `jerus-org/circleci-toolkit` (version pinned in those files, bumped by
Renovate). Release calculates versions before an approval gate, then
`toolkit/release_crate` and `toolkit/release_prlog`. A pull request runs
`verify_commit_signatures`, which reads `pcu.toml` from `main`.
