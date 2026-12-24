# Workspace creation factory

Create and explain solution workspaces; do not run their lifecycle here.

## Inputs

Human-supplied solution name/ID, need, purpose, known owners, constraints, assets and optional capability profile. Record unknown nonblocking values explicitly.

## Process

1. Read [workspace-guide.md](workspace-guide.md) and [instantiation-checklist.md](instantiation-checklist.md).
2. Select only applicable entries from [blueprints/CONTEXT.md](blueprints/CONTEXT.md). A blueprint is a provisional starting profile until Stage 01 review.
3. Copy [workspace-template/CONTEXT.md](workspace-template/CONTEXT.md) and its containing skeleton to a unique solutions/<solution-id>/ directory.
4. Substitute documented identity tokens; preserve local stage rules and navigation indexes.
5. Capture supplied need in Stage 01 references/human-inputs/<increment-id>/ with actual provenance. Set active increment only when one is established.
6. Pin the adopted factory content identity and selected guidance in project/template-lock.yaml.
7. Register the actual solution and validate paths, state and the four contracts. Report unresolved ownership/setup values.

## References

- [Version and upgrades](version.md)
- [Complete creation specification](repository-creation-specification.md)
- [Artifact formats](artifact-templates/CONTEXT.md)
- [Optional guidance](reference-library/CONTEXT.md)

Workspace instantiation creates no approval, handoff, qualified candidate or production fact. Upgrades require an explicit diff/impact review and preservation of local amendments.
