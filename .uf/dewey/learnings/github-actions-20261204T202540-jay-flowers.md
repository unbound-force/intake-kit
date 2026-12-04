---
tag: github-actions
author: jay-flowers
category: pattern
created_at: 2026-12-04T20:25:40Z
identity: github-actions-20261204T202540-jay-flowers
tier: draft
as_of: "intake-kit@f3306f6ea44aac22b5cc7faaf3cbc958dfaaf358"
---

jflowers/ship consumers keep a synchronized reusable-workflow pin trio — pr-scope.yml (ci.yml scope job), deps-automerge.yml (dependabot-automerge.yml), and cue-release.yml (release.yml) — bumped together as one Dependabot group (.github/dependabot.yml patterns: ["jflowers/ship*"]). A conforming bump PR touches all three files in one change, landing the identical 40-character commit SHA with a matching "# vX.Y.Z" version comment on each uses: line (observed: intake-kit PR #23, v0.13.0 → SHA 89679f740f9a24b84eeb70d28ccefec616313f01, previously split across v0.12.0/v0.8.0/v0.11.0). When reviewing such bumps, grep the repo for the org/workflow prefix and verify the group is complete: every reference should land on the same SHA and version comment; a partial bump or mismatched comments is a structural inconsistency. Reviewer caveat: the main working tree may sit at the base ref during PR review (pre-flight runs in a worktree at the head SHA), so grep results show pre-bump pins — the diff is the authoritative change content, and grep is for counting references, not verifying the new values.
