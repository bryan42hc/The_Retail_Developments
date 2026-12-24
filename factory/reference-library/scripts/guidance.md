# Scripts decision and review guidance

## Design decisions

Define inputs/outputs, execution environment, identity, safe reruns, failure behavior and operator boundaries. Select runtime/dependencies explicitly.

## Review criteria

Review parameter validation, bounded scope, error handling, meaningful verification, distribution identity and support instructions. Avoid secrets in source/logs. Production may be an approved distributed script with usage readiness.

## Lifecycle mapping

Definition produces proposed design; POC produces bounded experimental evidence; Development produces canonical implementation and exact qualification; Production records observed release and operational ownership. Create matching references/output families only when selected.

Keep claims traceable to actual inputs and current authoritative technical documentation where needed. Do not invent SDK versions, prices, licenses, access permissions or policy. Persist scope, decisions, remaining unknowns and accountable owners.
