## Business Problem
This project analyzes a hybrid-casual mobile game to identify
opportunities to improve player retention, engagement, and monetization.
Using gameplay telemetry, monetization data, and A/B experiment results,
the goal is to generate actionable product insights that can guide
onboarding, gameplay tuning, and live-ops decisions.
## Metrics Framework
The following KPIs are used to evaluate player behavior across the
entire lifecycle:
- Acquisition: Installs, DAU(Daily active user), MAU(Monthly active user)
- Engagement: Sessions per user, levels completed
- Retention: D1, D3, D7 retention, churn rate
- Monetization: ARPU((Avg revenue Per User), ARPDAU, payer conversion, LTV(Lifetime Value)
- Experimentation: Retention and ARPU lift with statistical significance
## Data Overview
The dataset consists of four core tables:
- Players: player attributes and install data
- Events: event-based gameplay telemetry
- Monetization: IAP and ad revenue transactions
- Experiments: player-level A/B test assignments

All tables are linked using player_id as the primary key.
## Metric Calculation
Core product KPIs such as DAU, retention, and ARPU were calculated
using event-level telemetry and transaction data. Metrics were
validated at daily and cohort levels to ensure correctness before
further analysis.

Initial KPI validation was performed using Excel.
Deeper retention, funnel, and experiment analysis was conducted
using SQL and Python to generate scalable and reproducible insights,
which were later visualized in Power BI dashboards.


