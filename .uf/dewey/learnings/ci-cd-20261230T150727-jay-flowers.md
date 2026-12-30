---
tag: ci-cd
author: jay-flowers
category: gotcha
created_at: 2026-12-30T15:07:27Z
identity: ci-cd-20261230T150727-jay-flowers
tier: draft
as_of: "intake-kit@cd9e97d8056e6476757cdd64b75af44e7e363d4c"
---

When a reviewing council approves the edited-body fix on a Dependabot bump PR that tripped a PR-text content guard (Name guard), the changes-requested review that held the merge is gone and nothing replaces it: the guard is deliberately a non-required signal check, the ship deps-automerge workflow gates on required checks plus review state, and a later Dependabot rebase or recreate regenerates the PR body from upstream commit subjects and can re-trip the guard while automerge proceeds anyway. The gap is unrecoverable after merge — the guard's push-to-main run reads PR title/body from pull_request event fields that are empty on push events, so a body violation that lands is permanent. Operational rule: after approving such a PR, re-check the guard result on any rebase/recreate before the merge lands, or gate the automerge path on the guard (required check) so the signal check becomes self-enforcing.
