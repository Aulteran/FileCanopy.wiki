# Security and reporting

## Report a vulnerability

Use [GitHub private vulnerability reporting](https://github.com/Aulteran/FileCanopy/security/advisories/new). A GitHub account is required.

- Do not post exploit details, sensitive logs or affected documents in public issues.
- Include the affected version or commit, your deployment, a minimal synthetic reproduction, the impact, and any workaround.
- Do not send real documents, passwords, tokens or recovery keys.
- Test only systems you own or have permission to assess.

Ordinary bugs go to [GitHub issues](https://github.com/Aulteran/FileCanopy/issues). There is no acknowledgement deadline or bounty. Security fixes target the latest published beta.

## Security model

- Your ordinary files are portable files on disk. The database stores metadata.
- Every endpoint, preview, search, export, background job, email and MCP tool checks access centrally.
- The web administrator has no automatic read access to personal folders.
- Confidential content requires reauthentication and locks after five minutes idle. The lock is enforced on the server.
- Private and Confidential content is never sent to cloud AI.
- AI never applies permission changes, deletions, privacy downgrades, collection creation or PDF splits without approval.
- Containers run as non-root with read-only roots, no capabilities and no privilege escalation. Only the web port is published, on `127.0.0.1`.
- MCP is disabled by default, read-only, and scoped.
- Email sender addresses alone do not establish identity. Unknown senders are quarantined.

## What the host can see

FileCanopy does not protect against the host, the hypervisor, or the storage administrator.

- Anyone with host access can read plaintext files, the database, app secrets and backups.
- Confidential is an app lock, not disk encryption or end-to-end encryption.
- Protect the host, the disk and backups independently.

## Known limits

No external security audit has been done. Backup key and backup job changes are pending independent review. See [Troubleshooting](Troubleshooting) and the project's known-issues list for details.
