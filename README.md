# Eldorado CareFlow | Healthcare Operational Analytics

**Ifeoma Edeh | Power BI · DAX · Healthcare Analytics · Information Governance**

## Project overview
A healthcare analytics portfolio case study investigating patient flow, waiting-time variation and recorded patient experience across five hospital departments. The encounter-level dataset contains 1,000 records originally dated 1 January–28 June 2026. This is a simulated dataset and not live NHS patient data or commissioned hospital work for data security purposes.

## Business question
Where should operational leaders prioritise investigation to improve patient flow and experience?

| KPI | Result |
|---|---:|
| Encounters | 1,000 |
| Mean doctor wait | 55.2 min |
| Median / P90 doctor wait | 49 / 96 min |
| Waits above 30 min | 77.6% |
| Mean length of stay | 145.1 min |
| Recorded LWBS rate | 3.1% |
| Recorded satisfaction | 19.7% |

The 30-minute waiting and 2% LWBS benchmarks are scenario-specific, not NHS national standards.

## Key insights
- Emergency represented 20.9% of encounters but 80.6% of recorded LWBS cases (25 of 31).
- Recorded satisfaction was 44.2% for waits up to 30 minutes and 0% for waits above 90 minutes. This is an association, not evidence of causation.
- All 31 LWBS-flagged encounters had positive recorded consultation durations; the flags require clarification before operational use.

## Report design
**Page 1 — Patient flow and waiting times**: KPI cards, department comparison, monthly trends, arrival-time heatmap and care-stage analysis.

![User-created Power BI dashboard before date refresh](images/dashboard-01-refresh-preview.png)

[2026 refresh reference preview](images/dashboard-01-refresh-preview.png) — static, not a native export.

**Page 2 — Operational performance and patient experience**: proposed drill-down into wait distribution, LWBS concentration, departmental matrix and satisfaction by wait band. The following are data-driven Power BI dashboards.

![Page 2 design preview](images/dashboard-02-preview.png)

## Documentation
- [Analytical case study](docs/case-study.md)
- [Technical implementation and DAX](docs/technical-implementation.md)
- [Data dictionary](docs/data-dictionary.md)
- [Data quality and validation](docs/data-quality.md)
- [Information governance and data ethics](docs/governance.md)

## Recommendations
Prioritise Emergency for investigation, validate LWBS coding, review arrival patterns against staffing and capacity, and monitor median/P90 waits alongside patient experience. No staffing or capacity data were supplied, so a mismatch is not established.

## Data access and reproducibility
Raw encounter data and PBIX are not distributed in this documentation pack pending confirmation of redistribution rights and privacy review. The DAX is a reproducible reference implementation of the verified extract of the PBIX semantic model. The dataset is a CSV and is supplied separately for private use, not public redistribution.


