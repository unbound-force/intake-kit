---
tag: github-actions
author: jay-flowers
category: pattern
created_at: 2026-12-29T22:05:15Z
identity: github-actions-20261229T220515-jay-flowers
tier: draft
as_of: "intake-kit@31b459a7e37b65d1f8e8879f49f499a573a57893"
---

Manual single-pin bumps of a Dependabot-grouped shared-workflow family (e.g., jflowers/ship's pr-scope.yml moving to v0.14.2 while cue-release.yml and deps-automerge.yml wait for the group) create a transient version split that is structurally acceptable when three conditions hold: (1) the bumped workflow's PR-triggered check runs green on the bump PR head — live execution evidence that the new SHA resolves and honors the consumer contract; (2) the consumer passes no `with:` inputs, so an upstream default-only delta (v0.14.2's toolkit_paths counting .uf/schemas/ as toolkit output) applies directly without call-site changes; (3) dependabot.yml's group pattern (e.g., `ship: patterns: ["jflowers/ship*"]`) re-converges the remaining pins on its schedule. When the PR documents the split as intentional and the group exists, verify these conditions instead of demanding the trio move together; a partial Dependabot group bump with no documented rationale remains the true structural inconsistency.
