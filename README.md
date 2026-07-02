# Golemtek CI Status

Live, machine-published test and coverage numbers for [Golemtek](https://www.golemtek.com), a campaign-management SaaS for tabletop RPG game masters, built and operated solo by [Oliver Barbeau](https://barbeau.dev).

Golemtek's source repository is private. This repo exists so the engineering numbers quoted on [barbeau.dev/projects/golemtek](https://barbeau.dev/projects/golemtek) are checkable rather than taken on faith.

## What is here

- [`status.json`](./status.json): tests passed, suite count, and line coverage from the latest merge to Golemtek's `main`, with the short commit SHA and date. Written by CI, not by hand.
- [`pipeline/ci.yml`](./pipeline/ci.yml): a mirrored copy of the actual GitHub Actions workflow that produced those numbers, synced on every publish. It shows the full pipeline: security audit, Prisma schema validation, lint, typecheck, unit tests with coverage, build, integration tests against a real Postgres with schema-drift detection, and Playwright end-to-end tests.

## How it updates

A step at the end of Golemtek's `verify` CI job runs on every push to `main`, extracts aggregates from the jest run (`--json` output plus the `json-summary` coverage reporter), and commits them here. Nothing in this repo is edited manually.

Only aggregates are published: no source code, no test names, no file paths.
