# Drips Wave submission readiness

## Recommendation

> I understand. I checked both repositories against the purpose of Drips Wave maintenance, not just whether they have a README and some code.
>
> I inspected their GitHub metadata, repository structure, README, recent commits, issues, pull requests, CI workflows, test files, technical documentation, and several important implementation files. I also checked the current Drips Wave maintainer documentation.
>
> **My recommendation: Educhain-Academy is the stronger first submission. CodePilot is also worth submitting, but I would improve its issue tracking and maintenance evidence first.**
>
> Both repositories have legitimate potential for Drips Wave. Neither is guaranteed to be accepted.

## This repository

- **Repository:** `Primex-tech-labs/Educhain-Academy`
- **Submission priority:** First
- **Default branch:** `main`
- **License:** Apache-2.0

## Evidence reviewed

- GitHub metadata: 9 stars, 14 issues total, created 2026-11-26, last push 2026-11-29.
- Repository structure: Soroban contracts, TypeScript SDK, `docs/`, `scripts/`, deployment records, and two active GitHub Actions workflows.
- `README.md`: explains the problem, architecture, contracts, scoring formula, deployed contracts, SDK status, roadmap, and contributor entry points.
- `CONTRIBUTING.md`: documents setup, tests, snapshot handling, PR requirements, conventional commits, and the initialize-function auth pattern.
- Technical documentation: `docs/did-spec.md`, `docs/scoring-spec.md`, `docs/architecture.md`, `docs/issuer-guide.md`, and ZK research notes.
- CI workflow: `cargo test --workspace` plus advisory `cargo clippy`.
- Security workflow: malware scan, secret scan, Rust audit, dependency review, and CodeQL.
- Recent workflow history: CI run `46312543151` and Security run `46312543076` both completed with `success` at 2026-11-29T21:30:46Z.
- Issue history: 9 closed issues, including dependency upgrades, issuer onboarding docs, and ZK research; 14 open issues with concrete scopes.
- Recent commits: implementation, documentation, dependency, and repository-reference work; latest commit `b9167ed`.

## Why this is the stronger first submission

- The purpose is narrow and legible: learner-owned credentials, verifiable skill attestations, and an on-chain Skill Score.
- The repository has both product documentation and protocol documentation, not just a README.
- Maintenance evidence is visible: closed dependency issues, active security automation, and recent successful CI/Security runs.
- Open issues are specific and contributor-oriented, covering SDK completion, cross-contract scoring, CLI tooling, deployment records, and freshness safety.
- The Apache-2.0 license, `CHANGELOG.md`, `ROADMAP.md`, `TODO.md`, `SECURITY.md`, and `CODE_OF_CONDUCT.md` give maintainers a complete project surface to evaluate.

## Before submitting

- Link this file in the Drips Wave application.
- Replace the placeholder testnet contract IDs in `README.md` and `deployments.testnet.json` with verified deployment records, as tracked in issue `#26`.
- Continue closing dependency and documentation issues with clear resolution comments.

## Note

Neither repository is guaranteed to be accepted. This file records why this repository should be submitted first relative to CodePilot.
