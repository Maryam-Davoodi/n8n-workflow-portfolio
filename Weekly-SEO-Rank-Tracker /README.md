# Weekly SEO Rank Tracker

A scheduled n8n workflow that compares Google Search Console query-level average positions across consecutive weeks and sends a prioritized Persian-language report to Telegram.

## Problem and approach

Manual keyword tracking can miss meaningful ranking shifts across a large query set. This workflow compares two complete reporting weeks, filters low-signal queries and prioritizes changes by both ranking movement and visibility. It also routes GSC request failures to Telegram.

## Workflow architecture

```mermaid
flowchart LR
 A[Weekly trigger] --> B[Recent GSC week]
 A --> C[Previous GSC week]
 B --> D[Merge]
 C --> D
 B -. API error .-> E[Telegram error alert]
 C -. API error .-> E
 D --> F[Analyze and format report] --> G[Telegram report]
```

## Detection logic

- Compare two consecutive complete Saturday–Friday weeks after a three-day data lag. Merge successful responses in recent/previous input order.
- For matched queries, require at least 50 current impressions, at least one click in either period, and a position of 20 or better in at least one period.
- Define position change as `previous position - current position`. A change strictly above +1.5 is a gain; strictly below -1.5 is a drop.
- Rank gains and drops by `abs(position change) × ln(current impressions + 1)`.
- **Lost:** absent from recent returned rows, with previous impressions ≥50, clicks ≥1 and position ≤20.
- **Emerging:** absent from previous returned rows, with current impressions ≥50, clicks ≥1 and position ≤20.
- Flag critical status when more than three queries are lost or more than five drops are detected.

## Default configuration

| Setting | Default | Where to edit |
|---|---|---|
| Schedule | Saturday, 04:30 | Schedule Trigger |
| Comparison | Two complete Saturday–Friday weeks | Both HTTP nodes and Code in JavaScript |
| Data lag | 3 days | Both HTTP nodes and Code in JavaScript |
| GSC dimension / limit | query / 3,000 rows per period | Both HTTP nodes |
| Page filter | Exclude URLs containing `/blog` | Both HTTP nodes |
| Minimum impressions / clicks | 50 / 1 | Code in JavaScript |
| Position threshold | 20 | Code in JavaScript |
| Movement threshold | Strictly greater than 1.5 positions | Code in JavaScript |
| Critical status | >3 lost or >5 drops | Code in JavaScript |
| Summary limits | 5 drops, gains and lost; 3 emerging | Code in JavaScript |
| Query display / message cut threshold | 45 / 3,900 characters | Code in JavaScript |

## Getting started

1. Download the workflow JSON from this directory and import it into n8n using **Import from File**.
2. Configure the credentials and placeholders described below. Use a Google OAuth2 credential with access to the verified Search Console property (read-only scope is sufficient for retrieval).
3. Set the workflow timezone, run a manual test, and inspect the output before activating the schedule.

The public template is inactive by default. Configuration notes are included directly on the n8n canvas. Store credentials in n8n, not in the repository.
### Required configuration

- Replace the URL-encoded example property in **both** HTTP Request nodes and connect Google OAuth2.
- Set `YOUR_TELEGRAM_CHAT_ID` and connect Telegram bot credentials in both **Send a text message** and **Error Alert**.
- If changing week boundaries or the lag, update both HTTP request bodies and the report code together. If changing the rank threshold, update the hard-coded top-20 report label too.

## Output

The Telegram report uses Persian text, Persian calendar dates alongside ISO dates, and HTML formatting. It includes the count of returned recent queries, gains, drops, lost and emerging queries, a status summary and selected query-level examples. No spreadsheet destination is configured.

## Limitations

- GSC average position is not a fixed, location-specific SERP rank. Missing queries may reflect API row limits or privacy filtering, not actual ranking loss or emergence.
- The 3,000-row cap is not paginated. The report's total keyword count includes all returned recent query keys, not only those passing analysis filters.
- The existing status logic can display stable when there are only emerging queries or a small number of lost queries.
- The truncation suffix refers to Google Sheets even though no Sheets node exists; revise the suffix or add a destination if desired.
- Error alerts cover the two GSC HTTP requests, not every possible workflow failure. Check date/timezone consistency before activation.

## Skills demonstrated

Parallel API requests · period comparison · JavaScript data analysis · weighted prioritization · localized reporting · error routing

