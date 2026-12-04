---
tag: ci-cd
author: jay-flowers
category: gotcha
created_at: 2026-12-04T20:25:43Z
identity: ci-cd-20261204T202543-jay-flowers
tier: draft
as_of: "intake-kit@f3306f6ea44aac22b5cc7faaf3cbc958dfaaf358"
---

Dependabot bumps of reusable-workflow pins are validated only to the extent the referencing workflow runs in CI. Pins consumed by PR-triggered workflows (scope, automerge checks) get exercised by the bump PR's own checks; pins consumed by dispatch-triggered workflows (release) merge green without executing the new commit — the next manual dispatch is the first validation point. When reviewing such bumps, check which referencing workflows actually run in CI and treat dispatch-only pins as deferred risk.
