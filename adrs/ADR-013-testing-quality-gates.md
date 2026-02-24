# ADR-013: Testing Strategy and Quality Gates (Sprint 1+)

- **Status:** Accepted
- **Date:** 2026-02-20
- **Decision Type:** Engineering Quality

## Context

Sprint 1 requires secure, reliable foundations with low regression risk across
multi-repo services.

## Decision

1. Follow TDD flow for new feature work and bug fixes:
   - write failing test
   - implement minimum code to pass
   - refactor without changing behavior
2. Enforce a minimum **80% line coverage** for repositories with executable
   logic and tests.
3. Keep validation layered:
   - fast lint/static checks first
   - contract/unit tests next
   - integration/smoke checks last
4. Require CI quality gates on PR before merge.

## Repository Baseline

- `alt-shared`: contract tests + 80% coverage gate.
- Go services (`alt-core-api`, `alt-realtime-gateway`, `alt-worker`): unit
   tests + coverage reporting with a target of >=80% for changed packages.
- `alt-infra`: compose validation, shell linting, and smoke checks.
- `alt-mobile`/`alt-admin` (React/Next): lint, typecheck, unit tests, and
   coverage >=80% for touched modules.

## Consequences

- Pros: fewer regressions, stronger release confidence, lower long-term
   maintenance cost.
- Trade-off: slightly longer PR cycle due to mandatory tests and gates.

## Security Notes

- Tests must never include production secrets or real credentials.
- Security-sensitive code paths must include negative tests
   (unauthorized/invalid input).
