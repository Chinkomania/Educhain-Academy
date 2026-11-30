# Drips Wave submission readiness — Educhain Academy

Soroban smart contracts, a Rust/TypeScript SDK and a web app: course authoring,
enrollment and completion, with verifiable on-chain certificates. Includes a
deployed contract plus tests.

**Readiness in one line:** ready to submit. Checklist complete, contracts build
and test in CI, and a focused, non-overlapping set of `Stellar Wave` issues is
in place.

## Why this fits the Drip / Stellar Wave maintainer program

- **End-to-end Soroban education product.** Contracts, SDK and UI, not a toy.
- **Focused, well-scoped work.** Every Wave issue is a concrete implementation or
  docs task with acceptance criteria and a verification command.
- **Deterministic tests.** Contract snapshots are CI-checked, so reviewers and
  contributors can trust the suite.

## What is already in place

- README, LICENSE, SECURITY, CODE_OF_CONDUCT, CONTRIBUTING, ROADMAP, CHANGELOG,
  CODEOWNERS, `.editorconfig`, `.gitignore`, Dependabot, CI/security workflows.
- Bug/feature issue templates and a PR template.
- Contract test suite with deterministic snapshot tests validated in CI.
- `Stellar Wave` applied to a focused set of 10 issues. Umbrella, design and
  maintenance items stay open but are intentionally **not** part of the Wave set.

## Gaps (and how this plan closes them)

- **None blocking.** The backlog is curated and labelled; this document records
  the entry points and maintainer commitments so the submission is self-explanatory.
- **Start-here pointer** added to the README.

## Wave issue plan

Start here:

- **Good first issue**
  - [#2](https://github.com/Primex-tech-labs/Educhain-Academy/issues/2) —
    Implement `isVerified()` read method (`area: sdk`)
  - [#26](https://github.com/Primex-tech-labs/Educhain-Academy/issues/26) —
    Replace placeholder testnet deployment IDs (`area: docs`)

Then the focused set:

- **Contracts**
  - [#1](https://github.com/Primex-tech-labs/Educhain-Academy/issues/1) — Active
    VC count excluding revoked credentials
  - [#5](https://github.com/Primex-tech-labs/Educhain-Academy/issues/5) —
    Cross-contract active VC count in `compute_score`
  - [#10](https://github.com/Primex-tech-labs/Educhain-Academy/issues/10) —
    Paginated credential history per learner
- **SDK / tooling**
  - [#3](https://github.com/Primex-tech-labs/Educhain-Academy/issues/3) —
    `anchorDID()` helper
  - [#4](https://github.com/Primex-tech-labs/Educhain-Academy/issues/4) —
    `issueVC()` / `revokeVC()` helpers
  - [#6](https://github.com/Primex-tech-labs/Educhain-Academy/issues/6) — Learner
    CLI (DID / VC / score)
  - [#7](https://github.com/Primex-tech-labs/Educhain-Academy/issues/7) — Warn on
    stale Skill Score
- **CI**
  - [#9](https://github.com/Primex-tech-labs/Educhain-Academy/issues/9) — Run SDK
    tests and contract wasm build in CI

Excluded from the Wave set on purpose: #24 (SDK umbrella), #25 (design duplicate
of #5), #27 (CLI roadmap duplicate of #6), #28 (bot dependency-PR maintenance).
They remain open for maintainers but are not contributor-facing Wave work.

## Maintainer commitments

- New issues triaged and labelled within **2 business days**.
- Pull requests get a first review within **3 business days**.
- Snapshot changes follow `CONTRIBUTING.md` (`UPDATE_EXPECT=true cargo test`
  locally, review the diff, commit the updated snapshots).
- One issue per pull request; assign yourself before starting.

## Before submitting

- Confirm CI is green on `main`.
- Keep snapshots in sync with behavior (CI enforces this).
