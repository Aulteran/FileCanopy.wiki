# Importing files

FileCanopy works with real folders. Files you import stay ordinary files in the library.

## Setup import

On first use, you can scan an existing folder in the library and bring it under management. The import shows a review step before anything is added, so you can check what will be imported. The scan runs in the background; a banner shows its progress. Scans can be paused and resumed.

## Uploads and folder uploads

- Upload single files or whole folders from the browser.
- Each file is capped by `FILECANOPY_MAX_UPLOAD_BYTES` (10 GiB by default).
- A folder upload is capped by `FILECANOPY_MAX_IMPORT_ENTRIES` (100,000 entries per batch).
- Up to `FILECANOPY_MAX_OPEN_FOLDER_UPLOADS` (5) folder uploads can be open at once.
- If an upload is interrupted, it appears under unfinished uploads. Resume it or discard it there.

## Zip files

Zip archives are accepted within `FILECANOPY_MAX_ZIP_BYTES` (compressed) and `FILECANOPY_MAX_ZIP_UNCOMPRESSED_BYTES` (uncompressed). Archives that exceed these limits, or that try to write outside their folder, are refused.

Import entries are kept for `FILECANOPY_IMPORT_ENTRY_RETENTION_DAYS` (90 days by default).

## Mail intake (optional)

FileCanopy can read one mailbox over IMAP so people can email documents in. Messages from a recognized person are filed as if that person had uploaded them. Unknown or untrusted senders are held in quarantine.

- Set `FILECANOPY_IMAP_*` in `.env`. The two intake addresses must differ, and `FILECANOPY_IMAP_AUTHSERV_ID` is required to accept any mail. See [Configuration](Configuration#sign-in-mail-and-oidc).
- Use an app password. FileCanopy only reads: it never deletes, moves or flags messages.
- A sender address alone is not proof of identity. Mail is matched to a person only through the rules above.

## Converting Office files and scanned pages

Office previews need the optional `converter` profile. Searchable text from scanned PDFs and pictures needs the optional `ocr` profile. Both are off by default. See [AI and OCR options](AI-and-OCR).
