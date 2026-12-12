# SEO Keyword Cannibalization Monitor

A rule-based n8n workflow that identifies potentially competing URLs for the same organic search query using Google Search Console data, ranks candidates by severity, and exports actionable review records to Google Sheets.

## Problem and approach

Multiple URLs appearing for a query may indicate overlapping search intent, but they do not automatically constitute harmful cannibalization. This workflow narrows a large query-page dataset using visibility, ranking proximity and click-share signals to create a prioritized review queue.

## Workflow architecture

```mermaid
flowchart LR
 A[Weekly trigger] --> B[Build paginated requests] --> C[GSC query and page API] --> D[Normalize rows] --> E[Filter, group and score] --> F[Add UTC timestamp] --> G[Google Sheets]
```

## Detection logic

1. Request 28 inclusive UTC dates ending three days before today, using four offsets of 25,000 rows.
2. Normalize query/page pairs; discard blank values, low-visibility rows, branded queries, single-word queries and excluded URL patterns.
3. Group by normalized query and require at least 200 impressions across filtered rows. Deduplicate URLs, retaining the row with the most impressions, and require at least two distinct URLs.
4. Select the URL with the best average position as primary. Compare each secondary URL with at least 15% of the group's impressions.
5. Retain pairs where both URLs rank in the top 10, or both rank in the top 20 with a position gap of at most five. Score each pair, discard LOW severity, and sort by severity and score.

## Default configuration

| Setting | Default |
|---|---|
| Schedule | Monday, 08:00 |
| Analysis window / lag | 28 days / 3 days |
| Request size / offsets | 25,000 / 0, 25k, 50k, 75k |
| Search type / dimensions | web / query, page |
| Minimum page impressions | 10 |
| Minimum query impressions | 200 |
| Maximum position | 20 |
| Minimum competing impression share | 15% |
| Minimum query length | 2 whitespace-separated words |
| Brand filter | Generic placeholders in `BRAND_TERMS` |
| URL exclusions | `/counselor/`, `/tag/`, `/author/`, `/feed/`, `/wp-json/`, `/category/`, `/search/`, `/attachment/` |

Edit dates and pagination in **Build GSC Requests** and analysis rules in **Detect Cannibalization Candidates**. Query normalization uses the `fa-IR` locale. Keep hard-coded ranking gates aligned if you change the position thresholds.

## Scoring model

| Signal | Points |
|---|---:|
| Both URLs in top 10 | 35 |
| Position gap ≤2 / otherwise ≤5 | 25 / 15 |
| Competing impression share ≥30% / ≥20% / ≥15% | 25 / 20 / 10 |
| Competing click share ≥20% / ≥10% | 15 / 10 |
| At least three distinct URLs | 5 |

Within each tiered signal, only the highest applicable tier is counted. HIGH: ≥70; MEDIUM: 50–69; LOW: <50 (discarded). These weights are heuristic, not a validated probability model.

## Getting started

1. Download the workflow JSON from this directory and import it into n8n using **Import from File**.
2. Configure the credentials and placeholders described below. Use a Google OAuth2 credential with access to the verified Search Console property (read-only scope is sufficient for retrieval).
3. Set the workflow timezone, run a manual test, and inspect the output before activating the schedule.

The public template is inactive by default. Configuration notes are included directly on the n8n canvas. Store credentials in n8n, not in the repository.
### Required configuration

- Replace the URL-encoded example property in **GSC API - Query + Page1** with your verified property and connect Google OAuth2.
- Customize `BRAND_TERMS` and `EXCLUDED_URL_PATTERNS` in the detector.
- Set `YOUR_SPREADSHEET_ID` and select your destination tab in **Save to Google Sheets1** (default example tab: `Cannibalization`). Connect Google Sheets OAuth2.

## Output

Create a header row with these exact fields for auto-mapping:

```text
detected_at, query, primary_url, competing_url, primary_position, competing_position, position_gap, primary_impressions, competing_impressions, competing_impression_share, primary_clicks, competing_clicks, competing_click_share, pages_for_query, total_query_impressions, total_query_clicks, cannibalization_score, severity, recommended_action
```

Shares in the output are percentages. Each row represents a primary/competing URL pair and includes a recommendation for manual search-intent and content review.

## Limitations

- Four API requests ask for up to 100,000 rows; GSC does not guarantee that all rows are available.
- Group impression/click totals are calculated after initial filtering but before URL deduplication; shares are not necessarily site-wide shares.
- Aggregated average positions do not establish simultaneous SERP competition or causality. Review search intent before consolidation, redirects or canonical changes.
- No automatic website changes or alert notifications are performed. No candidates means no rows appended; repeated runs can create duplicate historical entries.

## Skills demonstrated

API pagination · data normalization · query grouping and URL deduplication · weighted scoring · SEO diagnostics · structured reporting

