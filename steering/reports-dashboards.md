# Reports and Dashboards

Guide for viewing and analyzing Smartsheet reports and dashboards.

## Reports

Reports are read-only aggregated views of data from one or more source sheets. They cannot be modified directly — changes must be made in the source sheets.

### Listing Reports

Use `list_reports` to see all reports you have access to. Returns basic info: ID, name, access level, and permalink. Paginated (max 100 per page).

### Reading Report Data

Use `get_report` to retrieve the full report including columns, rows, and cell data.

**For large reports:**
- Use `page` and `page_size` parameters for pagination (max 10,000 rows per page)
- Start with page 1 and iterate through pages as needed

**Optional includes:**
- `attachments` — include attachment metadata
- `discussions` — include discussion threads
- `format` — include cell formatting
- `sourceSheets` — include source sheet information
- `scope` — include scope details

### Understanding Report Structure

Reports have their own column structure that may differ from source sheets. Each row in a report maps back to a row in a source sheet. Use the `sourceSheets` include to understand which sheets contribute data.

## Dashboards

Dashboards (called "sights" in the API) are visual displays of widgets showing data from sheets, reports, and other sources.

### Listing Dashboards

Use `list_dashboards` to see all dashboards you have access to. Returns basic metadata: name, access level, creation and modification times. Paginated with `last_key` token.

### Reading Dashboard Details

Use `get_dashboard` to get complete details including all widgets, layout configuration, and source information.

**Optional includes:**
- `objectValue` — include email addresses for multi-contact data
- `source` — include template source reference if the dashboard was created from a template

### Understanding Widgets

Dashboards contain widgets of various types:
- **Metric widgets** — display key values from sheet summaries
- **Chart widgets** — visualize data from sheets or reports
- **Grid widgets** — show a subset of sheet data
- **Title widgets** — display text headers
- **Rich text widgets** — formatted text content
- **Image widgets** — display images
- **Shortcut widgets** — links to other Smartsheet assets

## Common Patterns

**Review a weekly status report:**
1. `list_reports` to find the report
2. `get_report` with the report ID
3. Page through results if the report is large

**Check a project dashboard:**
1. `list_dashboards` to find the dashboard
2. `get_dashboard` with `objectValue` include for full data

**Find reports related to a topic:**
1. `search` with `scopes: ["reportNames"]` to find reports by name

**Analyze report data across pages:**
1. `get_report` with page 1
2. Check total row count in the response
3. Continue fetching subsequent pages until all data is retrieved
