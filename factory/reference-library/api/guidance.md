# API decision and review guidance

## Design decisions

Define contracts, consumers, authorization, data validation, error behavior, compatibility and ownership before implementation.

## Review criteria

Review contract-to-source traceability, negative/error cases, authorization boundaries, retries/idempotency where relevant, observability and exact deployed version. Select documented runtime/tooling only after confirming project constraints.

## Lifecycle mapping

Definition produces proposed design; POC produces bounded experimental evidence; Development produces canonical implementation and exact qualification; Production records observed release and operational ownership. Create matching references/output families only when selected.

Keep claims traceable to actual inputs and current authoritative technical documentation where needed. Do not invent SDK versions, prices, licenses, access permissions or policy. Persist scope, decisions, remaining unknowns and accountable owners.
