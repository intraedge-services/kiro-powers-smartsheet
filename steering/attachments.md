# Attachments

Guide for attaching links and managing file references in Smartsheet.

## Attachment Types

Smartsheet supports these attachment types:
- **LINK** — generic URL
- **GOOGLE_DRIVE** — Google Drive file or folder
- **BOX_COM** — Box file
- **DROPBOX** — Dropbox file
- **ONEDRIVE** — OneDrive file
- **EGNYTE** — Egnyte file or folder
- **EVERNOTE** — Evernote note

**Note**: Dropbox, Egnyte, and Evernote are not supported for Smartsheet.gov accounts.

## Attachment Sub-Types

For Google Drive and Egnyte attachments, you can specify a sub-type:
- DOCUMENT, SPREADSHEET, PRESENTATION, PDF, DRAWING (Google Drive)
- FOLDER (Egnyte)

## Attaching URLs

**To a sheet:** Use `attach_url_to_sheet` with the sheet ID, URL, and attachment type.

**To a row:** Use `attach_url_to_row` with the sheet ID, row ID, URL, and attachment type.

**To a comment:** Use `attach_url_to_comment` with the sheet ID, comment ID, URL, and attachment type.

## Listing Attachments

**All attachments on a sheet:** Use `list_attachments` — includes attachments at all levels (sheet, row, and discussion). Paginated, max 100 per page.

**Attachments on a specific row:** Use `list_row_attachments` — only attachments directly on that row.

**Attachments in a discussion:** Use `list_discussion_attachments` — attachments from all comments in the discussion.

## Getting Attachment Details

Use `get_attachment` to retrieve metadata including name, type, URL, size, and timestamps. For file attachments, the response includes a temporary download URL with an expiration time.

## Deleting Attachments

Use `delete_attachment` to permanently remove an attachment. This is irreversible.

## Common Patterns

**Attach a reference document to a project sheet:**
1. `search` to find the sheet
2. `attach_url_to_sheet` with the document URL and type LINK

**Link a Google Doc to a specific task row:**
1. `get_sheet_summary` to find the row
2. `attach_url_to_row` with the Google Drive URL, type GOOGLE_DRIVE, and sub-type DOCUMENT

**Review all files attached to a sheet:**
1. `list_attachments` to see all attachments
2. `get_attachment` for download URLs on specific files

**Attach supporting evidence to a discussion:**
1. Find or create the discussion
2. `attach_url_to_comment` with the relevant URL
