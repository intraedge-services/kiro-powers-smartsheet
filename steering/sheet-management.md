# Sheet Management

Guide for creating, reading, searching, and understanding Smartsheet sheets.

## Searching for Sheets

Use the `search` tool to find sheets by name or content.

- Use double-quotes for exact match searches (e.g., `"Q4 Budget 2024"`)
- Narrow results with the `scopes` parameter: use `sheetNames` to search only sheet names, or `cellData` to search within cell content
- Use `modified_since` to filter by recent changes (ISO 8601 format)

**Example workflow:**
1. Search for the sheet by name or keyword
2. Use the returned sheet ID for subsequent operations
3. Call `get_columns` to understand the sheet structure before reading data

## Reading Sheet Data

Use `get_sheet_summary` to retrieve sheet data with optional filtering, sorting, and column selection.

**Important**: Always call `get_columns` first when you plan to use filters, sorting, or column selection. Column names are case-sensitive and must match exactly.

**Tips for large sheets:**
- Use the `columns` parameter to retrieve only the columns you need
- Apply `filters` to narrow down rows (filters use AND logic)
- Use `sorting` to order results meaningfully
- Data is limited to approximately 8000 tokens; large sheets may return sampled rows

**Providing sheet access:**
- Use a Smartsheet URL (copied from the browser) via the `url` parameter
- Or use a numeric `sheet_id` from a previous search or tool response
- Do not construct URLs from sheet IDs; use the `sheet_id` parameter for numeric IDs

## Understanding Sheet Structure

Use `get_columns` to discover:
- Column names (case-sensitive, needed for filters and sorting)
- Column types: TEXT_NUMBER, DATE, PICKLIST, CHECKBOX, CONTACT_LIST, MULTI_CONTACT_LIST, MULTI_PICKLIST, etc.
- Available PICKLIST options for dropdown columns
- Primary column identification
- Column IDs (needed for row operations)

## Checking Sheet Version

Use `get_sheet_version` for a lightweight check on whether a sheet has changed. The version number increments on any modification (cell changes, comments, rows, attachments, formatting). This is useful for:
- Change detection before refreshing data
- Determining if cached data is still current

## Creating New Sheets

Sheets are always created inside a workspace or folder:
- Use `create_sheet_in_workspace` or `create_sheet_in_folder` for blank sheets
- At least one column is required, and exactly one must be marked as `primary: true`
- Primary columns must be of type `TEXT_NUMBER`

**Column type reference:**
| Type | Use For |
|------|---------|
| TEXT_NUMBER | General text, numbers, primary column |
| DATE | Date values |
| DATETIME | Date and time values |
| CHECKBOX | True/false toggles |
| PICKLIST | Single-select dropdown |
| MULTI_PICKLIST | Multi-select dropdown |
| CONTACT_LIST | Single person assignment |
| MULTI_CONTACT_LIST | Multiple person assignment |
| DURATION | Time duration values |
| PREDECESSOR | Task dependencies |

## Common Patterns

**Find and read a sheet:**
1. `search` with the sheet name
2. `get_columns` with the returned sheet_id
3. `get_sheet_summary` with filters or column selection as needed

**Create a project tracker:**
1. `list_workspaces` to find the target workspace
2. `create_sheet_in_workspace` with columns: Task Name (primary, TEXT_NUMBER), Status (PICKLIST with options), Assignee (CONTACT_LIST), Due Date (DATE), Notes (TEXT_NUMBER)

**Monitor sheet changes:**
1. `get_sheet_version` to check current version
2. Compare with previously stored version
3. Only fetch full data if version has changed
