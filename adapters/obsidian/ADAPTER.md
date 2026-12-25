# Obsidian adapter (planned)

Status: design only. Not available for live operations in the current release. Do not create, read, or modify a vault as a Second Brain storage backend until the adapter is implemented and accepted.

## Proposed approach

Use a user-selected private vault and Markdown notes with structured frontmatter. Store configuration outside the shared repository. Use stable logical record IDs and links rather than relying exclusively on note names. Map projects, areas, resources, tasks and Journal records to a documented vault layout. Archive by status and keep references intact. Keep one Journal record per local date and derive the Inbox from unclassified tasks.

## Implementation requirements

- A verified filesystem or authorized vault integration with read/write capability. A cloud assistant must not assume access to local notes or synced files.
- An explicit vault root and actual scope enforcement, including path traversal and symlink protections; never access files outside it.
- A versioned Markdown/frontmatter schema, unique record identifiers, status/relationship mapping and safe update semantics.
- Preserve unknown fields and user edits. Detect conflicting changes. No silent migration from Notion and no dual writes.
- Test access restrictions, duplicate detection, dates/time zones, interrupted writes, links, archive behavior and existing vault preservation.
- Pass the common [acceptance tests](../../docs/acceptance-tests.md) using disposable fixtures before enabling the adapter.

The vault layout and implementation are intentionally not finalized. Existing Notion users remain on Notion.
