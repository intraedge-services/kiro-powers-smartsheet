# Row and Column Operations

Guide for adding, updating, and deleting rows and columns in Smartsheet.

## Before Making Changes

**Always get column metadata first.** Call `get_columns` to retrieve column IDs and types before any row or column operation. You need column IDs (not column names) when setting cell values.

**For updates and deletes**, confirm the target sheet and row/column IDs are correct. These operations are permanent and cannot be undone through the API.

## Adding Rows

Use `add_rows` to insert one or more rows. Each row contains an array of cells, where each cell references a `columnId` and a `value`.

**Positioning new rows:**
- `toTop: true` — insert at the top of the sheet
- `toBottom: true` — insert at the bottom (default)
- `parentId: <rowId>` — insert as a child of another row (indented)
- `parentId: <rowId>` + `toBottom: true` — insert as the last child
- `siblingId: <rowId>` — insert below a specific row at the same level
- `siblingId: <rowId>` + `above: true` — insert above a specific row

**Cell value rules:**
- TEXT_NUMBER columns accept strings or numbers
- DATE columns accept date strings (YYYY-MM-DD format)
- CHECKBOX columns accept `true` or `false`
- PICKLIST columns accept one of the defined option strings
- CONTACT_LIST columns accept email addresses
- Set `strict: false` for lenient parsing of values
- Maximum 500 rows per API call

## Updating Rows

Use `update_rows` to modify existing rows. Each row must include its `id` and the cells to update.

**You can update cell values and reposition rows in a single operation** by combining cell data with location specifiers.

**Moving rows while updating:**
- Same location specifiers as adding rows (toTop, toBottom, parentId, siblingId)
- `indent: <number>` — indent the row deeper in hierarchy (use alone)
- `outdent: <number>` — outdent the row higher in hierarchy (use alone)
- Cannot combine indent/outdent with other location specifiers

**Partial updates:** Only include the cells you want to change. Omitted cells remain unchanged.

## Deleting Rows

Use `delete_rows` to permanently remove rows. Maximum 10 rows per request.

**Warning**: Row deletion is irreversible. Always verify row IDs before deleting. Consider using `get_sheet_summary` to confirm row contents first.

## Adding Columns

Use `add_columns` to add new columns. Each column needs:
- `title` — display name (must be unique within the sheet)
- `type` — column type (TEXT_NUMBER, DATE, PICKLIST, etc.)
- `index` — zero-based position in the sheet

**For PICKLIST columns**, include the `options` array with the allowed values.

**For system columns**, use `systemColumnType` (AUTO_NUMBER, CREATED_BY, CREATED_DATE, MODIFIED_BY, MODIFIED_DATE).

## Updating Columns

Use `update_column` to modify column properties: title, type, position, options, etc.

**Caution**: Changing a column's type may cause data loss or conversion. Verify the impact before changing types.

**You cannot change the type of a primary column.**

## Deleting Columns

Use `delete_column` to permanently remove a column and all its data across all rows.

**Warning**: Column deletion is irreversible and removes all data in that column. Consider the impact on formulas, automations, and reports that reference the column.

## Cell History

Use `get_cell_history` to view the modification history of a specific cell. Returns timestamped changes with old/new values and who made each change.

**Rate limit**: 30 requests per minute. Use sparingly for targeted auditing.

## Common Patterns

**Add a task row:**
1. `get_columns` to get column IDs
2. `add_rows` with cells mapping column IDs to values

**Bulk status update:**
1. `get_sheet_summary` with a filter on the status column
2. `update_rows` with the filtered row IDs and new status values

**Reorder rows:**
1. `update_rows` with location specifiers (siblingId + above, or toTop/toBottom)

**Add a dropdown column:**
1. `add_columns` with type PICKLIST and options array
