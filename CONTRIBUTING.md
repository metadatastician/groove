# Contributing to Groove

## Development setup

```bash
# Clone the repository
git clone https://github.com/metadatastician/groove.git
cd groove
```

Prerequisites:

- Rust via [rustup](https://rustup.rs); `rust-toolchain.toml` pins the
  version. CI also needs the `rustfmt` and `clippy` components
  (`rustup component add rustfmt clippy`).
- A C linker (Debian/Ubuntu: `build-essential`).
- Network access to GitHub on the first build: the `ijson-jcs` dependency is a
  pinned git dependency.
- [bun](https://bun.sh) 1.3.14 and [zig](https://ziglang.org) 0.14.1 (pinned in
  `mise.toml`). With mise, run `mise install`; unless mise is activated in
  your shell, then run the checks inside `mise exec -- bash` from the
  repository root so `bun` and `zig` are on `PATH`.
- `file` (used by `clients/browser-extension/tests/validate_structure.sh`).
- For the proofs only: Idris2 v0.8.0 built with Chez Scheme (Debian/Ubuntu:
  `chezscheme`, plus `libgmp-dev` to build Idris2); see
  `.github/workflows/proofs.yml`.

The main build and test checks (`.github/workflows/ci.yml` runs more, such
as version-coherence and spec-conformance checks):

```bash
cargo build --locked --workspace
cargo fmt --all --check
cargo clippy --locked --workspace --all-targets -- -D warnings
cargo test --locked --workspace
bun test clients/integration/provider.test.mjs
bun test clients/browser-extension/tests/client.test.mjs
bash clients/browser-extension/tests/validate_structure.sh
(cd reference/ipv6t && zig build test)
```

`mise run test` runs the Rust and bun tests; `mise run proofs` runs the proof
gate (set `PROOF_EVIDENCE_DIR` to an absolute directory first).

See the Repository Map in `README.adoc` for what each directory holds.

---

## How to Contribute

### Reporting Bugs

**Before reporting**:
1. Search existing issues
2. Check if it's already fixed in `main`
3. Determine which perimeter the bug affects

**When reporting**:

Use the [bug report template](.github/ISSUE_TEMPLATE/bug_report.yml) and include:

- Clear, descriptive title
- Environment details (OS, versions, toolchain)
- Steps to reproduce
- Expected vs actual behaviour
- Logs, screenshots, or minimal reproduction

### Suggesting Features

**Before suggesting**:
1. Check `READINESS.md` and `CHANGELOG.md`
2. Search existing issues and discussions
3. Consider which perimeter the feature belongs to

**When suggesting**:

Use the [feature request template](.github/ISSUE_TEMPLATE/feature_request.yml) and include:

- Problem statement (what pain point does this solve?)
- Proposed solution
- Alternatives considered
- Which perimeter this affects

### Your First Contribution

Look for issues labelled:

- [`good first issue`](https://github.com/metadatastician/groove/labels/good%20first%20issue) — Simple Perimeter 3 tasks
- [`help wanted`](https://github.com/metadatastician/groove/labels/help%20wanted) — Community help needed
- [`documentation`](https://github.com/metadatastician/groove/labels/documentation) — Docs improvements
- [`perimeter-3`](https://github.com/metadatastician/groove/labels/perimeter-3) — Community sandbox scope

---

## Development Workflow

### Branch Naming
```
docs/short-description       # Documentation (P3)
test/what-added              # Test additions (P3)
feat/short-description       # New features (P2)
fix/issue-number-description # Bug fixes (P2)
refactor/what-changed        # Code improvements (P2)
security/what-fixed          # Security fixes (P1-2)
```

### Commit Messages

We follow [Conventional Commits](https://www.conventionalcommits.org/):
```
<type>(<scope>): <description>

[optional body]

[optional footer]
```

## Signed commits

Every commit that reaches the default branch must be signed; a ruleset refuses
unsigned pushes. Estate policy:
[SIGNING-POLICY](https://github.com/hyperpolymath/standards/blob/main/docs/SIGNING-POLICY.adoc).

- **People and interactive agents** sign with an SSH key registered on GitHub
  as a *signing* key (`gpg.format=ssh`, `user.signingkey=<key>.pub`,
  `commit.gpgsign=true`). The committer email must be verified on that account.
- **Apps, bots and workflows** never `git push` local commits. They write
  through the API (`createCommitOnBranch` or the estate `signed-push` action)
  so that GitHub signs each commit.
- Merge PRs with **squash**. The ruleset checks every commit on the PR branch,
  not just the result, so one unsigned commit blocks the merge. Re-create such a
  branch with signed commits (`git cherry-pick -S`) and open a new PR.
  Rebase-merge replays commits unsigned and is disabled.
