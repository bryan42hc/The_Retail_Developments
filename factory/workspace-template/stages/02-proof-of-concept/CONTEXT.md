# Stage 02: Proof of Concept

Develop a bounded experiment and assess whether the approved solution is feasible.

## Inputs

| Source | File/Location | Section/Scope | Why |
| --- | --- | --- | --- |
| Previous stage | ../01-definition-and-proposal/output/handoff.md | Accepted package and selected paths/revisions | Resolve the approved definition |
| Previous stage | ../01-definition-and-proposal/output/proposal/ | Relevant accepted architecture/workspace sections | Design under test |
| Previous stage | ../01-definition-and-proposal/output/poc/poc-proposal.md | Hypotheses, limits and measures | Proposed POC |
| Previous stage | ../01-definition-and-proposal/output/needs/acceptance-criteria.md | Relevant criteria | Business/quality alignment |
| Human | references/human-inputs/<increment-id>/ | Additional context/feedback, when present | Current human contribution |
| Project | ../../project/state.yaml | Active increment/decision pointers | Correct work context |
| Reference | references/poc-rules.md | Experiment/assessment rules | Scope and evidence quality |
| Reference | references/CONTEXT.md | Selected capability/environment/quality entries | Applicable constraints |

## Process

1. Read the handoff and verify accepted material revisions and authority.
2. Incorporate human input; reopen Definition if it materially changes the proposal.
3. Write a detailed experiment plan: implementation, data/environment, pass/stop criteria,
   evidence method, time/cost limits and cleanup.
4. [Checkpoint] Present the plan and any concrete external actions for scoped approval.
5. Implement and validate the approved experiment in isolated conditions.
6. Record results per hypothesis, including failures, limitations and evidence identity.
7. Assess architecture implications, production gaps and code reuse suitability.
8. [Checkpoint] Present feasibility, gaps and proceed/rework/repeat/stop recommendation.
9. Audit, revise documentation failures, and record the human investment decision.
10. Publish accepted POC output and handoff; update state and affected baselines.

## Checkpoints

| After Step | Agent Presents | Human Decides |
| --- | --- | --- |
| 3 | Detailed experiment and action boundaries | Approve/adjust execution scope and limits |
| 7 | Results, evidence, implications and production gaps | Proceed, redesign, repeat, stop or accept a justified POC waiver |

## Audit

| Check | Pass Condition |
| --- | --- |
| Predecessor | Correct accepted definition and human changes are resolved |
| Experiment fidelity | Execution corresponds to approved scope and deviations are identified |
| Results | Each hypothesis has evidence and an honest pass/fail/inconclusive outcome |
| Isolation | Data/resources and cleanup meet approved boundaries |
| Production assessment | Reuse and missing engineering are explicit |
| Investment decision | Actual human outcome governs the next step |

## Outputs

| Artifact | Location | Format |
| --- | --- | --- |
| Detailed POC design | output/design/ | Markdown and selected design artifacts |
| Experimental implementation | output/experiments/<experiment-id>/components/ | Source, if required |
| Tests/results | output/experiments/<experiment-id>/ | Tests and evidence/results |
| Feasibility/gap/reuse assessment | output/assessment/ | Markdown |
| Execution/investment decisions | output/decisions/ | Review records |
| Accepted POC package | output/delivery/<poc-package-id>/ | Manifest and acceptance |
| Handoff to Stage 03 | output/handoff.md | Accepted POC output and next action |

## Handoff and rerun

Stage 03 consumes the accepted assessment, experiment evidence and selected
reusable artifacts. POC code is experimental until explicitly reviewed for
promotion. Repeat experiments under separate IDs. If the POC is waived, publish
a real waiver assessment/decision/handoff; do not invent experiment results.
