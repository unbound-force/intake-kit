---
tag: github-actions
author: jay-flowers
category: decision
created_at: 2026-12-29T22:05:17Z
identity: github-actions-20261229T220517-jay-flowers
tier: draft
as_of: "intake-kit@31b459a7e37b65d1f8e8879f49f499a573a57893"
---

A deliberate partial bump of a first-party reusable-workflow pin group is sound when only one pin's behavior must change: bump just the pin the bump PR can live-validate (PR-triggered reusable workflows execute the new SHA on the bump PR's own checks — e.g. a scope-decider whose outputs a gate job asserts), and leave the higher-privilege pins (automerge with contents:write; dispatch-only release with id-token:write) to the standing Dependabot group that reconverges them — completing the group manually would land unverified upstream deltas in write-scoped consumers with no live validation. Review such a bump as LOW/dont-act, not a structural inconsistency: the version skew is inert across independent workflows and documented in the PR description. Also name the unexercised branch: the bump PR is itself a code change, so the new version's newly added classification paths (e.g. pr-scope v0.14.2 counting .uf/schemas/ as toolkit output) never run on it; their first exercise is the next PR of that class.
