# Guided onboarding from zero

This flow is for someone who has never used Second Brain, GitHub, or Notion. The user should be able to start by sharing the repository link and requesting setup, without editing Markdown or cloning anything. The assistant loads the engine, template, this guide and supported adapter documentation from the same ref. Instructions are descriptive; actual tool access depends on the assistant and device.

## 1. Start and interview

- Ask the conversation and recording languages first; then ask for profile, timezone, areas, entities, routines, schedule and boundaries according to skill section 6.
- Check for an existing explicit config. Resume or complete missing fields, do not duplicate an existing installation. If the specified source is inaccessible, stop and recover it.
- Explain the supported storage choice (Notion) and that Obsidian is planned, not yet available. Calendar and email are optional.

## 2. If the person has no Notion account

Ask: "Do you already have your own Notion account?"

If no:
1. Send the official [Notion homepage](https://www.notion.com/) and guide the person to sign up. Explain that they may choose a suitable free option if offered; do not initiate a paid subscription. The person must meet the service's eligibility requirements, obtain guardian approval if required, and personally handle terms, account creation and authentication.
2. Ask them to return when the account is ready. Never collect passwords, OTP codes, recovery codes, API tokens or other authentication secrets in the conversation.
3. If they need help, explain the visible steps or direct them to official help. Do not claim the account was created until the user confirms.

If yes: ask which authorized personal workspace to use, or whether they prefer a new one. Never assume the connected account belongs to the person.

## 3. Personal workspace and connector

1. Guide the person to the workspace switcher and choose/create the intended personal workspace. [Official workspace instructions](https://www.notion.com/help/create-delete-and-switch-workspaces).
2. Ask them to create/select a private root page (for example, Second Brain). Existing workspaces and pages can be reused; do not make pages public or share them with family members by default.
3. Guide the person to the assistant's app/connector settings and authorize the Notion connection for their own account and intended root only, with the minimum permissions necessary. [Official connections instructions](https://www.notion.com/help/add-and-manage-connections-with-the-api). Connector support and UI vary by platform.
4. Request the private root link if needed and fetch it using the selected connection. Verify identity and destination before any writes. A connected status by itself is not proof of access. If the connection is missing, read-only, denied, or points to the wrong workspace, explain how to fix it and pause the affected operations.
5. Ask whether the configuration will live privately on Notion or in a local file accessible to the assistant. Recommend a private Notion page for cloud-connected/device-independent use. Do not put the private link in GitHub.

## 4. Setup and resume

Present the configuration and the proposed changes under the verified root before saving anything. After explicit approval:
- Discover existing objects and reuse them. Create only missing Tasks, Projects, Areas, Resources and Journal databases with the engine schema and selected recording language.
- Create/propose Inbox and Today views and a Start here page with the PARA explanation and database descriptions. Archive is a status, Someday is a Project status, and Inbox is a view. No duplicate databases for these concepts.
- Preserve existing content and mappings, save actual verified identifiers in the private configuration, and read back created objects. If the connector cannot perform an operation, explain the available manual step and leave it pending.
- If setup is interrupted, summarize confirmed answers and pending actions in the conversation; on resume, discover existing approved objects before repeating operations. Never persist unapproved profile details in a public location.

## 5. First-use verification

Read the saved configuration and query Tasks and Journal in read-only mode. Confirm the intended account, root and language. Offer a first daily plan, show the proposal and obtain confirmation before recording it. Verify any recorded entry. Explain how to capture tasks, debrief, perform a weekly review and reopen the assistant from another device. When supported, provide a copyable private instruction with the repository/ref and the user's own configuration link; do not claim that every assistant supports persistent instructions or synchronized connectors.

Report completed steps and remaining blockers honestly. Notion access and account setup must be accomplished by the user where required; a successful synthetic test is not proof of all devices or accounts.
