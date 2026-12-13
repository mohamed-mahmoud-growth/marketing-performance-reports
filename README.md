# marketing-performance-reports — campaign reporting that management actually reads

The reporting pack I use for real-estate paid campaigns: how every metric is defined, how the funnel math works, how the monthly budget is split, and the one-page report that goes to management.

Most reporting fails for one reason: the numbers are right but nobody can act on them. This pack is built backwards from the decision. Every KPI here answers a question someone asks in a monthly meeting.

## The problem it solves

Real-estate campaigns are judged on leads, then on deals, and the two are usually measured in different files by different people. This pack closes the gap:

- one definition per metric, so marketing and sales quote the same number,
- a funnel from spend to signed contract, so the drop-off point is visible,
- a budget plan that moves money by evidence, not by mood,
- a one-page monthly report with a decision at the bottom.

## Contents

- `kpi-definitions.md` — every metric with its exact formula and its owner.
- `funnel-model.md` — the funnel from spend to contract, with the stage-to-stage rates that matter.
- `ad-budget-plan.md` — how the monthly budget is split and when it is moved.
- `monthly-report-template.md` — the one-page report, with the decision line at the end.
- `sample-campaign-data.csv` — dummy rows showing the shape of the source data.

## How it is used

1. Platform exports and the CRM go into one sheet, one row per campaign per day.
2. The dashboard recalculates the KPIs from that sheet, never from typed numbers.
3. The monthly report is written from the dashboard, not from the platform dashboards.
4. The report ends with what changes next month and why.

## Notes

- All sample data in this repository is dummy. No client, company, or campaign data is published.
- The pack assumes a developer selling units with a sales team, where the sale is closed offline and reported back into the CRM.
