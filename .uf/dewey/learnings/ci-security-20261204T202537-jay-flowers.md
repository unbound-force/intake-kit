---
tag: ci-security
author: jay-flowers
category: pattern
created_at: 2026-12-04T20:25:37Z
identity: ci-security-20261204T202537-jay-flowers
tier: draft
as_of: "intake-kit@f3306f6ea44aac22b5cc7faaf3cbc958dfaaf358"
---

Reviewing Dependabot grouped updates that bump same-repository reusable-workflow pins (e.g., jflowers/ship workflows): CI-001/CI-002/CI-003 verification at review time reduces to four checks — (1) each new ref is a full 40-character commit SHA, (2) the version comment is present and matches across every file in the group, (3) all files in the group converge on one SHA for the same tag (cross-validates the tag→SHA mapping Dependabot derived from the GitHub API), and (4) the PR's own checks passed at head, which proves the pinned commit resolves and the reusable workflows execute. The upstream behavioral delta between old and new pins is unreviewable when the workflow repository is not a declared sibling in .uf/sibling-repos.yaml — record that gap as a LOW advisory naming the highest-privilege consumer (e.g., an automerge job with contents: write) and any workflow paths the PR's checks never exercise (e.g., workflow_dispatch-only release pipelines), rather than blocking a first-party pin bump.
