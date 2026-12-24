# Stage 04: Production

Promote the qualified candidate through authorization, verification and operational acceptance.

## Inputs

| Source | File/Location | Section/Scope | Why |
| --- | --- | --- | --- |
| Previous stage | ../03-development/output/handoff.md | Exact accepted candidate and action scope | Resolve qualified release |
| Previous stage | ../03-development/output/delivery/<candidate-id>/ | Manifest, release plan and readiness | Deployment composition |
| Previous stage | ../03-development/output/verification/<candidate-id>/ | Accepted results/UAT and residual risks | Qualification |
| Previous stage | ../03-development/output/infrastructure/ | Relevant mappings/definitions at pinned revisions | Runtime/deployment inputs, if applicable |
| Previous stage | ../03-development/output/components/ | Only needed contract/schema/source references | Provenance and migration compatibility |
| Human | references/human-inputs/<increment-id>/ | Target/window, operating requirements or feedback | Current production contribution |
| Project | ../../project/baseline.yaml | Existing deployed release and recovery baseline | Actual production state |
| Reference | references/production-rules.md | Authorization, deployment and acceptance criteria | Release control |
| Reference | references/CONTEXT.md | Selected operations/capability scopes | Relevant operating guidance |

## Process

1. Resolve handoff/candidate revisions and verify qualification is current.
2. Prepare the concrete release record: target, versions, order, data/migrations,
   smoke checks, recovery, observation and support coverage.
3. [Checkpoint] Present the exact candidate/target/action for release authorization.
4. Perform only authorized release actions or document authorized human execution.
5. Verify observed versions, health, data/contract compatibility and evidence.
6. Invoke the approved recovery path if checks fail; do not claim successful release.
7. Update deployed state, support/monitoring/recovery information and real release evidence.
8. [Checkpoint] Present stabilization results and support ownership for acceptance.
9. Audit; publish the production package/handoff and update the actual deployed baseline.

## Checkpoints

| After Step | Agent Presents | Human Decides |
| --- | --- | --- |
| 2 | Exact candidate, target, action boundaries and recovery | Authorize, defer or reject release |
| 7 | Observed release, checks, residual issues and support coverage | Accept operation, extend stabilization or require recovery/fixes |

## Audit

| Check | Pass Condition |
| --- | --- |
| Authorization | Actual human decision covers the concrete action and target |
| Composition | Deployed artifacts match the qualified candidate or reviewed changes |
| Evidence | Deployment/distribution and verification actually occurred |
| Recovery | Failures and migration/side-effect implications are addressed |
| Ownership | Operating/support owners and escalation are explicit |
| Baseline | Metadata identifies actual production rather than an unexecuted plan |

## Outputs

| Artifact | Location | Format |
| --- | --- | --- |
| Observed architecture/components/environment | output/deployed-state/ | Markdown and inventory/mappings |
| Support/monitoring/recovery | output/operations/ | Operating documentation |
| Actual release decisions | output/decisions/ | Review records |
| Released version | output/delivery/<release-id>/ | Manifest, deployment/smoke/acceptance records |
| Production handoff | output/handoff.md | Released baseline, operations and next-change pointers |

## Handoff and rerun

Preserve exact release identities and history. Production references immutable
Development source/artifacts rather than creating another editable source tree.
Next changes consume this production baseline; material new scope revisits
Definition, while an approved bounded fix can reuse valid earlier decisions.
