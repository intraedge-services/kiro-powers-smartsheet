# Workspace and Folder Organization

Guide for creating, browsing, and organizing Smartsheet workspaces and folders.

## Understanding the Hierarchy

Smartsheet organizes content in a hierarchy:
- **Workspaces** are the top-level containers
- **Folders** live inside workspaces (and can be nested inside other folders)
- **Sheets, Reports, and Dashboards** live inside workspaces or folders

## Listing Workspaces

Use `list_workspaces` to see all workspaces you have access to. Supports pagination with `last_key` for large collections (max 100 per page).

## Browsing Workspace Contents

Use `browse_workspace` to see the top-level children of a workspace: folders, sheets, reports, and dashboards (called "sights" in the API).

**Filter by asset type** using the `asset_types` parameter:
- `folders` — only folders
- `sheets` — only sheets
- `reports` — only reports
- `sights` — only dashboards

## Browsing Folder Contents

Use `browse_folder` to see the direct children of a folder. Same asset type filtering and pagination as workspace browsing.

**Note**: This returns direct children only, not nested contents. To explore deeper, call `browse_folder` again on child folders.

## Creating Workspaces

Use `create_workspace` with a name. Workspace names must be unique within your organization. Requires ADMIN permissions.

## Creating Folders

**In a workspace:** Use `create_folder_in_workspace` with the workspace ID and folder name.

**In another folder:** Use `create_folder_in_folder` with the parent folder ID and folder name. Smartsheet supports deep folder nesting.

Folder names must be unique within their parent container.

## Finding Assets

Use `search` to find any asset by name or content:
- `scopes: ["sheetNames"]` — search only sheet names
- `scopes: ["folderNames"]` — search only folder names
- `scopes: ["workspaceNames"]` — search only workspace names
- `scopes: ["reportNames"]` — search only report names
- `scopes: ["sightNames"]` — search only dashboard names
- Combine multiple scopes to search across types

**Tip**: Use double-quotes for exact match searches.

## Common Patterns

**Set up a new project workspace:**
1. `create_workspace` with the project name
2. `create_folder_in_workspace` for each project phase (e.g., "Planning", "Execution", "Reporting")
3. `create_sheet_in_folder` for each sheet needed in each phase

**Find where a sheet lives:**
1. `search` for the sheet name with `scopes: ["sheetNames"]`
2. The result includes the sheet's location context

**Organize existing assets:**
1. `list_workspaces` to see all workspaces
2. `browse_workspace` to see contents of each
3. Create folders as needed to group related sheets

**Navigate a deep folder structure:**
1. `browse_workspace` to get top-level folders
2. `browse_folder` on each folder to go deeper
3. Repeat until you find the target asset
