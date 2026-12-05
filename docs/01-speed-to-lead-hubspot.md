# Speed to Lead

> Every demo request is researched, qualified by Claude, routed in HubSpot and answered personally within seconds.

**Area:** Inbound · **Stack:** n8n Form, Claude, HubSpot API, Slack, Gmail · **Workflow file:** [`workflows/01-speed-to-lead-hubspot.json`](../workflows/01-speed-to-lead-hubspot.json)

```
Demo form → Read website → Claude qualifies → Round robin → HubSpot contact + task → Slack + reply
```

## What is this project
Every demo request is researched, qualified by Claude, routed in HubSpot and answered personally within seconds.

## The problem it solves
Most inbound leads wait hours for a reply. By then they have booked a call with a competitor. Reps also waste time on students, spam and poor fits.

## Why I built it
Response time is one of the few sales levers that costs nothing. Research published in Harvard Business Review found firms that tried to reach a lead within an hour were nearly seven times as likely to qualify it as firms that waited longer.

## How it helps
Tier A leads get a personal reply with a booking link within seconds and a CALL NOW task for their owner. Tier C never reaches a rep's calendar. Every decision is written into HubSpot so managers can audit it.

## What it does, step by step
1. A lead fills the demo form
2. The workflow reads their company website
3. Claude scores the fit against your ICP and sorts the lead into tier A, B or C with evidence
4. Round robin picks the next owner fairly
5. The contact is created or updated in HubSpot with AI score, tier and summary
6. A HubSpot task is created for the owner (due in 15 minutes for tier A)
7. Slack pings the owner with the time from form to CRM
8. Tier A and B get a personal reply by email

## Measured impact
**5 sec to qualify and draft the reply, vs 5 min by hand.** Measured: median of 3 runs of the Claude step on a sample lead (5.4 sec): tier A every time, score 92, booking link in every reply, 12 of 12 checks passed. The HubSpot, Slack and email steps add a few seconds and are not in this number. Manual time is my own estimate for research plus a personal email. See [`benchmarks/`](../benchmarks/) for the raw results.

## Build it yourself in 15 minutes
1. **Get n8n.** Use n8n Cloud (free trial) or self host it. Use a recent n8n 1.x; these workflows were imported and checked against n8n 1.123.
2. **Import the workflow.** In n8n open Workflows, then Import from file, and pick the JSON from the `workflows` folder.
3. **Add credentials.** Click each node with a red warning and connect: Anthropic API key, HubSpot private app token (contacts, tasks scopes), Slack, Gmail.
   * Anthropic: create a key at console.anthropic.com, then in n8n add an "Anthropic" credential.
   * Google: use "Sign in with Google" in n8n for Sheets, Gmail, Drive and Calendar.
4. **Prepare the data.** Create 3 contact properties in HubSpot (Settings, Properties, Contact): ai_fit_score (Number), ai_tier (Single line text), ai_summary (Multi line text). Find each rep's owner id in Settings, Users, or with GET /crm/v3/owners.
5. **Make it yours.** Edit Sales settings: your_company, offer, icp, calendar_link, owners_json (name, email, hubspot_owner_id) and slack_channel.
6. **Test it.** Open the form URL and submit a real company website (for example a client of yours) with a work email you own. Watch every node turn green, then open the output.
7. **Switch it on.** Toggle the workflow to Active. Done.

## Design choices worth asking me about
* **Claude returns JSON only**, and a small parser keeps the workflow alive even if the model adds extra words.
* **AI reads, code decides** wherever money or rules are involved, so every number and every policy decision can be explained.
* **A human stays in the loop** for anything sent to a real person outside the team: invites, negotiations and win back emails are drafts, not auto sends.

## Loom walkthrough script (about 110 seconds)
* Hook (0 to 10 sec): "If a lead fills your demo form right now, how long until someone replies? For most companies it is hours. Mine qualifies the lead and drafts a personal reply in about 5 seconds."
* Problem (10 to 20 sec): "Slow replies lose deals, and reps waste time on students and spam."
* Live run (20 to 60 sec): Fill the form with a real company. Switch to n8n and show the execution light up node by node. Say: "It reads their website, Claude scores them against my ideal customer, and picks the next rep fairly."
* Proof in the CRM (60 to 80 sec): Open HubSpot. Show the contact with ai_fit_score, ai_tier and the summary, and the CALL NOW task. Show the Slack ping with the seconds counter.
* The reply (80 to 95 sec): Open the inbox and read the first line of the personal reply out loud.
* Close (95 to 110 sec): "Claude, n8n and HubSpot. The workflow is on my GitHub so you can import it in two minutes. I am Bugs, and I build revenue systems that do not sleep."

---
Built by **Bhagyshree Dangle (Bugs)**, Dubai · [LinkedIn](https://linkedin.com/in/bhagyshree-dangle) · GTM portfolio
