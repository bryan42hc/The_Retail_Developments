# Database decision and review guidance

## Design decisions

Determine whether persistent storage is needed. Define entities, keys, relationships, ownership, lifecycle/sensitivity, access and integrity rules. Separate proposed, experimental, implemented and observed schemas.

## Review criteria

Review query patterns, migration compatibility, access controls, concurrency, retention constraints and restore evidence. Keep canonical schema/migrations/tests in Development; pin deployed migration/schema revision in Production.

## Lifecycle mapping

Definition produces proposed design; POC produces bounded experimental evidence; Development produces canonical implementation and exact qualification; Production records observed release and operational ownership. Create matching references/output families only when selected.

Keep claims traceable to actual inputs and current authoritative technical documentation where needed. Do not invent SDK versions, prices, licenses, access permissions or policy. Persist scope, decisions, remaining unknowns and accountable owners.
