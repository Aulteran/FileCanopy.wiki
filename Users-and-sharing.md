# Users and sharing

## Accounts

- The first account is the administrator, created during setup with the one-time token. There are no default credentials.
- Administrators create accounts or send invitations. Invitations and password-reset emails need outbound mail (`FILECANOPY_SMTP_*`). Without mail, the administrator shares the link.
- Sign-in uses a password. If you configure OIDC (`FILECANOPY_OIDC_*`), a single sign-on button appears too. Password sign-in stays available unless the administrator turns on provider-only sign-in.
- A sign-in limit applies per address: 40 failures per 15 minutes. Behind a proxy, set `FILECANOPY_TRUSTED_PROXIES` so each visitor is counted separately. See [Reverse proxy](Reverse-proxy).

## Personal and shared folders

- Each person has a **personal folder**. Other people cannot read it.
- The **shared folder** is visible to people you grant access to.
- **The web administrator has no automatic read access to personal folders.** Administrative powers cover accounts and settings, not everyone's files. The host administrator, though, can read plaintext files on disk. See [Security and reporting](Security-and-reporting).

## Sharing

Grant access on a folder or file to a person or group, with the permission level the sharing dialog offers. Changes to permissions are audited. Access is checked on every request, including previews, search, collections, exports and background jobs.

## Confidential files

Confidential content adds protection on top of normal sharing:

- Opening it requires a fresh PIN or password (reauthentication).
- The Confidential area locks after five minutes of user idle time. The lock is enforced by the server. Background jobs do not extend it.
- Confidential files are never indexed for search and never sent to cloud AI, including their extracted text and vectors.

Confidential is an access lock, not disk encryption. Anyone with host access can read the files on disk.

## Trash and undo

Deleting moves items to trash. Trash and undo work as the app specifies. FileCanopy does not keep full binary version history.

## Activity log

Actions on files and accounts are recorded in the activity (audit) log. Use it to check who changed what after a restore, an upgrade, or a permission change.
