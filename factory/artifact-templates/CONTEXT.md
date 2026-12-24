# Artifact formats

Factory formats carry placeholders and no real project decisions. Instantiate a selected format in its canonical stage output, substitute every token, and preserve unknowns explicitly. Read only the format needed for the current activity.

| Format | Typical stage/use |
| --- | --- |
| [intake.md](intake.md) | 01: capture need |
| [requirements.md](requirements.md) | 01: measurable requirements |
| [solution-proposal.md](solution-proposal.md) | 01: solution design decision |
| [workspace-blueprint.md](workspace-blueprint.md) | 01: project folders and work scopes |
| [component-design.md](component-design.md) | 01/02/03: applicable component design |
| [poc-proposal.md](poc-proposal.md) | 01: feasibility experiment proposal |
| [experiment-plan.md](experiment-plan.md) | 02: exact approved experiment |
| [poc-assessment.md](poc-assessment.md) | 02: evidence or real waiver assessment |
| [verification.md](verification.md) | 03: exact candidate qualification |
| [approval-record.md](approval-record.md) | Any: record a genuine human decision |
| [handoff.md](handoff.md) | Any: reviewed output to next activity |
| [operational-handover.md](operational-handover.md) | 04: support acceptance |
| [change-impact.md](change-impact.md) | Any: changed accepted input |
| [human-contribution.md](human-contribution.md) | Any: traceable human input, persisted in stage references |
| [delivery-manifest.yaml](delivery-manifest.yaml) | Any: exact material package and predecessor identity |

Completed formats belong to stage outputs, with manifest/acceptance inside output/delivery/<package-id>/. Bind exact material files or defined file sets; do not hash an approval record into itself. Dynamic artifact tokens describe actual values to collect, not facts to infer.
