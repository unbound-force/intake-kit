---
tag: ci-cd
author: jay-flowers
category: gotcha
created_at: 2026-12-24T19:43:22Z
identity: ci-cd-20261224T194322-jay-flowers
tier: draft
as_of: "intake-kit@d9e7d8cd4581c2ebeb99734c4ac6658182566d17"
---

Dependabot bump PRs quote upstream commit subjects verbatim in the PR body, so a PR with a completely clean diff can still trip a guard that greps PR title/body: an upstream jflowers/ship commit subject inside a bumped range carried intake-kit's disallowed name, and name-guard.yml checks PR text in addition to tracked files and paths. The trip does not hold the merge by itself — dependabot-automerge.yml self-merges minor ship-pin bumps once required checks pass, and the Name guard is deliberately a non-required signal check — so the reviewer must hold the merge (REQUEST CHANGES) until the PR body is edited to drop or paraphrase the offending subject. Editing the body is the correct fix: the guard's `edited` trigger re-runs it and it clears, whereas a Dependabot rebase/recreate regenerates the body and re-trips. Rule of thumb: when a non-required guard check fails PR-caused on a Dependabot PR whose diff is clean, inspect the PR body's quoted upstream changelog as the likely trip source before assuming the guard or the change is at fault.
