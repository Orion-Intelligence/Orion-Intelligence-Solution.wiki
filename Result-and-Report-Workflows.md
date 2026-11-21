← [Graph Investigation Modules](Graph-Investigation-Modules) · [Orion Core](Orion-Core) · [Links, Support, and External Navigation](Links-Support-and-External-Navigation) →

Most indexed modules eventually lead into a report page. Report pages are one of the most important parts of the product because they consolidate the searchable record, its metadata, and pivot actions.

## Report Toolbar

The shared report header can expose:

- download
- export report
- translation
- AI summary
- share
- open source URL
- open CTI graph

The exact buttons depend on the record and deployment configuration.

When available, this toolbar is the fastest way to export, translate, summarize, share, or pivot the current record into graph analysis.

Some report pages also show feedback controls. These controls let signed-in users mark a record as recommended, trusted, or untrusted. The counters help teams identify records that have already been reviewed and make it easier to spot material that needs confidence review before it is reused in a case, export, or briefing.

## Result Insights Side Panel

In consolidated workflows, Orion also provides a dedicated insights panel beside the main result stream. This side panel can expose:

- keyword insights
- general coverage summaries
- threat-actor search helpers
- unique URL lists
- expandable extracted-data sections

This panel is intended for quick triage and narrowing before opening individual reports.

In practice, it helps answer three questions quickly:

- what themes dominate this result set
- whether actor- or URL-based pivots are available
- which extracted sections are worth opening in full reports

![Result insights side panel](https://raw.githubusercontent.com/Orion-Intelligence/Orion-Intelligence-Solution/main/docs/screenshots/consolidated-insights-20260326.png)

<sub>Result insights side panel with URL and extracted-data pivots.</sub>

## General Report Page

The general report view commonly includes:

- title
- description or important content
- web reference
- source URL
- published date
- network
- last-checked date
- content-type tags
- freshness status

Some report layouts also expose quick links, downloadable record output, or direct pivot actions to graph and sharing tools from the same header.

![Report content view](https://raw.githubusercontent.com/Orion-Intelligence/Orion-Intelligence-Solution/main/docs/screenshots/social-report-20260326.png)

<sub>Typical report layout with content and structured context.</sub>

## Metadata Panel

The metadata panel is expandable and lets users browse extracted values by category. Common tabs include:

- content
- section
- organization
- entity or person
- other extracted attributes

This is the main place to inspect structured extraction results from the record.

![Report metadata sections](https://raw.githubusercontent.com/Orion-Intelligence/Orion-Intelligence-Solution/main/docs/screenshots/report-json-viewer-20260326.png)

<sub>Expandable metadata and extracted-section review.</sub>

## Screenshot and JSON Sections

For relevant breach records, the report may also include:

- screenshot preview
- JSON record viewer
- report mapping

The JSON viewer is useful for raw structured inspection, while report mapping helps users navigate relationships and related record context.

![Report JSON viewer](https://raw.githubusercontent.com/Orion-Intelligence/Orion-Intelligence-Solution/main/docs/screenshots/report-json-viewer-20260326.png)

<sub>JSON inspection view for raw structured report data.</sub>

## AI Chat and Summary

Report chat and AI summaries are part of DeepIntel. See [AI Chat and Summary](DeepIntel#ai-chat-and-summary).

## Compromise Monitoring Report Page

The Compromise Monitoring report is a streamlined variant focused on target and attacker context. It includes:

- target URL
- saved date
- defacer or IOC type
- team
- source breach reference
- IP
- location
- metadata panel
- JSON viewer

---

← [Graph Investigation Modules](Graph-Investigation-Modules) · [Orion Core](Orion-Core) · [Links, Support, and External Navigation](Links-Support-and-External-Navigation) →
