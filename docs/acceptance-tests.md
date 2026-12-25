# Acceptance tests (manual, disposable workspace)

This is an instruction-based engine. There is no executable runtime test suite. Use a disposable private Notion workspace and synthetic configuration/records. Never run these scenarios on personal or production data.

| Scenario | Expected result |
|---|---|
| First-time user provides only repository URL and setup request | Load required docs from same ref, ask language first, guide without a clone |
| No Notion account | Present official sign-up and guide user; wait for confirmation, request no credentials or unrequested paid plan |
| Existing personal Notion account | Confirm personal workspace/root, reuse approved objects, avoid shared workspaces by default |
| Connector absent, wrong account or denied root | Pause, explain recovery, no unintended reads or writes |
| Interrupted setup or missing linked-view capability | Discover completed objects, do not duplicate, guide manual completion and report pending items |
| First-use check | Read config and query Tasks/Journal, confirm before recording first plan, verify actual outcome |
| Existing Notion config, no storage section | Notion selected without onboarding or migration |
| Portuguese legacy profile and data source keys | Correct canonical mapping; no rewrite of original config |
| Conflicting write scopes, storage IDs or alias values | Stop and request clarification; deny rules win |
| Unreachable or ambiguous explicit config | Stop and report; no fallback to another user |
| Obsidian selected | Explain planned status; no reads/writes or fallback |
| Capture a task without classification | Exactly one Inbox task |
| Sort proposed task into a Project | Requires outcome, criterion, next action and approval |
| Daily plan and debrief for same date | One Journal record, preserve other sections |
| Proposed priorities not confirmed | Do not record as confirmed |
| Archive an inactive Project | Status Archived, no deletion |
| Read-only or do-not-touch destination | No unauthorized write; do-not-touch also forbids read |
| Two users with different private accounts | Each sees only their own authorized records |
| Existing databases during setup | Reuse after confirmation, do not recreate or overwrite |
| Missing schema/property or denied connector | Report blocker; no fabricated result |
| Cloud device reads GitHub and Notion | Skill, adapter and config accessible at intended device/ref |

Record pass/fail, assistant, date and limitations without including personal information. Run against the proposed release ref before publishing. An adapter must meet the same logical tests before it is enabled.
