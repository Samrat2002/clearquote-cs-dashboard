# ClearQuote — Customer Success Dashboard

A browser-based internal dashboard built for the ClearQuote Product Analyst assignment. It replaces the CS team's fragmented spreadsheet workflow with a single, unified view of customer health, usage behaviour, support activity, and fleet composition.

---

## How to Run

No installation. No server. No dependencies to install.

1. Download `clearquote_cs_dashboard.html`
2. Open it in any modern browser (Chrome, Firefox, Edge, Safari)
3. That's it — the dashboard loads instantly

> The US map on the Customer Overview tab fetches topology data from a public CDN (`cdn.jsdelivr.net`). An internet connection is required for that one component. Everything else works fully offline.

---

## What's Inside

The dashboard has four tabs, each corresponding to a data domain from the assignment:

| Tab                    | What it shows                                                                                                                                                                                                               |
| ---------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Customer Overview**  | All 30 customers with status, tier, MRR, CSM, and location. Includes a live US map with colour-coded pins and MRR breakdowns by tier and CSM. Search and filter by status, tier, and CSM.                                   |
| **Usage Metrics**      | 15-month inspection volume, damage rate, active driver, and API call trends — switchable between aggregate (all customers) and individual account views. Includes a Mar-26 snapshot table for all 30 customers.             |
| **Support & Comms**    | All 80 support tickets with priority, channel, CSAT scores, and ageing. Charts for status distribution, channel breakdown, CSAT by CSM, and open ticket ageing buckets. Search and filter by status, priority, and channel. |
| **Fleet Distribution** | Vehicle type breakdown (cargo, sprinter, box truck, pickup, EV), telematics provider and FMS platform coverage, use case distribution, and a per-customer fleet composition bar for each account.                           |

---

## Tech Stack

| Layer       | Tool                                                                                                                               |
| ----------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| UI & layout | Vanilla HTML5 + CSS3                                                                                                               |
| Charts      | [Chart.js 4.4.1](https://www.chartjs.org/)                                                                                         |
| US Map      | [D3.js 7](https://d3js.org/) + [TopoJSON](https://github.com/topojson/topojson) + [us-atlas](https://github.com/topojson/us-atlas) |
| Fonts       | DM Sans + DM Mono (Google Fonts)                                                                                                   |
| Data        | Embedded directly from the assignment's dummy dataset (30 customers, 15 months of usage, 80 tickets, 30 fleet records)             |

No build step. No npm. No framework. Single file.

---

## Project Structure

```
clearquote-cs-dashboard/
├── clearquote_cs_dashboard.html   # The full dashboard (open this)
├── clearquote_prd.md              # Product Requirements Document
└── README.md                      # This file
```

---

## PRD

The accompanying PRD (`clearquote_prd.md`) covers:

- Problem statement
- User personas (CSM, CS Lead, Ops team)
- MoSCoW prioritisation
- Design decisions and rationale
- Trade-offs made
- What I'd build next with more time

---

## Author

**Samrat Singha Roy**  
Senior Software Developer (Full Stack) — Eyemode, Kolkata  
[samratsingharoy31@gmail.com](mailto:samratsingharoy31@gmail.com)  
[LinkedIn](https://www.linkedin.com/in/samrat-singha-roy/)

---

_Built for the ClearQuote Product Analyst Assignment — April 2026_
