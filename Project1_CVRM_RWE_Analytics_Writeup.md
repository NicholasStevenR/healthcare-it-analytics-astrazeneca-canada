# Project 1: CVRM Real-World Evidence Study Enrollment and Medication Persistence Analytics

**Employer:** AstraZeneca Canada | **Role:** Data Analyst, Medical Affairs and HEOR Analytics
**Methods:** XmR Control Chart (RWE Site Enrollment Rate) + p-Chart (90-Day Medication Persistence Rate)
**Tools:** Python (numpy, matplotlib), SPC, CADTH RWE Framework, ICH E9 R1 Estimands

---

## Business Context

AstraZeneca Canada's cardiovascular, renal, and metabolic (CVRM) portfolio — including Brilinta (ticagrelor) and Farxiga (dapagliflozin) — requires robust real-world evidence to support formulary submissions, CADTH reimbursement reviews, and pCPA negotiations. This project applied SPC to 24 months of CVRM RWE study data spanning cardiology (42.4%), GP/FP (28.4%), endocrinology (18.4%), and nephrology (10.8%) sites to detect enrollment and persistence variation driven by assignable causes rather than common-cause noise.

---

## XmR Analysis: CVRM RWE Study Site Enrollment Rate (X-bar = 84.2%)

The Individual (X) chart tracked the monthly proportion of RWE study sites with on-target enrollment. Control limits: X-bar ± 3σ (σ = MR-bar / 1.128).

**Out-of-Control Events:**

1. **Month 4 — COVID-19 Site Closure (below LCL, 74.2%):** Provincial COVID restrictions closed 34% of participating clinic sites, halting enrollment activities. Enrollment rate fell 10.0pp below X-bar. Response: remote eConsent and telemedicine enrollment protocol deployed within 6 weeks; 28 of 34 closed sites resumed enrollment virtually.

2. **Month 13 — Brilinta THEMIS Expanded ACS Indication (above UCL, 94.4%):** Health Canada approval of Brilinta for stable coronary artery disease patients following the THEMIS trial results triggered a wave of new investigator interest. Site enrollment rate rose 10.2pp above X-bar as 12 new cardiology sites joined the RWE network. Sustained signal confirmed over 4 months.

3. **Month 21 — API Supply Constraint — Site Hold (below LCL, 73.8%):** An active pharmaceutical ingredient (API) supply constraint triggered a Health Canada site hold for one manufacturing lot, requiring temporary enrollment suspension at 18 sites pending PSUR submission. Enrollment rate fell 10.4pp below X-bar; hold lifted within 9 weeks following PSUR acceptance.

---

## p-Chart Analysis: 90-Day Medication Persistence Rate (p-bar = 72.4%, n = 400/month)

The p-chart tracked the proportion of CVRM patients remaining on therapy at 90 days. UCL/LCL: p-bar ± 3√(p-bar(1−p-bar)/n).

**Out-of-Control Events:**

1. **Month 5 — COVID Pharmacy Access Gap (below LCL, 65.2%):** Provincial COVID restrictions reduced pharmacy hours and limited refill access for 38% of community pharmacies in the study network. 90-day persistence fell 7.2pp below LCL. Response: 90-day supply dispensing and mail-order pharmacy partnerships enabled.

2. **Month 14 — My CardioCheck Patient Support Programme Launch (above UCL, 79.8%):** Deployment of the My CardioCheck PSP — including automated refill reminders, nurse case manager check-ins, and copay assistance — drove 90-day persistence 7.4pp above LCL. Sustained improvement maintained for 5 consecutive months.

3. **Month 22 — Biosimilar Ticagrelor Competition (below LCL, 65.4%):** Market entry of a Health Canada-approved biosimilar ticagrelor at 42% lower cost triggered prescriber switching. Persistence fell 7.0pp below LCL as plan sponsors updated preferred formulary tiers. Analysis informed a pCPA reference pricing counter-submission and brand differentiation strategy.

---

## Key Findings & Impact

- RWE enrollment averaged 84.2% — THEMIS expanded indication drove the largest sustainable gain (+10.2pp), confirming the site network expansion strategy.
- My CardioCheck PSP produced a 7.4pp above-UCL persistence signal — translating to approximately 30 additional patients per cohort maintained on therapy at 90 days.
- Biosimilar competition signal was identified 3 months earlier via SPC than traditional quarterly reporting, enabling a proactive formulary strategy response.
- SPC methodology adopted as the standard for all AstraZeneca Canada CVRM RWE site monitoring reports submitted to CADTH.
