# Closed Lost Win Back

> Every Monday it rechecks lost deals for new signals and hands reps the ones worth reopening, with a draft ready.

**Area:** Pipeline recovery · **Stack:** Schedule, HubSpot API, Google News RSS, Claude, Gmail, Slack · **Workflow file:** [`workflows/02-closed-lost-win-back-hubspot.json`](../workflows/02-closed-lost-win-back-hubspot.json)

```
Monday → HubSpot lost deals → Company + contact → News signals → Claude verdict → Task + draft + Slack
```

## What is this project
Every Monday it rechecks lost deals for new signals and hands reps the ones worth reopening, with a draft ready.

## The problem it solves
Closed lost deals are the cheapest pipeline a company has: they already know you. But nobody revisits them, so they rot in the CRM.

## Why I built it
A deal lost on budget or timing six months ago may be winnable today, after new funding, a new leader or a new fiscal year. Reps never have time to check hundreds of old deals.

## How it helps
Reps get a short list of lost deals where the reason for no has actually changed, with the angle and the email already written. Every deal is stamped so nothing is checked twice, and leadership sees the recovered pipeline value in Slack.

## What it does, step by step
1. Every Monday it searches HubSpot for deals lost 90 to 365 days ago
2. It pulls the company, primary contact and recorded lost reason
3. It reads 90 days of news about each company
4. Claude judges whether the reason for no has changed and scores the revival from 0 to 100
5. Each deal is stamped in HubSpot with status, score and date
6. Deals scoring 60 or more get a HubSpot task for the owner and a Gmail draft
7. Slack gets a weekly report with the pipeline value worth reopening

## Measured impact
**4 sec per lost deal judged.** Measured: median of 3 runs (4.0 sec). A lost deal with new growth news scored 68 and got a draft every time, and a tiny lost deal with no news scored 8 and was correctly told to wait. 9 of 9 checks passed. See [`benchmarks/`](../benchmarks/) for the raw results.

## Build it yourself in 15 minutes
1. **Get n8n.** Use n8n Cloud (free trial) or self host it. Use a recent n8n 1.x; these workflows were imported and checked against n8n 1.123.
2. **Import the workflow.** In n8n open Workflows, then Import from file, and pick the JSON from the `workflows` folder.
3. **Add credentials.** Click each node with a red warning and connect: Anthropic API key, HubSpot private app token (deals, companies, contacts, tasks scopes), Gmail, Slack.
   * Anthropic: create a key at console.anthropic.com, then in n8n add an "Anthropic" credential.
   * Google: use "Sign in with Google" in n8n for Sheets, Gmail, Drive and Calendar.
4. **Prepare the data.** Create 3 deal properties in HubSpot: win_back_status (Single line text), win_back_score (Number), win_back_checked_on (Date picker). Make sure lost deals have a closed lost reason filled in.
5. **Make it yours.** Edit Win back settings: offer, currency, min_days, max_days and slack_channel.
6. **Test it.** Create two test deals in HubSpot, mark them Closed lost with a close date 4 to 6 months ago and a reason like "No budget this year", then press Test workflow. Watch every node turn green, then open the output.
7. **Switch it on.** Toggle the workflow to Active. Done.

## Design choices worth asking me about
* **Claude returns JSON only**, and a small parser keeps the workflow alive even if the model adds extra words.
* **AI reads, code decides** wherever money or rules are involved, so every number and every policy decision can be explained.
* **A human stays in the loop** for anything sent to a real person outside the team: invites, negotiations and win back emails are drafts, not auto sends.

## Loom walkthrough script (about 110 seconds)
* Hook (0 to 10 sec): "Every CRM has a graveyard of closed lost deals. I built a workflow that digs through it every Monday and finds the ones worth reopening."
* Problem (10 to 20 sec): "A deal lost on budget six months ago might be winnable today, but nobody has time to check."
* Live run (20 to 60 sec): Show the test deals in HubSpot. Run the workflow in n8n and walk through it: lost deals, company and contact, news signals, Claude's verdict.
* Proof (60 to 85 sec): Open one deal in HubSpot. Show win_back_score, the new task with the reason to reach out now, and the Gmail draft.
* Report (85 to 100 sec): Show the Slack report with the pipeline value found this week.
* Close (100 to 110 sec): "No new leads bought. Just smarter use of the pipeline you already paid for. It is on my GitHub. I am Bugs."

---
Built by **Bhagyshree Dangle (Bugs)**, Dubai · [LinkedIn](https://linkedin.com/in/bhagyshree-dangle) · GTM portfolio
