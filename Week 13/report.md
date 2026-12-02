# City infrastructure service requests: concentration and classification review

## Executive summary

The available data contains 2,000 service requests dated 1 January–31 December 2025, plus district population and contextual event tables. The original intake category is dominated by Road Maintenance (632 requests; 31.6%). Request volume reached its highest monthly value in July (193) and lowest in February (135). Eastbank had both the greatest request count (388) and greatest population-normalized rate (431.1 per 100,000 residents); North Harbor had the lowest rate (267.6 per 100,000). These are concentrations in recorded requests, not verified incident prevalence.

A key limitation is that the discovered database schema contains **no LLM-derived `incident_type`, `urgency`, or `safety_hazard` fields**. It is therefore not possible to compare those outputs against the original intake labels, assess classification agreement, or produce a structured safety-hazard count from these tables. The findings below describe intake classifications and recorded request patterns only.

## Quantitative findings

1. **Intake category:** Road Maintenance is the largest original intake category at 632/2,000 requests (31.6%); Sanitation is next at 286 (14.3%), followed by General Inquiry at 274 (13.7%). Traffic Signal is the smallest at 59 (3.0%). These figures count requests, not confirmed distinct infrastructure defects.
2. **Timing:** July had the most requests (193), while February had the fewest (135). Monthly totals are plotted below. This is a descriptive time pattern; it does not explain why volumes changed.
3. **Population-normalized district concentration:** Eastbank recorded 388 requests, or 431.1 per 100,000 residents, the highest district rate. North Harbor recorded 198, or 267.6 per 100,000, the lowest. Eastbank’s rate is about 1.61 times North Harbor’s (431.1 / 267.6). Population normalization changes the comparison from raw counts, but does not adjust for road network size, service access, reporting behavior, or other factors.
4. **Original intake priority:** 1,443 requests (72.2%) were marked Routine, 422 (21.1%) High, and 135 (6.8%) Unassigned. These are intake labels, not a validated urgency or safety assessment.

## Visualizations

![Monthly service request counts in 2025](charts/monthly_requests.png)

![Requests by original intake category](charts/requests_by_intake_category.png)

![District requests per 100,000 residents](charts/district_rate_per_100k.png)

## Intake classifications versus LLM-derived fields

The requests table includes `intake_category` and `intake_priority`, along with request descriptions, status, and closure information. It does **not** include `incident_type`, `urgency`, or `safety_hazard`, nor was a separate table with those fields present in the discovered database structure. Thus:

- Intake category and priority distributions can be reported (above), but there is no available LLM label distribution to compare with them.
- Category/incident-type agreement, priority/urgency agreement, hazard recall, and disagreement examples cannot be computed from these data.
- Do not interpret `intake_priority` as equivalent to LLM urgency or infer a binary safety-hazard label from free-text descriptions without a documented labeling method and validation.

## Data quality and interpretation caveats

- The requests table has 2,000 rows and covers the full calendar year 2025. The queried completeness checks found no null district, creation timestamp, intake category, intake priority, or missing/blank description values. However, complete fields do not guarantee complete incident reporting or accurate descriptions.
- Six requests are still Open and have no `closed_at`; 135 have Unassigned intake priority. The closure reason is marked Duplicate for 184 requests. These classifications may affect interpretation of workload and outcomes; they should not be silently treated as resolved, distinct hazards, or verified duplicates.
- There are 1,986 distinct `incident_id` values among the 2,000 request rows, so request count is not identical to distinct incident count. The 14-row difference indicates repeated incident IDs in the data, but does not establish whether reports were valid duplicates or related follow-ups.
- District populations differ (61,000–95,000 in the supplied district table), so raw counts alone are not directly comparable. Per-100,000 rates address population size only; populations are supplied district-level denominators, and no uncertainty estimates or exposure adjustment are available.
- Text descriptions, intake labels, and closure reasons can be incomplete, ambiguous, or misclassified. This dataset cannot establish the severity of an actual hazard, the condition of infrastructure, or whether a reported issue was physically verified.

## Recommended next investigation

Conduct a targeted, human-reviewed validation of requests in Eastbank and North Harbor, sampling across intake category and priority, and link them to geocoded asset inspections and work orders. In parallel, obtain the missing documented LLM output fields (and model/version/labeling guidance) so analysts can compare them with intake records and adjudicated outcomes. **Observed correlations or concentrations do not prove causation**; in particular, the district and monthly patterns do not establish what caused reporting volumes or underlying infrastructure conditions.

## Reproducibility notes

All reported counts and rates were calculated with read-only DuckDB `SELECT` queries on the discovered `requests` and `districts` tables. Monthly totals use `date_trunc('month', created_at)`; category and priority totals use grouped request counts; district rates use `100,000 × request count / district population`. Chart queries use these same groupings and return only `x` and numeric `y` values.