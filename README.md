# Breadsync: Revenue and Retention Dashboard

**Live client project** · Subscription SaaS business with real paying users · Built with n8n and Google Sheets

![Breadsync business performance and retention dashboard (revenue figures blurred)](images/dashboard-redacted.png)

*The real dashboard. Dollar amounts are blurred to keep the business's finances private. Percentages and subscriber counts are shown.*

---

## The problem

Breadsync is a subscription software business. To see how the business was doing, someone had to pull billing reports by hand and piece them together. That meant the numbers were always a little out of date, and nobody was watching retention closely.

## What I built

A live dashboard in Google Sheets, a tool the owner already knew and used every day, so there was nothing new to learn.

- An **n8n workflow** syncs subscription and customer records into the sheet on a schedule (and through a webhook), and writes a log line every time it runs, so it's easy to tell whether the data is fresh.
- The sheet turns those records into the numbers the owner actually cares about: monthly recurring revenue (MRR), paying subscribers, trial-to-paid conversion, customer churn, churned revenue and inactive customers.
- Charts show each of those over the last 12 months.

It replaced the hand-pulled billing reports completely.

## What it showed

- **Growth:** the dashboard tracked roughly **6x MRR growth over 7 months**.
- **A churn problem nobody had seen yet:** customer churn jumped from **9.3% to 20.6% in a single month**. The dashboard surfaced it before the team noticed.

## What I did about the churn spike

Catching the problem was only useful if something happened next. I launched **automated retention and win-back emails** to reach customers who had canceled or gone quiet, instead of letting them drift away.

## Judgment calls

- **Used the tool the owner already lives in.** The dashboard is a Google Sheet, not a new BI product, because the owner already knew it and used it every day, so there was nothing new to learn.
- **Made stale data obvious.** The sync writes a log line every time it runs, so anyone can tell at a glance whether the numbers are fresh instead of trusting a chart that quietly stopped updating.
- **Shared the work without sharing the finances.** Dollar amounts are blurred in the screenshot and the workflow export uses made-up demo records, so the project can be shown publicly without exposing the business or its customers.

## What's in this repo

| File | What it is |
| --- | --- |
| `workflows/subscription-data-sync.json` | The n8n workflow that syncs subscriptions and customers into Google Sheets and logs each run |
| `images/dashboard-redacted.png` | Screenshot of the live dashboard with revenue amounts blurred |

The workflow export uses made-up demo records (names like "Alex Morgan" at example.com) and has credentials and sheet IDs removed. No real customer data is in this repo.

## Tools

n8n · Webhooks · Google Sheets (dashboard and charts)

---

Built by [Jon Wright](https://www.linkedin.com/in/jon--wright), AI Implementation Consultant.
