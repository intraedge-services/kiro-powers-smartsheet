# Templates

Guide for creating sheets from existing Smartsheet templates.

## Creating Sheets from Templates

Instead of building a sheet from scratch, you can clone an existing template to get a pre-built structure with optional data.

**In a workspace:** Use `create_sheet_in_workspace_from_template` with the workspace ID, a sheet name, and the template's `fromId`.

**In a folder:** Use `create_sheet_in_folder_from_template` with the folder ID, a sheet name, and the template's `fromId`.

## Template Include Options

When creating from a template, you can choose which elements to copy:

| Include Option | What It Copies |
|----------------|----------------|
| `data` | Row data from the template |
| `attachments` | File attachments |
| `discussions` | Discussion threads and comments |
| `cellLinks` | Cross-sheet cell links |
| `forms` | Form configurations |
| `rules` | Automation rules |
| `ruleRecipients` | Automation rule recipients |
| `filters` | Saved filter views |

**If no includes are specified**, only the sheet structure (columns and formatting) is copied.

## Finding Templates

Templates are sheets that have been shared or published as templates. To find a template:
1. Use `search` with `scopes: ["templateNames"]` to search template names
2. Or browse workspaces and folders where templates are stored
3. Use the sheet/template ID as the `fromId` parameter

## Common Patterns

**Create a project from a standard template:**
1. `search` for the template by name
2. `create_sheet_in_workspace_from_template` with the template ID and desired sheet name
3. Include `data` if the template has sample data you want to keep

**Clone a sheet structure without data:**
1. Use the source sheet's ID as `fromId`
2. Do not include `data` in the includes
3. The new sheet gets the same columns and formatting but no rows

**Clone a sheet with everything:**
1. Use the source sheet's ID as `fromId`
2. Include all options: `["data", "attachments", "discussions", "cellLinks", "forms", "rules", "ruleRecipients", "filters"]`

**Set up a recurring project structure:**
1. Create a master template sheet with standard columns and sample data
2. Each time a new project starts, create from template with `data` included
3. Update the cloned sheet with project-specific information
