# GTM Revenue Engine: Claude + n8n + HubSpot

Two revenue workflows that turn speed and memory into pipeline: answer every inbound lead in under a minute, and recover deals you already lost. Built with Claude for judgement, n8n for orchestration and HubSpot as the system of record.

| Workflow | What it does | Estimated impact | Case study |
|---|---|---|---|
| [Speed to Lead](docs/01-speed-to-lead-hubspot.md) | Every demo request is researched, qualified by Claude, routed in HubSpot and answered personally in under a minute. | **< 60 sec** from form to reply | [PDF](case-studies/01-speed-to-lead-hubspot.pdf) |
| [Closed Lost Win Back](docs/02-closed-lost-win-back-hubspot.md) | Every Monday it rechecks lost deals for new signals and hands reps the ones worth reopening, with a draft ready. | **Free pipeline** from deals you already lost | [PDF](case-studies/02-closed-lost-win-back-hubspot.pdf) |

## Start in 2 minutes
1. Download a JSON from [`workflows/`](workflows/).
2. In n8n choose **Import from file**.
3. Follow the build guide in [`docs/`](docs/) for that workflow. Each guide explains what it is, why it exists, how it helps, every step, and includes a Loom script.

Sample test data lives in [`samples/`](samples/). Everything in it is fictional.

## How these are built
* Every workflow was imported into a real n8n instance, and every node type, version and parameter was checked against n8n's own node definitions.
* Prompts ask Claude for strict JSON, and each one has a parser fallback.
* Maths, scoring and policy rules run in code, not in the model.
* People outside the team never receive an AI message without a human approving it, except the Speed to Lead reply, which is the point of that workflow.

## Downloads
* **Case studies (PDF):** one 2 page PDF per workflow in [`case-studies/`](case-studies/), with the story on page 1 and the build guide on page 2. Best for recruiters and anyone who just wants to read.
* **Portfolio pack (PDF):** every case study in one file, in [`case-studies/`](case-studies/).
* **Workflows (JSON):** in [`workflows/`](workflows/), ready for n8n's Import from file.
* **Everything:** use the green Code button, then Download ZIP.

## Portfolio website
This repo is also a website: `index.html` sits at the root. To publish it free, open Settings, then Pages, choose Deploy from a branch, pick `main` and `/ (root)`, and save. It goes live at `https://bhagyshree-dangle.github.io/gtm-revenue-engine/`.

---
Built by **Bhagyshree Dangle (Bugs)** · Dubai, UAE · bhagyshreed12@gmail.com · [LinkedIn](https://linkedin.com/in/bhagyshree-dangle)
