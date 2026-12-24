# Hybrid frontend and backend starting blueprint

## Applicability

Select when the actual solution need matches this profile. It is a provisional starting point; Stage 01 decides the actual architecture, folder selection and reviewer requirements.

## Guidance selection

- [frontend guidance](../reference-library/frontend/CONTEXT.md)
- [api guidance](../reference-library/api/CONTEXT.md)
- [architecture guidance](../reference-library/architecture/CONTEXT.md)
- [integrations guidance](../reference-library/integrations/CONTEXT.md)
- [security guidance](../reference-library/security/CONTEXT.md)
- [quality guidance](../reference-library/quality/CONTEXT.md)
- [operations guidance](../reference-library/operations/CONTEXT.md)

## Conditional artifact homes

Definition: selected design/requirements and POC proposal. POC: bounded experiments or real reviewed waiver. Development: output/components/<selected-capability>/<component-id>/ with native source, contracts/tests as applicable. Production: exact distribution/deployed-state and operational acceptance references.

Define frontend/backend contracts and identity boundaries. Select database/infrastructure as required. Each component may use a different approved stack; the workspace remains one solution.

## Creation and handoffs

Instantiate all four local stages and mandatory indexes/rules. Do not precreate every capability family or generate fake results/decisions. Pass exact reviewed outputs to the next stage plus persisted human contributions. Record selected profile/guidance versions in template-lock.yaml.
