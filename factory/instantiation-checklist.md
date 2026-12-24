# Workspace instantiation checklist

- [ ] Resolve the actual solution need, name and a unique safe ID (lowercase letters, digits and hyphens; no platform-reserved names).
- [ ] Confirm solutions/<solution-id>/ stays inside this repository; preserve existing workspaces.
- [ ] Copy the entire workspace-template skeleton; do not copy sample approvals or execute stages.
- [ ] Replace all occurrences of `{{SOLUTION_ID}}` and `{{SOLUTION_NAME}}` in the copy. These are the only skeleton identity tokens.
- [ ] Complete project-card.md from known facts; record unknown owners/constraints explicitly.
- [ ] Record actual factory revision/content identity in template-lock.yaml and only selected blueprint/guidance identities.
- [ ] Retain initial null baselines and not_started stage states. Establish an active increment only from actual planned work.
- [ ] Persist supplied need under Stage 01 references/human-inputs/<increment-id>/ when an increment is established; record source/date/author/scope/disposition.
- [ ] Include all four stage CONTEXT.md, references/CONTEXT.md, local rules and output/CONTEXT.md files.
- [ ] Keep capability-specific implementation/reference folders conditional. Discovery inputs may justify provisional references; no mandatory mixed stack.
- [ ] Validate workspace/project links and predecessor paths. Planned outputs may not exist yet; label them as planned.
- [ ] Verify no unresolved identity tokens in actual workspace routing or metadata, no secret values, and no invented handoff/review/test/release.
- [ ] Confirm canonical output source is tracked by Git ignore rules.
- [ ] Update solutions/CONTEXT.md with actual identity, owner/status and workspace link.
- [ ] Report created path, adopted version, checks and remaining unknowns; route subsequent work to the workspace.

Dynamic identifiers such as <increment-id>, <candidate-id> and <component-id> describe future activity paths. Replace them with actual values when generating those artifacts; do not interpret them as existing evidence.
