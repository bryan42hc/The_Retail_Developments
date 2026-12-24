# Stage 03: Development

Implement and qualify a production-quality increment from the accepted POC outcome.

## Inputs

| Source | File/Location | Section/Scope | Why |
| --- | --- | --- | --- |
| Previous stage | ../02-proof-of-concept/output/handoff.md | Accepted package, output revisions and decision | Entry baseline |
| Previous stage | ../02-proof-of-concept/output/assessment/ | Feasibility, gaps, reuse and architecture findings | Engineering needed |
| Previous stage | ../02-proof-of-concept/output/experiments/ | Only selected reviewed evidence/source, if any | Validated findings and possible reuse |
| Earlier stage | ../01-definition-and-proposal/output/needs/ | Relevant approved requirements/acceptance | Preserve business intent |
| Earlier stage | ../01-definition-and-proposal/output/proposal/ | Accepted design sections and approved changes | Architecture constraints |
| Human | references/human-inputs/<increment-id>/ | Current changes/priorities, when present | Human steering |
| Project | ../../project/state.yaml and ../../project/baseline.yaml | Current increment/deployed baseline | Preserve production identity |
| Reference | references/engineering-rules.md | Applicable implementation/qualification rules | Engineering quality |
| Reference | references/CONTEXT.md | Selected capability/security/quality scopes | Task-specific guidance |

## Process

1. Verify the predecessor handoff and resolve relevant earlier approvals.
2. Plan the increment, dependencies, production gaps and required verification.
3. [Checkpoint] Present material design/scope changes and resolve them before affected work.
4. Create only selected component/output folders; implement in scoped reviewed changes.
5. Promote POC source only after reuse assessment and traceable engineering changes.
6. Maintain actual contracts/schemas/migrations, configuration, infrastructure and documentation.
7. Produce an identifiable candidate and run meaningful risk-based checks.
8. Resolve blocking defects; retain evidence per candidate and record residual risks.
9. [Checkpoint] Present exact candidate, acceptance evidence and release readiness.
10. Audit; publish accepted candidate delivery/handoff and update project state.
    Do not replace the deployed production baseline with this undeployed candidate.

## Checkpoints

| After Step | Agent Presents | Human Decides |
| --- | --- | --- |
| 2 | Plan and material deviations affecting scope/design | Accept plan or require revised predecessor decisions |
| 8 | Exact candidate, verification/UAT, risks and release plan | Accept/rework candidate and its readiness for production review |

## Audit

| Check | Pass Condition |
| --- | --- |
| Traceability | Requirements map to implementation and applicable verification |
| Source preservation | Canonical source/human edits survive reruns |
| Quality | Evidence is meaningful, corresponds to the exact candidate and reports failures |
| Interfaces/data | Contracts and migrations match accepted design or reviewed changes |
| Readiness | Deployment order, configuration, recovery, monitoring and support are defined |
| Candidate identity | Source/artifacts/evidence are resolvable and no blocking defect is hidden |

## Outputs

| Artifact | Location | Format |
| --- | --- | --- |
| Implementation architecture | output/architecture/ | Markdown/text diagrams |
| Canonical product components | output/components/<capability>/<component-id>/ | Source/contracts/tests as applicable |
| Infrastructure/configuration | output/infrastructure/ | Definitions and sanitized mappings |
| Delivery automation | output/pipelines/ | Platform-native text definitions, if needed |
| Solution verification | output/tests/ and output/verification/<candidate-id>/ | Checks and evidence summaries |
| Decisions | output/decisions/ | Reviewed change/acceptance records |
| Qualified candidate | output/delivery/<candidate-id>/ | Manifest, release plan and readiness |
| Handoff to Stage 04 | output/handoff.md | Accepted candidate and next action |

## Handoff and rerun

Stage 04 consumes this exact candidate and readiness evidence. Product source
stays here permanently; output is not disposable build content. Fixes create
new candidate identities/evidence and invalidate affected acceptance.
