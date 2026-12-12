# Automated SEO Content Decay Monitoring

An automated SEO monitoring workflow built with n8n to identify website pages experiencing significant organic traffic declines.

## Project Overview

This workflow runs weekly and analyzes Google Search Console data to detect pages with declining organic clicks.

It compares two consecutive 30-day periods, identifies potentially declining pages, validates their HTTP response status, and delivers automated reports through Google Sheets and Telegram.

## Business Problem

Manually monitoring organic traffic performance across multiple website pages can be time-consuming.

This workflow automates the identification of pages that may require SEO investigation, helping reduce repetitive manual checks and prioritize potential traffic losses.

## Workflow Process

1. **Scheduled Trigger:** Runs automatically every Saturday at 8 AM.
2. **Date Calculation:** Defines two consecutive 30-day comparison periods, accounting for reporting data delays.
3. **GSC Data Collection:** Retrieves page-level clicks, impressions, and average positions through the Google Search Console API.
4. **Decay Analysis:** Compares page performance and identifies significant click declines.
5. **Priority Classification:** Flags pages with zero current-period clicks as URGENT when they previously received at least 10 clicks.
6. **HTTP Validation:** Checks page response status and excludes HTTP 301 and 404 results from the final report.
7. **Data Reporting:** Appends the results to Google Sheets.
8. **Telegram Notifications:** Sends a summarized report with priority pages and a link to the report.

## Technologies & Integrations

- n8n
- Google Search Console API
- JavaScript
- Google Sheets
- Telegram Bot API
- HTTP Requests

## Key Features

- Weekly automated monitoring
- Comparison of consecutive 30-day periods
- Configurable traffic decline thresholds
- Priority alerts for pages with zero clicks
- HTTP response validation
- Automated reporting and notifications

## My Contribution

Designed and configured the workflow logic, including performance comparison, decline detection, data processing, and automated reporting.

## Workflow Preview

![Workflow Overview](images/workflow-overview.png)

## Sample Outputs

**Google Sheets Report**

![Sample Report](images/sample-report.png)

**Telegram Notification**

![Telegram Alert](images/telegram-alert.png)

## Setup Notes

1. Import `workflow.json` into an n8n instance.
2. Configure Google Search Console and Google Sheets credentials.
3. Configure Telegram Bot credentials.
4. Update the target website URL and reporting settings.
5. Review the workflow configuration before activation.

**Note:** The exported workflow does not include usable credentials. Users must configure their own integrations before running it.

## Project Status

Actively running in a production environment.

*Sensitive credentials, identifiers, and business data have been excluded from the public version.*
