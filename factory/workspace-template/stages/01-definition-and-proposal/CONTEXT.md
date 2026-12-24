# Stage 01: Definition and Proposal

Capture the need and produce a reviewable solution/workspace design and POC proposal.

## Inputs

| Source | File/Location | Section/Scope | Why |
| --- | --- | --- | --- |
| Human | references/human-inputs/<increment-id>/ | Current request and relevant supplied material, when present | Actual need and constraints |
| Project | ../../project/project-card.md | Identity, owners and known scope | Project context |
| Project | ../../project/state.yaml | Active increment and existing decisions | Select the work |
| Project | ../../project/baseline.yaml | Approved design/deployed release, if present | Existing solution constraints |
| Reference | references/definition-rules.md | Current activity's rules | Definition quality |
| Reference | references/CONTEXT.md | Applicable business/capability entries | Select only needed guidance |

## Process

1. Resolve the solution, increment, source quality and current need.
2. Capture intake; investigate existing assets and dependencies using scoped evidence.
3. Write requirements with measurable acceptance and distinguish facts/assumptions.
4. [Checkpoint] Present need, scope and acceptance criteria for human correction.
5. Compare viable options, including reuse and a smaller solution.
6. Design runtime components/interfaces/data/identity/environments and quality/operation.
7. Design this workspace's applicable output/reference categories and task scopes.
8. Propose the POC hypotheses, intended validation, pass/stop measures and boundaries.
9. [Checkpoint] Present the complete proposal, uncertainties and requested decision.
10. Apply feedback, audit and revise failures before publishing accepted material.
11. Record actual review, publish delivery/handoff and update project state/baseline.

## Checkpoints

| After Step | Agent Presents | Human Decides |
| --- | --- | --- |
| 3 | Need, discovery, scope, requirements and acceptance | Whether the problem and boundaries are correct |
| 8 | Solution/workspace design, options and POC proposal | Approve, request changes or reject; identify the authorized next activity |

## Audit

| Check | Pass Condition |
| --- | --- |
| Need coverage | Outcomes and users trace to the stated problem |
| Requirements | Acceptance is measurable and unresolved blockers have owners |
| Design | Required capabilities/interfaces/trust boundaries are covered |
| Conditional structure | Selected folders match actual capabilities; unrelated categories are omitted |
| POC proposal | Hypotheses and measures address the design's uncertainties |
| Evidence and review | Claims have sources/status; actual decision and exact revisions are recorded |

## Outputs

| Artifact | Location | Format |
| --- | --- | --- |
| Need/discovery/requirements | output/needs/ | Markdown |
| Solution/workspace proposal | output/proposal/ | Markdown and text-based diagrams |
| Selected capability designs | output/proposal/<capability>/ | Markdown/schema as applicable |
| POC proposal | output/poc/poc-proposal.md | Markdown |
| Human decisions | output/decisions/ | Markdown with real review references |
| Accepted definition package | output/delivery/<definition-package-id>/ | Manifest and acceptance |
| Handoff to Stage 02 | output/handoff.md | Exact accepted outputs and next action |

## Handoff and rerun

Stage 02 consumes this accepted output plus human additions. Do not implement
the POC here. Changed scope/design invalidates affected downstream approvals.
Keep reviews/history and update only relevant artifacts.
