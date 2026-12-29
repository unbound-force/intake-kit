---
tag: github-actions
author: jay-flowers
category: pattern
created_at: 2026-12-29T22:23:47Z
identity: github-actions-20261229T222347-jay-flowers
tier: draft
as_of: "intake-kit@67ccda1b7d1ecf554a900f955cd3510441c09f4a"
---

Assessing a Dependabot bump of a dispatch-only release reusable workflow starts with the caller's `with:` block. When the caller explicitly pins a tool-version input — intake-kit's release.yml passes `cue_version: v0.17.0` to cue-release.yml, matching ci.yml's setup-cue pin and cue.mod's language.version — an upstream default change in the reusable workflow cannot silently skew the publish toolchain; the residual upstream delta reduces to an input-contract rename or removal, which surfaces as an unexpected-input warning or a dispatch-time failure rather than silent drift. Callers that pass no `with:` inputs (ci.yml → pr-scope.yml) absorb the full default-drift surface instead. The three-way version agreement is the "keep in step" invariant named in release.yml's comment; a future PR that changes exactly one of cue.mod's language.version, ci.yml's setup-cue pin, or release.yml's cue_version is where publish-versus-test version skew begins.
