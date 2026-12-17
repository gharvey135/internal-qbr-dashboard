# Northstar Internal QBR Dashboard

**Live:** https://internal-qbr-dashboard.vercel.app

The internal account team's quarterly business review for Northstar Retail Group,
a fictional customer running an AI support assistant in production. Northstar,
its deployment and its numbers are an exercise I wrote myself to show how I
would run an account review behind the scenes.

## Who the page is for

The internal account team. It covers 1 to 31 August 2026: account health, trends
over the period, operational risks, the expansion picture, and the decisions
that need making. It carries the commercial judgment that is deliberately kept
out of the customer-facing view:
[northstar-account-dashboard](https://github.com/gharvey135/northstar-account-dashboard)
([live](https://northstar-account-dashboard.vercel.app)). Both pages are built
from the same data, so the two can be compared side by side.

## How it is built

- Every figure on the page comes from one CSV:
  [`internal-qbr-dashboard/data/northstar_flagship_30_day_metrics.csv`](internal-qbr-dashboard/data/northstar_flagship_30_day_metrics.csv)
  (31 daily rows, one deployment, no imputation).
- The page is a single static [`index.html`](internal-qbr-dashboard/index.html)
  with inline CSS, inline JavaScript and the data inlined. Charts are drawn as
  SVG by the page's own code. No framework, no build step, no dependencies.
- To view it locally, open `internal-qbr-dashboard/index.html` in a browser.

## Deployment

Vercel, with the project's Root Directory set to `internal-qbr-dashboard/`,
Framework Preset "Other", no build command. Pushes to `main` deploy automatically.
More detail is in [`internal-qbr-dashboard/README.md`](internal-qbr-dashboard/README.md).

Built by Georgia Harvey. MIT licensed.
