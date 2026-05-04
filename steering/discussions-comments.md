# Discussions and Comments

Guide for managing conversations and collaboration in Smartsheet.

## Understanding Discussions

Smartsheet has two levels of discussions:
- **Sheet-level discussions** — conversations about the sheet as a whole
- **Row-level discussions** — conversations about a specific row

Each discussion contains one or more comments. The discussion title is auto-generated from the first 100 characters of the initial comment.

## Listing Discussions

**All discussions on a sheet:** Use `list_sheet_discussions` — returns both sheet-level and row-level discussions.

**Discussions on a specific row:** Use `list_row_discussions` — returns only discussions for that row.

**Options:**
- Set `include_comments: true` to include comment text in the response
- Set `include_attachments: true` to include attachment metadata
- Results are paginated (default 100 per page, max 100)

## Reading a Discussion

Use `get_discussion` with the sheet ID and discussion ID to get full details including all comments and attachments.

## Creating Discussions

**On a sheet:** Use `create_discussion_on_sheet` with a comment object containing the text.

**On a row:** Use `create_discussion_on_row` with the sheet ID, row ID, and a comment object.

The discussion title is automatically generated from the first 100 characters of your comment text.

## Adding Comments

Use `add_comment` to reply to an existing discussion. Requires the sheet ID, discussion ID, and comment text (minimum 1 character).

## Updating Comments

Use `update_comment` to modify an existing comment. Only the user who created the comment can update it.

## Deleting Comments and Discussions

**Delete a comment:** Use `delete_comment` — permanent and irreversible. Only the creator can delete their comment.

**Delete a discussion:** Use `delete_discussion` — permanently removes the entire discussion thread and all its comments.

**Warning**: Both operations are irreversible. Verify the correct IDs before deleting.

## Common Patterns

**Add feedback to a task row:**
1. `get_sheet_summary` to find the row
2. `create_discussion_on_row` with your feedback as the comment text

**Review all conversations on a sheet:**
1. `list_sheet_discussions` with `include_comments: true`
2. For detailed thread view, use `get_discussion` on specific discussions

**Reply to an existing conversation:**
1. `list_sheet_discussions` or `list_row_discussions` to find the discussion ID
2. `add_comment` with your reply text

**Track collaboration activity:**
1. `list_sheet_discussions` to see all discussions
2. Check comment timestamps and authors for activity tracking
