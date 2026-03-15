# ⚡ Lead Intelligence Engine

> AI-powered lead scoring and intelligence system — built for Spectre Flow.

## What It Does

Every inbound lead gets analyzed, scored, and stored automatically — no manual qualification needed.

When a prospect submits the form, the system:
1. Captures lead details via a custom n8n form
2. Sends data to an AI Analyst powered by Ollama/Gemini
3. Scores the lead 1–10 using a custom algorithm
4. Generates an industry analysis and strategic recommendation
5. Displays a branded intelligence report to the prospect
6. Stores everything in a self-hosted NocoDB CRM

## Scoring Algorithm

| Category | Max Points |
|---|---|
| Financial Intent (budget signals) | 4 pts |
| Platform Alignment (Shopify/WordPress) | 3 pts |
| Urgency & Readiness | 3 pts |
| **Total** | **10 pts** |

## Tech Stack

- **n8n** — workflow automation
- **Ollama / Gemini** — AI language model
- **NocoDB** — self-hosted CRM database
- **Docker** — containerized infrastructure

## How to Use

1. Import `Lead_intelligence.json` into your n8n instance
2. Configure your Ollama or Gemini credentials
3. Set up NocoDB and update the HTTP Request node with your instance URL and API token
4. Activate the workflow and share the form URL

## Part of Spectre Flow Engine

This workflow is part of the [Spectre Flow](https://spectre-flow-website.vercel.app) AI infrastructure stack.

---
Built by [Ayanokouji](https://github.com/Darkus39) · Spectre Flow
