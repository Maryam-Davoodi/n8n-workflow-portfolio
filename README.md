# n8n Workflow Portfolio

A collection of practical workflow automations built with n8n, focused on technical SEO monitoring, data analysis and automated reporting. Each project includes an importable workflow template with configurable settings and setup notes.

## Projects

| Workflow | Purpose | Output | Default schedule |
|---|---|---|---|
| [SEO Content Decay Monitoring](SEO-content-decay-monitoring/) | Detect page-level organic click decline and check HTTP status | Google Sheets + Telegram | Saturday, 08:00 |
| [SEO Keyword Cannibalization Monitor](SEO-keyword-cannibalization-monitor/) | Prioritize potentially competing URLs using query-page data and weighted scoring | Google Sheets | Monday, 08:00 |
| [Weekly SEO Rank Tracker](Weekly-SEO-Rank-Tracker%20/) | Detect query-level average position changes, lost and emerging queries | Telegram | Saturday, 04:30 |

## Technical approach

The workflows combine scheduled Google Search Console API retrieval, JavaScript-based filtering and analysis, configurable decision rules, and reporting integrations. They address three complementary SEO monitoring needs: traffic decline, competing URLs and query ranking movements.

## Technology stack

- n8n — workflow orchestration, scheduling and integrations
- Google Search Console API — organic search performance data
- JavaScript — normalization, comparison, scoring and report generation
- Google Sheets — structured reporting and review queues
- Telegram Bot API — summaries and configured error alerts

## How to use

1. Open a project directory and download its workflow JSON.
2. Import it into your n8n instance.
3. Connect the required credentials and replace the example property and destination placeholders.
4. Review the sticky notes, customize thresholds and verify the workflow timezone.
5. Test manually before activating the schedule.

## Security and scope

Templates are intended for public sharing without private account bindings. Keep real credentials, destination IDs and search performance data outside the repository. The workflows provide monitoring and decision-support signals; they do not automatically modify website content, redirects or canonical tags. Review each project's limitations before using its results operationally.
