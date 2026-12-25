---
id: task-2
title: Nightly security scan GitHub Action
status: Done
assignee:
  - Chris Pilson
labels:
  - security
  - ci
dependencies: []
priority: medium
---

## Description

The Snyk gate ran only for version tags and manual runs, so a vulnerability published against a dependency we already
ship was found only when a release was attempted. Scan `main` every night with the same gate.

## Requirements

- One definition of the gate, shared by the release job and the nightly job (no copied scripts that can drift).
- Scheduled daily, also runnable by hand; least-privilege token; no overlapping runs.
- A missing `SNYK_TOKEN` fails the run (as it does for releases).
- Also run a Trivy filesystem scan (vulnerabilities, secrets, misconfiguration) in the same nightly workflow, pinned by
  commit SHA, blocking on MEDIUM-or-higher findings that have a fix. It needs no secret.

## Acceptance criteria

- [x] `.github/workflows/snyk-gate.yml` is a reusable workflow holding the Snyk steps moved unchanged from `ci.yml`
- [x] `ci.yml` `snyk` job calls it; `publish` still needs `[test, snyk]`
- [x] `.github/workflows/nightly-security-scan.yml` runs on `schedule` (daily) and `workflow_dispatch`
- [x] The nightly workflow has a `trivy` job (`aquasecurity/trivy-action`, pinned by SHA) that fails on fixable MEDIUM-or-higher
- [x] README and CONTRIBUTORS.md describe the nightly scan
- [x] After merge: run "Nightly security scan" once from the Actions tab and confirm it is green (needs `SNYK_TOKEN`)
