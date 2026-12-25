# Architecture and adapter contract

Second Brain is a set of assistant instructions, not a hosted service or executable application. The shared repository stores only the engine, generic templates and adapter documentation. Each user owns their configuration, records and connected accounts.

## Layers

1. Engine: `skill/SKILL.md` owns PARA, capture, planning, debrief, weekly review and consent rules.
2. Configuration: a private Notion page or local file defines profile, capabilities, account scope, permitted writes and storage identifiers.
3. Storage adapter: translates logical operations into the selected tool. Notion is supported; Obsidian is planned. Calendar and email are independent capabilities.

The configuration source and record storage are distinct decisions. A local configuration does not imply local record storage, nor does a Notion configuration require every capability to use Notion.

## Logical interface

| Record | Required operations |
|---|---|
| Task | List by date/status, capture to Inbox, update confirmed properties |
| Project | List, create, update status/completion criterion, relate tasks |
| Area | List, create, update status/standard |
| Resource | List, search/tag, create, archive |
| Journal | Find by exact local date, create if absent, update only confirmed sections and fields |
| Start here / Today | Discover, propose setup, create only after approval |

Logical fields and states are defined in skill section 8. The Inbox is a view of tasks with no Project or Life area, not duplicated storage. Archive is a status, not deletion. Someday is a Project status, not an active commitment. Entity and Life area remain distinct.

## Adapter responsibilities

- Identify the user-approved storage account and root, resolve records and schema, and check connector/file permissions before actions.
- Map canonical fields to storage fields without losing existing values or changing the user's recording language.
- Respect `do_not_touch` (no read/no write), `read_only` (no write), and explicit `write_allowed`. Deny overrides allow.
- Preserve unrelated content, avoid duplicate Journal dates, and report errors or partial results. Never switch destinations or fabricate successful writes.
- Never access another person's configuration or write private data to the shared repository.
- Support read-only discovery before proposing any onboarding writes.
- Describe supported operations and pass the acceptance tests before being enabled.

No runtime abstraction library is required at present; this is a documented contract for assistant implementations.
