# B2B SaaS Customer Support & Onboarding Friction Analysis

Operational audit of 300 B2B SaaS support tickets using **MySQL** and **Excel** to identify volume drivers, CSAT bottlenecks, and First Contact Resolution (FCR) gaps.

## Key Findings
- **Onboarding Setup** drives **32.0%** of total ticket volume (96 tickets) with a **19.0 min** AHT and **2.18** CSAT.
- **Bug / Technical** tickets have the lowest CSAT (**1.78**), longest AHT (**22.9 mins**), and **100%** slow outlier rate.
- **Enterprise Tier** shows **21.4 min** AHT and **38% FCR** (vs. **65.6% FCR** for Starter), with **Email** failing FCR **46.2%** of the time.

## Operational Recommendations
1. **Onboarding:** Embed a 3-step interactive checklist in-app on Day 1 + welcome email walkthrough.
2. **Bug / Technical:** Centralize a Known-Issues KB for agents, send proactive ETA emails on major bugs, and run a weekly Support–Engineering triage sync.
3. **Enterprise & Email:** Add required diagnostic fields (account ID, logs, urgency) to the support form and route Enterprise tickets to a dedicated senior queue.

## Files Included
- `v1_ops_analysis.sql` — All 5 diagnostic SQL queries
- `saas_ops_summary.xlsx` — Summary tables and charts
- `Customer_Operations_Friction_Tear_Sheet_Nithishkumar_R.pdf` — 1-page executive tear-sheet
