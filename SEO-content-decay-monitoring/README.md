# SEO Content Decay Monitoring

An automated, page-level SEO monitoring workflow that identifies URLs losing organic search clicks, checks their HTTP status, and delivers prioritized reports to Google Sheets and Telegram.

## Problem and approach

Manual period-over-period checks make it difficult to spot declining pages consistently. This workflow compares two equal, consecutive periods using Google Search Console (GSC), applies configurable significance thresholds, and separates complete click loss from broader traffic decline. It helps SEO teams prioritize investigation rather than automatically changing website content.

## Workflow architecture

```mermaid
flowchart LR
 A[Weekly trigger] --> B[Calculate dates] --> C[Current GSC period] --> D[Previous GSC period] --> E[Decay analyzer] --> F[HTTP HEAD check] --> G[Filter HTTP statuses]
 G --> H[Google Sheets]
 G --> I[Build report] --> J[Telegram]
```

## Detection logic

- Combine URLs from both returned periods; missing rows are treated as zero metrics.
- Exclude URLs containing `blog` or `counselor/` and require at least 50 previous-period impressions and nonzero previous clicks.
- **URGENT:** at least 10 previous clicks and zero current clicks.
- **DECAY:** click change of -20% or worse, unless already classified as URGENT.
- Calculate click change as `(current clicks - previous clicks) / previous clicks × 100`.
- Sort urgent cases first, then by the largest percentage decline. Check each candidate with a HEAD request without following redirects; exclude HTTP 301 and 404 when detected.

## Default configuration

| Setting | Default | Where to edit |
|---|---|---|
| Schedule | Saturday, 08:00 | Weekly Saturday 8am1 |
| Comparison window | 30 days each | Date Calculation (Decay Window)1 |
| Data lag | 3 days | Date Calculation (Decay Window)1 |
| GSC dimension / row limit | page / 5,000 per period | Both GSC HTTP nodes |
| Minimum previous impressions | 50 | Decay Analyzer1 |
| Urgent previous clicks | 10 | Decay Analyzer1 |
| Decay threshold | -20% | Decay Analyzer1 |
| Excluded URL substrings | `blog`, `counselor/` | Decay Analyzer1 |
| Excluded HTTP statuses | 301, 404 | Code in JavaScript1 |
| Telegram summary | 5 pages per category; Persian | Build Telegram Message1 |

## Getting started

1. Download the workflow JSON from this directory and import it into n8n using **Import from File**.
2. Configure the credentials and placeholders described below. Use a Google OAuth2 credential with access to the verified Search Console property (read-only scope is sufficient for retrieval).
3. Set the workflow timezone, run a manual test, and inspect the output before activating the schedule.

The public template is inactive by default. Configuration notes are included directly on the n8n canvas. Store credentials in n8n, not in the repository.
### Required configuration

- Set `SITE_URL` in the date calculation node to your exact GSC property (URL-prefix or domain property).
- Connect Google OAuth2 in both GSC request nodes.
- In **Google Sheets - Append1**, replace `YOUR_GOOGLE_SHEET_ID` and `YOUR_SHEET_TAB_NAME`, then connect Google Sheets OAuth2.
- Replace `YOUR_GOOGLE_SHEET_ID` in the message builder's report link as well.
- Set `YOUR_TELEGRAM_CHAT_ID` and connect your Telegram bot in **Telegram Alert1**. Ensure the bot can send messages to the destination.

## Output

Create a header row in the destination spreadsheet with these exact auto-mapped fields:

```text
reportDate, status, page, http_status, message, clicksBefore, clicksAfter, clicksChangePct, impressionsBefore, impressionsAfter, positionBefore, positionAfter
```

Telegram receives a Persian summary with the most significant URLs and a link to the spreadsheet. Sheets retains the detailed rows for manual review.

## Limitations

- GSC retrieval is capped at 5,000 requested rows per period; absence from the response does not prove zero actual traffic.
- HEAD responses may differ from GET responses. The existing status parser defaults to 200 when no status can be extracted, so ambiguous errors need manual verification.
- If no candidates survive filtering, downstream nodes may not run; a no-decay notification is not guaranteed.
- Repeated runs append rows rather than deduplicating historical records. Traffic decline is a signal, not proof of content quality deterioration.

## Skills demonstrated

API integration · scheduled data extraction · JavaScript transformation · period-over-period analysis · HTTP validation · multi-channel reporting
