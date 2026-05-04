# Smartsheet Power for Kiro

Manage Smartsheet projects, sheets, workspaces, and collaboration directly from Kiro. This power connects your Smartsheet account to the Kiro AI agent, letting you work with sheets, rows, dashboards, and reports using natural language.

## Prerequisites

- [Kiro IDE](https://kiro.dev/downloads/) installed
- A Smartsheet account with API access
- A Smartsheet API token

## Getting Your API Token

1. Log in to [Smartsheet](https://app.smartsheet.com)
2. Click your profile icon (bottom-left) and select **Personal Settings**
3. Select **API Access** and click **Generate new access token**
4. Copy the token and set it as an environment variable:

```bash
# macOS/Linux — add to your shell profile (~/.zshrc, ~/.bashrc, etc.)
export SMARTSHEET_API_TOKEN="your-token-here"

# Windows — use System Properties > Environment Variables
# Variable name: SMARTSHEET_API_TOKEN
# Variable value: your-token-here
```

## Installation

### From GitHub

1. Open Kiro IDE
2. Open the Powers panel
3. Click **Add power from GitHub**
4. Enter: `https://github.com/intraedge-services/kiro-power-smartsheet`
5. Click **Install**

### From Local Path

1. Clone this repository:
   ```bash
   git clone https://github.com/intraedge-services/kiro-power-smartsheet.git
   ```
2. Open Kiro IDE
3. Open the Powers panel
4. Click **Add power from Local Path**
5. Select the cloned directory

## What's Included

| File | Purpose |
|------|---------|
| `POWER.md` | Power metadata, onboarding steps, and steering file mappings |
| `mcp.json` | Smartsheet MCP server configuration |
| `steering/sheet-management.md` | Creating, reading, and searching sheets |
| `steering/row-column-operations.md` | Adding, updating, and deleting rows and columns |
| `steering/workspace-folder-organization.md` | Workspace and folder management |
| `steering/discussions-comments.md` | Discussions, comments, and collaboration |
| `steering/attachments.md` | File and link attachments |
| `steering/reports-dashboards.md` | Reports and dashboard viewing |
| `steering/templates.md` | Creating sheets from templates |
| `steering/best-practices.md` | Patterns, conventions, and tips |

## Usage Examples

Once installed, just talk to Kiro about Smartsheet tasks:

- "Search Smartsheet for sheets about Q4 planning"
- "Add a new row to my project tracker with status In Progress"
- "Create a new workspace called Marketing Q1"
- "Show me all discussions on my budget sheet"
- "What reports do I have access to?"

Kiro automatically activates the Smartsheet power when it detects relevant keywords in your conversation.

## Contributing

1. Fork this repository
2. Create a feature branch
3. Make your changes
4. Submit a pull request

## License

MIT License — see [LICENSE](LICENSE) for details.
