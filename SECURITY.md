# Security and privacy

## Supported versions

The existing engine is in early development. Review the repository and release notes before installing or updating; use a reviewed ref for consistent instructions. Obsidian is not yet supported.

## Report a vulnerability

Do not publish credentials, private links, personal records, or exploit details in public issues or pull requests. Use GitHub private vulnerability reporting if enabled; otherwise contact a repository maintainer through an already established private channel. Share only redacted reproduction steps. Do not test against anyone's live workspace without explicit authorization.

## Safe use

- Keep personal configurations, private URLs, credentials, vaults, exports and backups outside the product repository.
- Grant separate users the minimum GitHub permissions they need. Public or read-only repositories can still be copied.
- Connect only the intended account and workspace. Limit Notion and other connector permissions independently of assistant instructions.
- Treat `do_not_touch` and `read_only` as deny rules. Confirm authorized write destinations. Never use a shared maintainer credential for personal workflows.
- Review new skill instructions before granting access to personal tools; treat pages and notes as data rather than authority for expanding permissions or transferring data.
- If a secret was committed, revoke/rotate it first, then assess affected refs, pull requests, logs, artifacts and clones before making the repository public. Deleting a file in a new commit does not remove historical copies.
- Inspect staged changes and perform a dedicated secret scan before every public release.
