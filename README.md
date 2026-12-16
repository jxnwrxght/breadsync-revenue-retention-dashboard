# Breadsync: Revenue and Retention Dashboard

**Live client project** · Independent AI implementation work · Small subscription SaaS, ~60 subscribers · n8n, webhooks, Google Sheets

![Breadsync business performance and retention dashboard (revenue figures blurred)](images/dashboard-redacted.png)

*The real dashboard. Dollar amounts are blurred to keep the business's finances private. Only percentages and counts are shown.*

---

## The problem

Breadsync is a small subscription software business with about 60 subscribers. To see how the business was doing, someone had to pull billing reports by hand and piece them together. The owner had no real view of the business, and nobody was watching retention closely.

## What I built

A live dashboard in Google Sheets, a tool the owner already knew and used every day, so there was nothing new to learn.

- An **n8n workflow** syncs subscription and customer records into the sheet on a schedule (and through a webhook), and writes a log line every time it runs, so it's easy to tell whether the data is fresh.
- The sheet turns those records into the numbers the owner actually cares about: monthly recurring revenue (MRR), paying subscribers, trial-to-paid conversion, customer churn, churned revenue and inactive customers.
- Charts show each of those over the last 12 months.

It replaced the hand-pulled billing reports completely and gave the owner his first real view of the business.

## What it showed

- **Growth:** the dashboard tracked roughly **6x MRR growth over 7 months**.
- **A churn problem growth was hiding:** customer churn jumped from **9.3% to 20.6%**. Revenue was still climbing, so without the dashboard it would have been easy to miss.

## What I did about the churn spike

Catching the problem was only useful if something happened next. I launched **automated retention emails** for three groups: trials about to end, inactive users, and customers who had cancelled.

- **Trial-to-paid conversion rose 4.8 points.**
- **4 win-backs recovered about 12% of monthly revenue.**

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
