# Best Practices

General guidance for working effectively with Smartsheet through Kiro.

## Data Modeling

**Column design:**
- Use TEXT_NUMBER for the primary column (required by Smartsheet)
- Choose specific column types over generic TEXT_NUMBER when possible (DATE for dates, CONTACT_LIST for people, PICKLIST for status values)
- Define PICKLIST options upfront to maintain data consistency
- Use MULTI_CONTACT_LIST when a task may have multiple assignees
- Add system columns (CREATED_DATE, MODIFIED_DATE, CREATED_BY, MODIFIED_BY) for automatic audit tracking

**Row hierarchy:**
- Use parent/child relationships to group related items (e.g., project phases with task children)
- Keep hierarchy depth manageable (3-4 levels maximum for readability)
- Use `indent` and `outdent` to adjust hierarchy levels

**Naming conventions:**
- Use clear, descriptive sheet names that include context (e.g., "Q4 2024 Marketing Budget" not just "Budget")
- Use consistent column names across related sheets for easier reporting
- Prefix workspace names with team or department for easy discovery

## Performance Tips

**Minimize data transfer:**
- Use the `columns` parameter in `get_sheet_summary` to retrieve only needed columns
- Apply `filters` to narrow down rows instead of fetching everything
- Use `get_sheet_version` for lightweight change detection before full data fetches

**Batch operations:**
- Add or update multiple rows in a single `add_rows` or `update_rows` call (up to 500 rows)
- Delete rows in batches of up to 10 per call

**Pagination:**
- Large sheets may return sampled data; use filters to get specific rows
- Reports support pagination up to 10,000 rows per page
- Workspace and folder browsing supports token-based pagination

## Error Handling

**Common issues and solutions:**

| Issue | Cause | Solution |
|-------|-------|----------|
| Authentication error | Invalid or expired API token | Regenerate token in Smartsheet Personal Settings |
| Column name mismatch | Case-sensitive column names | Always call `get_columns` first to get exact names |
| Row not found | Invalid row ID | Verify row IDs with `get_sheet_summary` before operations |
| Permission denied | Insufficient access level | Check your access level on the sheet (VIEWER, EDITOR, ADMIN) |
| Rate limiting | Too many API calls | Space out requests; use batch operations where possible |

**Destructive operation safety:**
- Always verify IDs before delete operations (rows, columns, comments, discussions, attachments)
- Use `get_sheet_summary` or `get_columns` to confirm targets before changes
- There is no undo for delete operations through the API
- Consider the impact on formulas, automations, and reports that reference deleted items

## Security Considerations

**API token management:**
- Store your Smartsheet API token as an environment variable, never in code or config files
- Rotate tokens periodically through Smartsheet Personal Settings
- Use the minimum required access level for your tasks
- Do not share tokens between users; each user should have their own

**Data sensitivity:**
- Be aware that sheet data may contain sensitive information
- Avoid logging or displaying full sheet contents when not necessary
- Use column selection to retrieve only the data you need

## Collaboration Patterns

**Using discussions effectively:**
- Create row-level discussions for task-specific feedback
- Create sheet-level discussions for general project conversations
- Use `@mentions` in comment text to notify specific people

**Workspace organization:**
- Group related sheets in folders within a workspace
- Use consistent folder structures across similar projects
- Archive completed projects by moving to an "Archive" folder

## Working with Formulas

When setting cell values, you can use formulas instead of static values:
- Set the `formula` field instead of `value` (e.g., `=SUM([Budget]1:[Budget]10)`)
- Formula errors appear as cell values (e.g., `#CIRCULAR REFERENCE`) rather than API errors
- Either `value` or `formula` is required when setting a cell, not both
