# Potentially Hazardous City Infrastructure Incidents

## Executive summary
The 2,000 service-request records cover 2025 and show a descriptive concentration in road-related reports (628, or 31.4% of all records); the LLM marked 483 of those road reports as safety hazards. LLM-labeled hazard-yes counts peaked in June (104). By population-normalized count, Eastbank (211.1 per 100,000 residents) and Old Port (207.1) had the highest district rates, though Eastbank also had the most requests in raw terms. These are screening signals, not verified incident rates: 40.8% of hazard labels are unknown, and request records are not necessarily unique or complete incidents.

## Quantitative results
1. **Incident type concentration:** LLM-derived `road` is the largest type, with 628/2,000 requests (31.4%). Of these, 483 were labeled hazard `yes` (76.9%). The next largest category, `sanitation`, had 285 requests. These labels are automated classifications, not field-verified hazards.
2. **Time concentration:** The highest monthly count of LLM-labeled hazard-yes requests was June 2025 (104); January was lowest (55). Monthly request volume also varied (136 in January and 187 in June), so these counts alone do not establish a change in underlying hazard risk.
3. **Districts and population:** Eastbank had the most requests (388) and the highest hazard-yes count per resident (190/90,000 = **211.1 per 100,000**). Old Port was close behind at **207.1 per 100,000** (174/84,000). North Harbor was lowest at 112.2 per 100,000. Raw request counts range from 187 in Cedar Hills to 388 in Eastbank, so comparing raw totals alone would not account for population differences.
4. **Uncertainty in the labels:** Across the joined requests and classifications, 944/2,000 (47.2%) were labeled hazard `yes`, while 815/2,000 (40.8%) were `unknown`. Incident type was `unknown` for 105 records (5.3%) and urgency was `unknown` for 250 (12.5%). Unknown should not be interpreted as safe or non-urgent.

## Visualizations
The charts below use the joined request/classification data, with district population from the districts table where noted.

![Monthly LLM-labeled hazard-yes request counts](charts/hazard_yes_by_month.png)

![LLM-labeled hazard-yes requests per 100,000 residents by district](charts/hazard_rate_by_district.png)

![Requests by LLM-derived incident type](charts/requests_by_llm_incident_type.png)

## Classification analysis: intake vs. LLM-derived fields
I joined `requests` to `llm_classifications` on `request_id` (2,000 joined rows). The original intake categories and LLM `incident_type` are not identical vocabularies, so the comparison below uses direct semantic pairings where clear: Road Maintenance→road, Sanitation→sanitation, Drainage→drainage, Streetlight→electrical, Water Service→water, Tree Maintenance→tree, and Traffic Signal→traffic_signal.

Agreement was uneven but often substantial for those categories: Road Maintenance matched `road` in 510/632 records (80.7%); Sanitation matched `sanitation` in 232/286 (81.1%); and Drainage matched `drainage` in 117/177 (66.1%). Streetlight→electrical matched 151/175 (86.3%). In contrast, the LLM assigned a range of types to intake `Other` and `General Inquiry`; these broad intake labels do not support a direct one-to-one agreement measure.

Original intake priority also did not map perfectly to LLM urgency. Of 422 requests marked intake `High`, 277 (65.6%) were labeled `urgent`; however, 284 requests marked intake `Routine` were also labeled urgent (284/1,443, 19.7%). These differences warrant review, but neither the intake label nor an LLM label is a verified clinical-style ground truth for hazard severity. For the LLM safety-hazard field, 944 labels were `yes`, 241 `no`, and 815 `unknown`.

## Caveats
- **Uncertain labels:** The large `unknown` share—especially 815 unknown safety-hazard labels—limits any inference about the true prevalence or location of hazards. LLM classifications are derived judgments and may be mistaken; `unknown` is not equivalent to `no`.
- **Missing data:** No request rows lacked a district assignment or a nonblank description in the checks performed, but this does not guarantee the descriptions contain enough detail for reliable triage. Unknown classification values remain a material data limitation.
- **Population differences:** Districts range from 61,000 residents (Cedar Hills) to 95,000 (Southpoint). Population-normalized counts are more comparable than raw counts, but residents are only a denominator proxy; they do not account for road length, asset inventory, daytime population, reporting access, or service-request propensity.
- **Incomplete or non-unique requests:** Six requests remained open and had no `closed_at` timestamp; 184 were closed as duplicates. There are 1,986 distinct `incident_id` values among 2,000 requests, so request counts should not automatically be treated as unique physical incidents. The records do not establish whether open or duplicate requests represent unresolved, repeated, or fully addressed hazards.
- **Descriptive analysis only:** The monthly and district concentrations are counts/rates in this dataset, not statistical tests or verified causal effects. In particular, monthly hazard counts are not adjusted for total requests, exposure, or reporting behavior.

## Recommendation
Conduct a targeted, field-verified review of road-related requests in Eastbank and Old Port: sample the underlying descriptions, reconcile duplicate and open records to unique locations/assets, and inspect those locations against road-condition and maintenance records. This would test whether the high observed per-capita counts correspond to verified infrastructure problems and help prioritize follow-up. The observed correlations and concentrations do **not** prove that district characteristics or any other factor caused the incidents.
