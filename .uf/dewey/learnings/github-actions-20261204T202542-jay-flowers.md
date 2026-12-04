---
tag: github-actions
author: jay-flowers
category: pattern
created_at: 2026-12-04T20:25:42Z
identity: github-actions-20261204T202542-jay-flowers
tier: draft
as_of: "intake-kit@f3306f6ea44aac22b5cc7faaf3cbc958dfaaf358"
---

When a Dependabot PR bumps reusable-workflow pins from a first-party shared-workflow repo (e.g. jflowers/ship), GitHub resolves `uses:` from the workflow file at the PR head, so every pull_request-triggered referenced workflow executes at the NEW pinned SHA on the bump PR itself. Green checks for those jobs (scope, automerge) are therefore live execution evidence that the new SHA resolves and still honors the consumer's expected contract (e.g. `needs.scope.outputs.code` consumed by a ci-ok gate). Dispatch-triggered referenced workflows (release pipelines) get no such evidence on the bump PR — they are first exercised at the next dispatch, so their risk is bounded only by the shared repo's own testing and any preflight-before-side-effect design. Review pin bumps accordingly: confirm the consumer-side contracts (`with:` inputs, permissions blocks, expected outputs) are unchanged in the diff, treat green PR-event checks as verification for the pins those jobs exercised, and do not manufacture findings for the dispatch-only pin when the repo documents a track-upstream-releases policy.
