# ClearQuote Customer Success Dashboard — PRD

**Author:** Samrat Singha Roy  
**Role Applied For:** Product Analyst  
**Date:** April 2026  
**Version:** 1.0

---

## 1. Problem Statement

The ClearQuote Customer Success team currently pieces together customer health, usage behaviour, support activity, and fleet data from multiple disconnected spreadsheets and manually maintained reports. This creates a slow, error-prone workflow where CSMs spend time on information retrieval instead of proactive customer engagement. Critical signals — an at-risk customer spiking their damage rate, a ticket sitting unresolved for 45 days, or an Enterprise account going quiet — can easily go unnoticed.

My goal with this dashboard was to collapse that fragmented view into a single, always-current source of truth that lets any CSM open their laptop and immediately answer: _Who needs my attention today, and why?_

---

## 2. User Personas

**Primary: Customer Success Manager (CSM)**  
Day-to-day user. Needs a fast read on account health, recent ticket activity, and usage trends for their book of business. They care about action signals, not raw numbers — they want to see the amber and red flags without digging.

**Secondary: CS Team Lead / VP of CS**  
Checks in weekly or before QBRs. Needs portfolio-level MRR visibility, CSM workload balance, and churn risk concentration. Wants executive-readable summaries, not granular row-level data.

**Tertiary: Operations / Integrations Team**  
Periodic user. Wants fleet composition data, telematics provider coverage, and FMS platform fragmentation to plan integration roadmaps and onboarding resources.

---

## 3. Requirements Prioritisation (MoSCoW)

### Must Have

- **Tab 1 · Customer Overview:** Status, tier, MRR, CSM, and geography in a searchable/filterable table. US map pin view showing account concentration and health by colour.
- **Tab 2 · Usage Metrics:** Monthly inspection volumes, damage rates, active drivers, and API usage — both trending over 15 months and per-customer snapshots for the latest period.
- **Tab 3 · Support & Comms:** Open/active ticket list with priority, channel, CSAT, and ageing. Summary charts for status distribution and escalation concentration.
- **Tab 4 · Fleet Distribution:** Vehicle type breakdown, telematics and FMS provider coverage, EV adoption, and average fleet age per customer.
- Functional search and multi-filter on both the customer table and ticket table.

### Should Have

- MRR rollup by CSM (identifies workload skew and revenue concentration risk).
- Damage rate distribution histogram (highlights which customers are outliers for proactive outreach).
- Ticket ageing chart (bucket view: ≤7 days, 8–30, 31–60, 60+ to surface stale open tickets).
- Colour-coded fleet composition bars per customer (visual shorthand for fleet diversity).
- CSAT breakdown by CSM (early signal for relationship or process issues).

### Could Have

- Google SSO restricted to `@clearquote.io` (noted as optional in the brief; not implemented in the static version but straightforward to add server-side).
- Loom walkthrough (optional per brief).
- Real-time refresh / webhook integration with the live data layer.

### Won't Have (this iteration)

- Customer-facing portal access.
- Automated alerting / email digests.
- Predictive churn scoring (would require training data beyond what the dataset provides).

---

## 4. Design Decisions

**Single-file HTML with embedded data:**  
The assignment asked for a "browser-based internal dashboard" that is deployable or runnable locally. A single HTML file with the data embedded satisfies both constraints — it opens in any browser with no server required, and the code is easy to inspect, fork, and extend. In a production setting, this would be a React or Vue app backed by a REST/GraphQL layer fetching from a proper database.

**Tab structure matches the brief's four data domains:**  
I kept the tab names close to the brief's language so the mapping between requirements and delivered features is immediately transparent during evaluation. Each tab is independently scrollable and self-contained.

**Filters on every table:**  
The brief said "reasonable search, filter, or sort functionality where it adds value." I implemented text search plus categorical dropdown filters on both the Customer Overview and Support tables — the two views where CSMs are most likely to want to narrow down to their own book of business or a specific priority level.

**US map with D3 + topojson:**  
Rather than a static image, I used real US topology data from the `us-atlas` package to render an interactive SVG choropleth. Each customer appears as a colour-coded circle (green = Active, amber = At Risk, red = Churned) with a hover tooltip showing company name, status, and MRR.

**Fleet composition bars:**  
Instead of just listing vehicle counts, I rendered a proportional stacked bar for each customer in the Fleet tab. This gives a spatial sense of fleet diversity at a glance — a CSM can see immediately that EagleWing Freight is ~88% cargo vans while Driftwood Delivery is ~76% Sprinters.

**Chart.js for all charts:**  
Chart.js is lightweight, renders cleanly in a self-contained HTML file, and covers all the chart types needed (line, bar, horizontal bar, doughnut). No build step required.

---

## 5. Trade-offs Made

| Decision                                                | Trade-off                                                                                                                                                                               |
| ------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Static HTML, no backend                                 | Fast to ship and easy to run locally; but data updates require a code change. In production, this would connect to a live API.                                                          |
| Embedded data, not a fetch() call                       | Avoids CORS / network issues in a local file context; but makes the file larger. Would be replaced by API calls in a real deployment.                                                   |
| Six customers in the Usage trend chart (data available) | The full 30-customer dataset was too large to embed inline as separate per-month arrays within the token budget; aggregate trends and the Mar-26 snapshot table cover all 30 customers. |
| No authentication layer                                 | Google SSO was marked optional; implementing it requires a server-side callback URL that doesn't exist for a static file. Noted and scoped out explicitly.                              |
| Chart.js over D3 for non-map charts                     | D3 is more powerful but requires significantly more code for standard chart types. Chart.js gets clean outputs faster with less risk of rendering issues in a self-contained file.      |

---

## 6. Data Modelling Notes

The four sheets were joined on `Customer ID` as the primary key:

- **Customers** (1:1 with accounts) — serves as the master entity table.
- **Usage** (many:1 — 15 rows per customer) — joined to Customers on `Customer ID` for per-customer trend views; aggregated across all customers for portfolio-level charts.
- **Tickets** (many:1) — joined to Customers for company name display and CSM attribution.
- **Fleet** (1:1 with accounts) — joined to Customers for the combined fleet-and-customer view.

The most interesting modelling choice was the Usage tab's dual mode: the trend line shows either aggregate (sum/average across all 30 customers) or individual (one customer's 15-month series), switchable via dropdown. This keeps both the portfolio view and the account-level diagnostic view in the same panel.

---

## 7. If I Had More Time

- Add a **"My Accounts" toggle** that filters the dashboard to the logged-in CSM's book of business.
- Build a **Customer Health Score** compositing usage trend, damage rate direction, ticket open count, and contract tenure — surfaced as a single number on the Overview tab.
- Add **month-over-month delta badges** on the Usage stat cards (e.g., inspections ↑ 8% vs last month).
- Implement the **Google SSO** gate using Firebase Auth or a lightweight Node.js proxy.
- Export individual customer snapshots as **one-page PDF briefs** for QBR prep.

---
