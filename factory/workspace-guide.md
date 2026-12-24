# Workspace guide

## Structure and responsibility

| Path | Content and creation trigger |
| --- | --- |
| solutions/<solution-id>/CONTEXT.md | Mandatory identity and activity router |
| project/ | Mandatory canonical card, current state, baselines and template adoption |
| stages/<stage>/CONTEXT.md | Mandatory local work contract |
| stages/<stage>/references/ | Mandatory input/rule index; add relevant human input and capability references |
| stages/<stage>/output/ | Mandatory artifact index; create actual working outputs only when the activity produces them |
| output/delivery/<package-id>/ | Reviewed package manifest and acceptance pointers; created at actual delivery/review |
| output/handoff.md | Current stage navigation to exact package/artifacts and next permitted action; created only after actual review |

Components and delivery are stage outputs. There is no mandatory workspace-root component or delivery tree.

## Metadata

project-card.md records actual need, boundaries, owners, users and constraints. state.yaml tracks active increment, stage activity, decision/handoff pointers and blockers. Allowed statuses: not_started, in_progress, awaiting_review, accepted, changes_requested, blocked, not_applicable, superseded. State never grants approval.

baseline.yaml separately identifies approved definition, accepted POC/waiver, qualified candidate, deployed release and operational acceptance. Each populated entry identifies an exact package/revision and actual decision/evidence. template-lock.yaml pins adopted factory and selected guidance; record local amendments.

## References and outputs

Reference indexes map one task to exact file/section/version and evidence quality. Reusable guides can be referenced from ../../../../factory/reference-library/ relative to the stage directory. Never load all guides by default.

Persist material human contributions in references/human-inputs/<increment-id>/ with actual source/event, author where known, date, scope and disposition. Separate trusted direct instructions from attachments/quoted material.

Output indexes include artifact ID/path, purpose, owner, increment/revision, status and delivery/handoff pointers. Initially the table is empty. Small projects may use Markdown files rather than large folder trees.

## Artifact homes by phase

| Phase | Conditional output families |
| --- | --- |
| Definition | intake/requirements, proposal/architecture, database/API/frontend/interface proposals, workspace blueprint, poc-proposal/, decisions/, delivery/ |
| POC | design/, experiments/<experiment-id>/ (source, tests, results, evidence), assessment/, decisions/, delivery/ |
| Development | architecture/, components/<capability>/<component-id>/, infrastructure/, pipelines/, tests/, verification/<candidate-id>/, decisions/, delivery/<candidate-id>/ |
| Production | deployed-state/, operations/, decisions/, delivery/<release-id>/ |

Development source is the persistent canonical editable tree. Database source can contain schema/, migrations/ and tests/; API/MCP source can contain src/, contracts/ and tests/; frontend/scripts use appropriate native editable source. POC code remains experimental unless specifically reviewed and promoted. Production references the qualified source/artifact baseline; it does not create a competing editable copy.

Each selected family can have a matching references/<family>/ index. Link relevant design/input sections to that output task. Sensitive runtime data, secret values and large raw binaries belong in controlled stores with immutable identity/access references.

## Delivery and chain

Use [artifact formats](artifact-templates/CONTEXT.md). Delivery is a manifest and real acceptance record referencing material in canonical output homes, rather than copies of all outputs. Manifest paths are workspace-relative; stage contract paths are stage-relative.

Bind material files to immutable revisions/digests; bind directories to a complete file inventory or immutable published version. Do not include self-referential approval digests. Present the exact package and unresolved decisions before review.

Stage 02 consumes accepted Stage 01 output, Stage 03 consumes accepted Stage 02 output, and Stage 04 consumes a qualified Stage 03 output. Applicable earlier requirements remain canonical inputs. Additional human material is persisted and impact-reviewed. A handoff summary does not replace reading its declared artifacts.

## Exceptions and changes

A POC waiver needs a real reviewed Stage 02 assessment/decision/handoff; never invent experiment results. Late entry needs provenance and established equivalent predecessor acceptance. A later increment may reuse a still-valid accepted predecessor with explicit applicability assessment.

Changed accepted input triggers a change-impact record, identification of dependent artifacts/decisions, stale status for affected evidence/handoffs, targeted rework and required revalidation/review. Preserve unaffected accepted baselines and current production identity while development evolves.

Scripts can reach Production as an approved distributed version with usage/support evidence. Actual deployment/distribution and support acceptance remain distinct.

## Scoped execution and resume

Execute one bounded activity at a time. Prepare reviewable material before a checkpoint, persist the real decision and continue only authorized dependent work. A new agent resumes from project state, exact baseline and stage inputs without requiring chat memory.

For complete contracts and checks, use [the creation specification](repository-creation-specification.md).
