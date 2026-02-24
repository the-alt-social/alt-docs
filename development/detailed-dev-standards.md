# Detailed Dev Docs — Global Engineering Standards

## Purpose

A single reference for architecture-aligned engineering standards across
backend, infra, and frontend repositories.

## 1) Repository Segregation Standards

- Keep responsibilities isolated by repo boundary (`alt-infra`,
  `alt-core-api`, `alt-realtime-gateway`, `alt-worker`, `alt-shared`,
  `alt-mobile`, `alt-docs`).
- Place contracts only in `alt-shared`; consumers import or pin versioned artifacts.
- Keep deployment and operational scripts in `alt-infra/scripts/`.
- Keep runbooks and ADRs in `alt-docs/`.

## 2) Folder Structure Standards

- Group by domain and lifecycle:
  - source (`cmd/`, `internal/`, `src/`)
  - tests (`tests/`, `*_test.go`)
  - docs (`README.md`, runbooks, ADRs)
  - automation (`.github/workflows/`, scripts)
- Avoid duplicate utility scripts across repos; centralize shared infra scripts
  in `alt-infra/scripts/`.

## 3) Testing Standards (TDD + Coverage)

- Mandatory TDD cycle for new functionality and bug fixes.
- Minimum coverage gate: **80%** for repositories with executable code under test.
- CI sequence:
  1. lint + formatting checks
  2. static analysis/security checks
  3. unit/contract tests with coverage
  4. integration/smoke checks where applicable

## 4) Security Standards

- Never commit secrets; use `.env` placeholders and platform secrets.
- Validate all external inputs and schema contracts.
- Use least privilege for DB roles and service credentials.
- Enable secret scanning and keep SAST/dependency scans mandatory in CI.

## 5) Frontend Standards (React / Next.js)

- Enforce lint + typecheck + tests on PR.
- Co-locate component tests with source or under `__tests__/`.
- Use route/module boundaries to keep concerns separated.
- Keep API contracts typed from `alt-shared` artifacts.
- Avoid leaking secrets to client bundles; use runtime-safe config.

## 6) Tech Debt Controls

- Remove redundant scripts/configuration when introducing standardized tooling.
- Prefer incremental refactors with tests over large rewrites.
- Track known debt with actionable tickets and acceptance criteria.

## 7) Minimum PR Checklist

- [ ] Story acceptance criteria revalidated
- [ ] Lint passes
- [ ] Tests pass with >=80% coverage target
- [ ] Security-sensitive paths reviewed
- [ ] Docs updated (README/runbook/ADR as needed)
