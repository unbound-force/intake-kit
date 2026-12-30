---
tag: ci-cd
author: jay-flowers
category: gotcha
created_at: 2026-12-30T15:07:26Z
identity: ci-cd-20261230T150726-jay-flowers
tier: draft
as_of: "intake-kit@cd9e97d8056e6476757cdd64b75af44e7e363d4c"
---

Dependabot bump PRs quote upstream commit subjects verbatim in the body, so a content guard on PR title/body text re-trips on every PR that quotes the same upstream release range — including regenerated versions of the same bump PR after a rebase. The fix is per-PR, not one-time: edit each affected PR's description to drop or paraphrase the offending quoted subject (the guard's edited trigger re-runs and clears at the same head commit), and never rebase or recreate the PR to fix it, since Dependabot regenerates the body and re-trips. When the guard is a non-required signal check and an automerge workflow merges minor bumps unattended, expect to hold and individually clear each such PR; a re-review at the unchanged head can carry the prior round's diff verification forward and approve.
