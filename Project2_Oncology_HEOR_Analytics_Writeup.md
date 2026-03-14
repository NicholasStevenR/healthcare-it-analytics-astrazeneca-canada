# Project 2: Oncology HEOR Time-to-Treatment and Progression-Free Survival Analytics

**Employer:** AstraZeneca Canada | **Role:** Data Analyst, Medical Affairs and HEOR Analytics
**Methods:** XmR Control Chart (Mean Time-to-Treatment, days) + p-Chart (12-Month PFS Rate)
**Tools:** Python (numpy, matplotlib), SPC, RECIST 1.1, CADTH HTAs, NICE Oncology Framework

---

## Business Context

AstraZeneca Canada's oncology portfolio — including Tagrisso (osimertinib), Lynparza (olaparib), and Imfinzi (durvalumab) — depends on real-world time-to-treatment (TTT) and progression-free survival (PFS) data to support CADTH pCODR submissions, provincial cancer agency negotiations, and Health Technology Assessments. This project applied SPC to 24 months of oncology real-world data across NSCLC (38.4%), breast (24.4%), ovarian (20.4%), and other cancer types (16.8%) to identify variation affecting patient outcomes and formulary positioning.

---

## XmR Analysis: Mean Time to First Treatment Initiation (X-bar = 18.4 days)

The Individual (X) chart tracked the mean number of days from pathological diagnosis to first systemic treatment across participating cancer centres. Lower values indicate faster access to care. Control limits: X-bar ± 3σ (σ = MR-bar / 1.128).

**Out-of-Control Events:**

1. **Month 4 — COVID-19 Diagnostic Laboratory Closure (above UCL, 27.8 days):** COVID restrictions closed molecular pathology labs at 6 participating cancer centres, creating a 9.4-day above-UCL delay in time-to-treatment. Biomarker testing (EGFR, ALK, PD-L1) could not be completed before treatment decisions, forcing empirical rather than biomarker-driven therapy selection.

2. **Month 12 — Liquid Biopsy Fast-Track Protocol (below LCL, 11.2 days):** Implementation of a ctDNA liquid biopsy fast-track protocol — enabling biomarker results within 5 days vs. 14 days for tissue biopsy — reduced mean TTT 7.2 days below X-bar. The signal was sustained for 6 consecutive months, confirming the protocol as a special-cause improvement.

3. **Month 21 — Diagnostic Capacity Backlog (above UCL, 28.4 days):** A combination of post-COVID diagnostic backlog and provincial pathology lab workforce shortage drove TTT 10.0 days above UCL. Analysis identified NSCLC patients as disproportionately affected (60% of backlog), informing a targeted triage protocol for EGFR-mutated NSCLC cases.

---

## p-Chart Analysis: 12-Month Progression-Free Survival Rate (p-bar = 72.4%, n = 200/month)

The p-chart tracked the proportion of patients progression-free at 12 months per RECIST 1.1 criteria. UCL/LCL: p-bar ± 3√(p-bar(1−p-bar)/n).

**Out-of-Control Events:**

1. **Month 6 — Tagrisso ADAURA Adjuvant Data — Early Treatment (above UCL, 81.2%):** Publication of the ADAURA trial results demonstrating significant DFS benefit of adjuvant osimertinib triggered expanded use in Stage IB-IIIA resected EGFR-mutated NSCLC patients. 12-month PFS rose 8.8pp above UCL across the NSCLC cohort — a favourable signal confirming real-world replication of ADAURA outcomes.

2. **Month 14 — COVID Treatment Delay Impact on Outcomes (below LCL, 63.8%):** Patients whose treatment initiation was delayed during the Month 4 COVID diagnostic closure showed materially worse 12-month PFS outcomes 10 months later — 8.6pp below LCL. This lagged signal confirmed the clinical impact of the earlier TTT delay and was submitted as real-world evidence to Health Canada.

3. **Month 22 — Biomarker Testing Gap — Suboptimal Patient Selection (below LCL, 63.4%):** During the Month 21 diagnostic backlog, a cohort of patients initiated empirical chemotherapy without EGFR mutation testing. Their 12-month PFS was 9.0pp below LCL — consistent with the known inferior PFS of EGFR-mutated NSCLC patients on cytotoxic chemotherapy vs. targeted therapy. Finding directly informed the EGFR triage protocol.

---

## Key Findings & Impact

- Mean TTT of 18.4 days is 8.4 days above the Canadian Partnership Against Cancer 10-day benchmark for high-priority biomarker-positive cancers.
- Liquid biopsy fast-track produced the largest TTT improvement: -7.2 days, with estimated impact of improving outcomes for ~144 patients annually at the study volume.
- The 10-month lag between COVID diagnostic delay (Month 4 XmR above-UCL) and PFS deterioration (Month 14 p-chart below-LCL) established a leading-indicator model for outcome monitoring.
- ADAURA real-world PFS signal (+8.8pp) submitted to CADTH as supporting evidence for Tagrisso adjuvant listing; NSCLC triage protocol adopted by 4 provincial cancer agencies.
