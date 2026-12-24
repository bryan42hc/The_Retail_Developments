# Development Repository Template

A reusable ICM repository for multiple independent software solutions. Each solution can use one stack or a combination: Power Platform, APIs, databases, frontend applications, scripts, integrations or MCP-server development.

All new and updated documentation in this repository must be written in English. Original source material in another language may be preserved when provenance requires it, with an English explanation or translation.

## Start a new repository

Use GitHub's **Use this template → Create a new repository** action. The new repository inherits the factory and guidance, with an empty solution registry. Assign its maintainer and adapt repository identity/purpose in CODEX.md and this README.

To create a solution, give an AI its actual name, need, known constraints and owners. Start at [factory/CONTEXT.md](factory/CONTEXT.md) and follow the [instantiation checklist](factory/instantiation-checklist.md).

Example request:

> Create a workspace in solutions/ for the project I describe below. Follow factory/CONTEXT.md and ICM-MSW-4 version 1.0.0. Capture my need as Stage 01 input, leave unknown owners explicit, instantiate all four stage contracts, select only relevant capabilities, update the solution registry and validate the scaffold. Do not invent approvals or execute the lifecycle.

Supply the project's need and actual information after that request.

## Repository layout

```text
factory/
  workspace-template/       reusable project metadata and four stage skeletons
  artifact-templates/       formats for proposals, evidence, decisions and handoffs
  reference-library/        optional capability guidance
  blueprints/               optional starting profiles
solutions/
  CONTEXT.md                registry; initially empty
  <solution-id>/            created only for an actual project
    project/
    stages/
      01-definition-and-proposal/
      02-proof-of-concept/
      03-development/
      04-production/
```

Every stage contains references/, CONTEXT.md and output/. The factory creates workspaces; project activities run in the workspace stages.

## Four stages

1. **Definition and Proposal:** intake, discovery, measurable requirements, solution/workspace design and POC proposal.
2. **Proof of Concept:** bounded experiments, evidence and feasibility decision, or a genuinely approved waiver.
3. **Development:** canonical source, infrastructure definitions, tests and a qualified release candidate.
4. **Production:** approved release/distribution, observed deployed state, operations and support acceptance.

Reviewed output from one stage becomes input to the next, together with persisted human contributions. Delivery packages live under each stage's output/delivery/ and reference artifacts in their canonical homes.

No stack is mandatory. Create capability folders when selected by the design. A scripts-only project can release an approved distributed script version; it does not need hosted infrastructure.

## Navigation

- [AI operating instructions](CODEX.md)
- [Factory entry point](factory/CONTEXT.md)
- [Workspace structure and lifecycle guide](factory/workspace-guide.md)
- [Solution registry](solutions/CONTEXT.md)
- [Complete creation specification](factory/repository-creation-specification.md)

Template: **ICM-MSW-4 v1.0.0**. Initial owners remain unassigned until identified. This scaffold records no actual project approvals, tests or deployments.
