# Notion adapter

Status: supported by the existing engine. No data migration required for existing users.

## Configuration

Use a private configuration source. Select `storage.adapter: notion`; legacy configs with explicit Notion capabilities or data source identifiers still work. Use the user's own authorized Notion connection and selected root. Resolve the database and its data source separately. Use exact IDs and property values, not title guesses across workspaces. Apply `notion.property_map` when labels differ; read schema before writes.

## First-time account setup

Follow the [guided onboarding](../../docs/onboarding.md) and skill section 6. Ask whether the person has their own account, guide sign-up if needed, confirm the personal workspace/private root, then verify the connector by fetching that exact root. The user handles authentication and consent. Propose setup writes only after read access succeeds and explicit authorization is confirmed. If a required operation is unavailable, pause it and explain a manual path; never substitute another account. Existing users and interrupted installations reuse verified records.

## Operations

| Logical operation | Notion mapping |
|---|---|
| Locate records | Fetch configured databases/data sources and read their schema |
| List | Query configured data source with date/status filters |
| Capture | Create a task page in the configured Tasks data source, no Project or Life area unless explicitly provided |
| Classify | Update confirmed fields/relations; avoid duplicate records |
| Archive | Update status, never delete |
| Journal | Query exact local date; update one existing page or create it if absent after confirmation |
| Onboarding | Discover existing databases under the authorized root; propose missing objects, then create only after approval |
| Start here / Today | Use existing pages when present; propose missing or partial updates |

Use the engine's logical schema in section 8 and the user's recording language. Preserve other page content and map property/status labels explicitly. If an ID is missing, duplicate results exist, or a schema mapping is ambiguous, stop and ask. Do not search unrelated workspaces or recreate a database merely because the connection cannot access it.

Before a write verify explicit destination authorization and actual tool permissions. If access fails, report the failure and do not fall back to another workspace or adapter. Confirm the result by reading the changed record when possible. Never expose private IDs in the shared GitHub repository.
