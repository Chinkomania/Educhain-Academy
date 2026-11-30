# Drips Wave submission readiness — Educhain Academy

Soroban smart contracts, a Rust SDK and a web app: course authoring, enrollment
and completion, with verifiable on-chain certificates. Includes a deployed
contract plus tests.

**Readiness in one line:** ready to submit. Checklist complete, contracts build
and test in CI, and the backlog is already curated with `Stellar Wave` issues.

## Why this fits the Drip / Stellar Wave maintainer program

- **End-to-end Soroban education product.** Contracts, SDK and UI, not a toy.
- **Focused, well-scoped work.** Every backlog item is an issue with scope and
  acceptance criteria; tests are deterministic with CI-checked snapshots.
- **Clear on-ramp.** Two `good first issue` entry points plus medium tasks.

## What is already in place

- README, LICENSE, SECURITY, CODE_OF_CONDUCT, CONTRIBUTING, ROADMAP, CHANGELOG,
  CODEOWNERS, `.editorconfig`, `.gitignore`, Dependabot, CI/security workflows.
- Bug/feature issue templates and a PR template.
- Contract test suite with deterministic snapshot tests validated in CI.
- `Stellar Wave` label applied across the full backlog.

## Gaps (and how this plan closes them)

- **None blocking.** The backlog is already labelled; this document records the
  entry points and maintainer commitments so the submission is self-explanatory.
- **Start-here pointer** added to the README.

## Wave issue plan

All are `Stellar Wave`; start here:

- **Good first issue**
  - [#2](https://github.com/Primex-tech-labs/Educhain-Academy/issues/2) —
    Implement `isVerified()` read method (`area: sdk`)
  - [#26](https://github.com/Primex-tech-labs/Educhain-Academy/issues/26) —
    Replace placeholder testnet deployment IDs (`area: docs`)
- **Contracts & SDK**
  - Enrollment/completion/certificate work tracked as individual issues in the
    tracker (browse the `Stellar Wave` label).
- **Frontend**
  - Course and certificate UI tasks tracked as individual issues (browse the
    `Stellar Wave` label).

## Maintainer commitments

- New issues triaged and labelled within **2 business days**.
- Pull requests get a first review within **3 business days**.
- Snapshot changes follow `CONTRIBUTING.md` (`UPDATE_EXPECT=true cargo test`
  locally, review the diff, commit the updated snapshots).
- One issue per pull request; assign yourself before starting.

## Before submitting

- Confirm CI is green on `main`.
- Keep snapshots in sync with behavior (CI enforces this).
