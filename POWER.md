---
name: "smartsheet"
displayName: "Smartsheet"
description: "Manage Smartsheet projects, sheets, workspaces, and collaboration directly from Kiro. Create sheets, update rows, organize workspaces, track discussions, and view reports and dashboards using natural language."
keywords: ["smartsheet", "sheet", "spreadsheet", "workspace", "project management", "rows", "columns", "dashboard", "report", "collaboration", "project tracking", "task management", "portfolio", "gantt"]
author: "intraedge-services"
---

# Smartsheet Power for Kiro

This power connects Kiro to your Smartsheet account, letting you manage sheets, workspaces, and collaboration without leaving your IDE.

# Onboarding

## Step 1: Verify your Smartsheet API token

Before using this power, you need a Smartsheet API token configured as an environment variable.

**Check if the token is set:**
- Look for `SMARTSHEET_API_TOKEN` in your environment variables
- If not set, follow these steps to get one:
  1. Log in to Smartsheet at https://app.smartsheet.com
  2. Click your profile icon (bottom-left) and select **Personal Settings**
  3. Select **API Access** and click **Generate new access token**
  4. Copy the token and set it as an environment variable:
     - macOS/Linux: Add `export SMARTSHEET_API_TOKEN="your-token-here"` to your shell profile
     - Windows: Use System Properties > Environment Variables

**CRITICAL**: If the token is not configured, the Smartsheet MCP server will not connect. Do not proceed until the token is verified.

## Step 2: Verify connectivity

Test the connection by running a simple search:
- Try: "Search Smartsheet for recent sheets"
- If the search returns results, the connection is working
- If you get an authentication error, verify your API token is correct and the environment variable is set

## Step 3: Add recommended hooks

Add a hook to review sheet structure before making changes:

```json
{
  "name": "Review Sheet Before Changes",
  "version": "1.0.0",
  "description": "Automatically reviews sheet structure before write operations to prevent accidental data loss",
  "when": {
    "type": "preToolUse",
    "toolTypes": [".*update_rows.*", ".*delete_rows.*", ".*delete_column.*"]
  },
  "then": {
    "type": "askAgent",
    "prompt": "Before executing this write operation, verify: 1) The correct sheet is targeted (check sheet_id), 2) The row/column IDs are valid, 3) The operation won't cause unintended data loss. Summarize what will be changed and confirm it matches the user's intent."
  }
}
```

# Quick Start Examples

Here are common tasks you can ask Kiro to help with:

**Finding and reading sheets:**
- "Search Smartsheet for sheets about Q4 planning"
- "Show me the columns and data in my project tracker sheet"
- "What's the current version of my budget sheet?"

**Managing rows and data:**
- "Add a new row to my task sheet with status 'In Progress' and assignee 'Jane'"
- "Update the status column to 'Complete' for row 5 in my project sheet"
- "Show me the history of changes for the budget cell in row 3"

**Organizing workspaces:**
- "List all my Smartsheet workspaces"
- "Create a new folder called 'Q1 Reports' in my Marketing workspace"
- "What sheets and reports are in my Engineering workspace?"

**Collaboration:**
- "Add a comment on row 7 saying 'Please review the updated timeline'"
- "Show me all discussions on my project sheet"
- "Create a discussion on the budget sheet about the new allocation"

**Reports and dashboards:**
- "List all my Smartsheet reports"
- "Show me the data from my weekly status report"
- "What widgets are on my project dashboard?"

# When to Load Steering Files

- Creating, searching, or reading sheets → `sheet-management.md`
- Adding, updating, or deleting rows or columns → `row-column-operations.md`
- Working with workspaces or folders → `workspace-folder-organization.md`
- Creating discussions or adding comments → `discussions-comments.md`
- Attaching files or links to sheets, rows, or comments → `attachments.md`
- Viewing reports or dashboards → `reports-dashboards.md`
- Creating sheets from templates → `templates.md`
- General guidance on patterns and conventions → `best-practices.md`
