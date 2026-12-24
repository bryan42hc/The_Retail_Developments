# MCP-server development decision and review guidance

## Design decisions

Treat the MCP server as the product under development. Identify intended clients, applicable protocol/SDK versions, tools/resources/prompts, schemas and deployment mode. Confirm versions against primary documentation when implementing.

## Review criteria

Review authentication/authorization, input validation, least privilege, tool side effects, untrusted returned content, compatibility, contract tests and observability. Building another project with this repository does not require an MCP connection.

## Lifecycle mapping

Definition produces proposed design; POC produces bounded experimental evidence; Development produces canonical implementation and exact qualification; Production records observed release and operational ownership. Create matching references/output families only when selected.

Keep claims traceable to actual inputs and current authoritative technical documentation where needed. Do not invent SDK versions, prices, licenses, access permissions or policy. Persist scope, decisions, remaining unknowns and accountable owners.
