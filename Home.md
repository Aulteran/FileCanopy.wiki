# FileCanopy wiki

FileCanopy is a self-hosted, open-source file manager for folders that already exist on your disk. Your ordinary files stay where they are, as normal files and folders you can open without the app. The database stores metadata, not a replacement copy of your files.

**Status: first beta.** Images are published as `beta` on GitHub Container Registry. The `1.0.0` release is not published yet. Docker is the supported platform. Native Proxmox LXC is deferred and not supported. ARM64 is not shipped in the first beta.

## Start here

- [Quick start](Quick-start): run FileCanopy with Docker Compose and the published images.
- [Configuration](Configuration): every environment variable and what it does.
- [Users and sharing](Users-and-sharing): accounts, personal and shared folders, Confidential files.
- [Importing files](Importing-files): setup import, uploads, zip files, and the optional mailbox.
- [Backups](Backups): in-app backup jobs and the whole-install disaster-recovery script.
- [AI and OCR options](AI-and-OCR): everything optional. FileCanopy works fully without AI.
- [Reverse proxy](Reverse-proxy): HTTPS in front of FileCanopy, starting with Nginx Proxy Manager.
- [Upgrading and releases](Upgrading-and-releases): branches, image tags, and how to upgrade safely.
- [Security and reporting](Security-and-reporting): the security model and how to report a vulnerability.
- [Troubleshooting](Troubleshooting): common problems and where to look.

## Principles

- No AI is needed. AI and OCR are optional and never block basic file management.
- Private and Confidential content is never sent to cloud AI, including its extracted text or vectors.
- The web administrator does not get automatic read access to personal folders.
- Everything is audited. Deletions go to trash and can be undone.

## Where to get help

Ordinary bugs go to [GitHub issues](https://github.com/Aulteran/FileCanopy/issues). Do not post secrets, real documents or exploit details in public issues. For vulnerabilities, use the private route in [Security and reporting](Security-and-reporting).
