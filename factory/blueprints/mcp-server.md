# MCP server starting blueprint

## Applicability

Select when the actual solution need matches this profile. It is a provisional starting point; Stage 01 decides the actual architecture, folder selection and reviewer requirements.

## Guidance selection

- [mcp-server guidance](../reference-library/mcp-server/CONTEXT.md)
- [architecture guidance](../reference-library/architecture/CONTEXT.md)
- [security guidance](../reference-library/security/CONTEXT.md)
- [quality guidance](../reference-library/quality/CONTEXT.md)
- [operations guidance](../reference-library/operations/CONTEXT.md)

## Conditional artifact homes

Definition: selected design/requirements and POC proposal. POC: bounded experiments or real reviewed waiver. Development: output/components/<selected-capability>/<component-id>/ with native source, contracts/tests as applicable. Production: exact distribution/deployed-state and operational acceptance references.

Build and qualify the server itself with client/protocol/tool-contract evidence. Select hosting, database, integrations or scripts only as required. This is a product profile, not a mandatory connector for the repository.

## Creation and handoffs

Instantiate all four local stages and mandatory indexes/rules. Do not precreate every capability family or generate fake results/decisions. Pass exact reviewed outputs to the next stage plus persisted human contributions. Record selected profile/guidance versions in template-lock.yaml.
