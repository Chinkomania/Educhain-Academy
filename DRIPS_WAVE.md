# Drips Wave submission readiness

## Repository

- **Repository:** `Primex-tech-labs/Educhain-Academy`
- **Default branch:** `main`
- **License:** Apache-2.0
- **Stack:** Soroban contracts (Rust) + TypeScript SDK and tooling

## What this project is (scope)

Educhain-Academy is an on-chain education protocol: three Soroban contracts
(`identity-oracle`, `credit-oracle`, `revocation-registry`) that anchor learner
DIDs and verifiable credentials and compute a transparent Skill Score, plus a
TypeScript SDK and deployment/test tooling.

### In scope for a Wave

- TypeScript SDK methods (verify, issue/revoke, anchor DID, stale-score warning).
- Contract features and edge cases: active VC counts, cross-contract reads, and
  pagination.
- Developer tooling (learner CLI) and CI expansion (SDK tests + wasm build).
- Documentation, and replacing placeholder deployment IDs with verified records.

### Out of scope (non-goals)

- Unaudited mainnet custody of funds or speculative token mechanics.
- Breaking contract storage or interface changes without a migration note.

## Maintenance evidence

- **CI** (`.github/workflows/ci.yml`): Rust contract tests, lint/format, and
  TypeScript checks.
- **Security** (`.github/workflows/security.yml`): secret scan, malware scan,
  CodeQL, and `cargo audit`.
- **Community files:** CODEOWNERS, Dependabot, issue forms, pull-request
  template, `CONTRIBUTING.md`, `SECURITY.md`, and `CODE_OF_CONDUCT.md`.
- **Tests:** Rust contract integration tests and TypeScript SDK tests under
  `contracts/` and `packages/sdk`.

## Wave issue plan

Open, scoped work ready for contributors (labels include `Stellar Wave`):

- **#1, #10** - identity-oracle: active VC count and paginated credential history.
- **#5, #25** - credit-oracle: cross-contract, freshness-safe VC counts.
- **#2, #3, #4, #7, #24** - TypeScript SDK: verify/issue/revoke/anchor DID and a
  stale-score warning.
- **#6, #27** - developer tooling and CLI.
- **#9, #28** - CI expansion and bot dependency PR review.
- **#26** - replace placeholder testnet deployment IDs with verified records.

## Before submitting

- Link this file in the Drips Wave application.
- Keep the `Stellar Wave` labels and issue scope current.
- Add a `CHANGELOG.md` entry when substantial changes land so reviewers can see
  ongoing stewardship.
