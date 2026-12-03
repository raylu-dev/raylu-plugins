# Raylu

Company intelligence, market mapping, sourcing, and outreach workflows for Claude, powered by the [Raylu](https://raylu.ai) MCP server.

This plugin bundles the Raylu MCP connection plus a set of skills that drive Raylu's tools through high-leverage tasks. Once installed, describe what you want and Claude picks the matching skill — or invoke a skill explicitly from the `/` or `+` menu.

## Skills

- **start** — get oriented and confirm the Raylu connection.
- **companies** — company lookup, firmographic search, investor portfolios, team analysis, meeting prep, conference discovery and attendance.
- **market-intelligence** — analyze a market map; add AI enrichment columns.
- **sourcing** — set up a recurring sourcing routine.
- **ma-mapping** — build a scored M&A map anchored on a target.
- **outreach** — build and launch a multi-touch outreach sequence.
- **cadence-setup** — port an existing email sequence (Outreach, Apollo, SalesLoft, HubSpot, a doc) into a Raylu cadence, word for word.
- **meeting-prep** — auto-prep intro calls from your calendar.
- **conference-screen**: who to meet at a conference, and what to talk about.
- **conference-finder**: which conferences to attend, from your companies, a sector, or your top-scored targets.
- **travel-meetings**: who from your pipeline is in the city you're visiting, so you can book meetings.
- **convert-skill** — convert a custom skill/prompt into a Raylu workflow.

## Connection

The plugin registers the Raylu MCP server (`https://mcp.raylu.ai/mcp`) automatically — see [CONNECTORS.md](CONNECTORS.md). You'll complete an OAuth login the first time a Raylu tool runs.

## Editing the workflows

Each skill is plain Markdown under `skills/<name>/SKILL.md`: a `description` (when Claude should use it) followed by step-by-step instructions. Copy, tweak, and reuse.

Conference workflows use the `conferences` tool with operation-specific requests. Accounts that have the four separate conference tools instead (`conference_search`, `company_conferences`, `conference_attendees`, `conference_lookups_list`) are handled too; some steps, such as refresh and export, are not available there. Availability follows the connected account’s conference access.
