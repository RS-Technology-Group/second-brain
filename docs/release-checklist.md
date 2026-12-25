# Public release checklist

Baseline: version 0.2 already exists in Git. Proposed next release: 0.3.0 (not published by these documents).

- [ ] Review and approve the change on a separate branch; preserve the current main until approval.
- [ ] Confirm effective collaborators, teams, organization base permissions, deploy keys and connected app permissions with an administrator.
- [ ] Inspect all branches/tags and PR discussions, commit metadata, releases, logs and artifacts for personal data. Run a dedicated secret scanner against all reachable refs; address findings before public visibility.
- [ ] Confirm private Notion configuration and databases are not shared beyond each user's intended audience; do not put links or IDs into release materials.
- [ ] Run the disposable-workspace acceptance tests with the Notion adapter and intended assistant devices, including the link-only first-time flow, user-guided account setup, scope verification, interrupted onboarding and first-use check. Do not claim Obsidian support.
- [ ] Review Apache 2.0 distribution terms, copyright/attribution and public visibility implications. Public copies cannot reliably be recalled.
- [ ] Obtain maintainer approval before changing repository visibility.
- [ ] Configure main branch protection/rulesets when available (prevent force pushes/deletion, require review where practical).
- [ ] Create the approved version tag and release notes after the merge; report actual validation status and known limitations.

Do not publish or change permissions as a side effect of preparing this checklist.
