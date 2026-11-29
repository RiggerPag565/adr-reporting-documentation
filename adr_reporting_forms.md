# Harmonized Clinical Trial ICSR / SUSAR Report Form

> ⚠️ **SIMULATED CASE FOR TRAINING.** This is not a real report and contains no real patient data. All names, products, protocol numbers, batch numbers, contacts and dates are fictional. The layout is a harmonized training format modelled on CIOMS I, ICH E2A / E2B(R3) and the WHO-UMC/VigiFlow data elements. It is **not** an official FDA Philippines form.

**Case Processor / Author:** Samuel Enrique C. Patoc, VirtualWorks Pharmacovigilance Internship
**Full narrative:** see [`patient_cases.md`](patient_cases.md)

---

## A. Administrative & Regulatory Classification

| Field | Entry |
| :--- | :--- |
| Worldwide unique case ID / sponsor control no. | `PH-BIOVAN-VWX301-0007` |
| Country of occurrence | Philippines (PH) |
| Report type | `[x]` Initial  `[ ]` Follow-up |
| Report source | `[x]` Clinical trial  `[x]` Health professional  `[ ]` Spontaneous  `[ ]` Literature |
| Protocol / study type | `VWX-2026-301` / Phase III, randomized, double-blind, placebo-controlled |
| Regulatory classification | **SUSAR**, life-threatening (7-calendar-day expedited report; follow-up within 8 additional days per ICH E2A) |
| Event flagged as AESI (protocol)? | Yes (ketoacidosis) |
| Date investigator became aware | 04-Nov-2026 |
| **Date sponsor received minimum information (Day 0)** | **05-Nov-2026** |
| Date of initial report | 09-Nov-2026 (Day 4) |
| Initial report due | 12-Nov-2026 (Day 7) |
| Follow-up information due | 20-Nov-2026 (7 + 8 days) |
| Submitted to | FDA Philippines and the reviewing Research Ethics Committee (confirm current local requirements) |

## B. Subject Information

| Field | Entry |
| :--- | :--- |
| Initials / subject ID | `A.B.C.` / `PH-MNL-014` |
| Age at onset / age group | 47 years / adult (18–64). Date of birth deliberately omitted. |
| Sex | `[ ]` Male  `[x]` Female |
| Weight / height / BMI | 58 kg / 155 cm / 24.1 kg/m² |
| Pregnancy / lactation | Not pregnant (urine hCG negative at screening and randomization). Not lactating. |
| Site | Tertiary hospital trial site, Manila, Metro Manila (site no. 014) |

## C. Adverse Event Information

| Field | Entry |
| :--- | :--- |
| Event onset | 03-Nov-2026 (first symptoms: vomiting and abdominal pain), Study Day 15 |
| Date of diagnosis | 04-Nov-2026 (Study Day 16) |
| Resolution | 06-Nov-2026 (biochemical). Discharged 08-Nov-2026. |
| Time to onset | 14 days after first dose (first dose 20-Oct-2026; onset 03-Nov-2026) |
| Verbatim term | "Euglycemic diabetic ketoacidosis with nausea, vomiting, abdominal pain and Kussmaul respirations" |
| **MedDRA coding** | *Version: use the version licensed by your organization* |
| Primary event (PT) | Euglycaemic diabetic ketoacidosis. SOC: Metabolism and nutrition disorders. |
| Associated events (PT) | Dehydration; Acute kidney injury; Gastroenteritis (non-serious, unrelated, precipitant) |
| Severity | Grade 4, life-threatening (per protocol AE grading scale) |

**Seriousness criteria**

- `[ ]` Death
- `[x]` **Life-threatening** (pH 7.14, HCO₃⁻ 9 mEq/L, hypotension, GCS 14, ICU care)
- `[x]` **Hospitalization**: 04-Nov to 08-Nov-2026
- `[ ]` Persistent or significant disability / incapacity
- `[ ]` Congenital anomaly / birth defect
- `[ ]` Other medically important condition

**Treatment of the event**
- Study drug permanently discontinued, emergency unblinding by the PI
- PNSS and D5 0.9% NaCl, IV regular insulin infusion (0.1 U/kg/hr), IV KCl, IV ondansetron
- Metformin and gliclazide held

**Outcome:** `[x]` Recovered / resolved  `[ ]` Recovering  `[ ]` Not recovered  `[ ]` Recovered with sequelae  `[ ]` Fatal  `[ ]` Unknown

## D. Suspect Investigational Product

| Field | Entry |
| :--- | :--- |
| Product | `VWX-301` (investigational dual SGLT1/SGLT2 inhibitor) |
| Blinding | `[ ]` Blinded  `[x]` **Unblinded** by PI on 04-Nov-2026: active VWX-301 confirmed |
| Sponsor / protocol | BioVanguard Therapeutics / `VWX-2026-301` |
| Batch / lot / expiry | `CT-VX26-09` / 12/2027 |
| Dose / form / route / frequency | 25 mg tablet, oral, once daily before breakfast |
| Dose on day of onset | 25 mg (last dose 03-Nov-2026, about 07:00) |
| Indication | Type 2 diabetes mellitus |
| Therapy dates | Start 20-Oct-2026. Last dose 03-Nov-2026. Duration 15 days (15 doses). |
| Action taken | `[x]` Drug withdrawn (permanently discontinued 04-Nov-2026) |
| Dechallenge | `[x]` **Positive** (resolved after withdrawal; confounded by treatment) |
| Rechallenge | `[x]` Not done / not applicable |
| Expectedness (IB v3.0) | `[x]` **Unexpected** (see below) |

**Expectedness rationale:** The Reference Safety Information in IB v3.0 lists only "blood ketone body increased" (asymptomatic, non-serious). Ketoacidosis appears in the IB only as an important potential class risk, not in the RSI. Per ICH E2A, an event that is more specific or more severe than the listed term is unexpected.

## E. Concomitant Medications, Tests & History

**Concomitant drugs** (excluding drugs used to treat the event)

| Drug | Dose / route | Dates | Notes |
| :--- | :--- | :--- | :--- |
| Metformin XR | 1000 mg PO OD (evening) | Since 10-Jan-2025 | Held 04-Nov to 08-Nov, resumed at discharge |
| Gliclazide MR | 60 mg PO OD (breakfast) | 2024 to present | Held 04-Nov to 08-Nov, resumed at discharge |
| Atorvastatin | 20 mg PO OD (bedtime) | 2024 to present | Continued |
| Oral rehydration salts | PO, as needed | 02-Nov to 03-Nov-2026 | Self-medication for gastroenteritis |

An OTC antacid taken on 03-Nov for abdominal pain is not listed above because it was used for a symptom of the event.

**Relevant tests**

| Date | Result |
| :--- | :--- |
| Screening, 06-Oct-2026 | HbA1c 8.6%; fasting C-peptide 1.6 ng/mL; anti-GAD65 negative; creatinine 0.8 mg/dL (eGFR 88) |
| 04-Nov-2026 | Plasma glucose 158 mg/dL; ABG pH 7.14, pCO₂ 27 mmHg, HCO₃⁻ 9 mEq/L; Na 136, K 4.8, Cl 103 mEq/L; **anion gap 24 mEq/L**; β-hydroxybutyrate 5.8 mmol/L; lactate 1.9 mmol/L; BUN 31, creatinine 1.2 mg/dL; urine ketones 4+, glucose 3+; lipase 41 U/L; serum ethanol not detected; WBC 12.9 × 10⁹/L; ECG sinus tachycardia; troponin negative |
| 04-Nov-2026 | Blood and urine cultures: no growth at 48 h; **final results pending** |
| 06-Nov-2026 | pH 7.38; HCO₃⁻ 21 mEq/L; anion gap 11 mEq/L; β-hydroxybutyrate 0.4 mmol/L; creatinine 0.9 mg/dL |
| 08-Nov-2026 | Creatinine 0.8 mg/dL |

**Medical history:** T2DM for 5 years (never on insulin, no prior DKA); dyslipidemia; non-smoker; no alcohol or herbal supplement use; no known drug allergies.

**Contributing / confounding factors:** acute gastroenteritis (onset 02-Nov-2026) with 1–2 days of poor oral intake and volume depletion (probable precipitant); concomitant metformin and gliclazide (unlikely contributors, lactate normal).

## F. Narrative, Causality & Reporter Details

**Case narrative (summary):**
A 47-year-old Filipino woman with T2DM on stable metformin XR, gliclazide MR and atorvastatin was randomized into Phase III Protocol `VWX-2026-301` and started blinded study drug on 20-Oct-2026. On 02-Nov (Day 14) she developed loose stools and poor oral intake and continued the study drug. On 03-Nov (Day 15) she took the last dose and developed vomiting and abdominal pain, followed by deep rapid breathing and drowsiness. She presented to the site hospital ED on 04-Nov at 02:10 with hypotension and Kussmaul respirations. Plasma glucose was 158 mg/dL, with pH 7.14, HCO₃⁻ 9 mEq/L, anion gap 24 mEq/L and β-hydroxybutyrate 5.8 mmol/L. Lactate was normal. Creatinine was 1.2 mg/dL (baseline 0.8). Euglycemic DKA was diagnosed. Study drug was permanently discontinued and the PI performed emergency unblinding (active VWX-301 25 mg). She was treated in the ICU with PNSS, dextrose-containing fluid, IV regular insulin infusion and potassium. The ketoacidosis resolved on 06-Nov and she was discharged recovered on 08-Nov-2026.

**Causality**

| Assessor | Assessment |
| :--- | :--- |
| Principal Investigator | Related (reasonable possibility) |
| Sponsor | Related |
| WHO-UMC | Probable / Likely |
| Naranjo | +7 (Probable). Question 5 scored "No alternative cause"; if scored "Yes" the total is +4 (Possible). |

**Reporter (primary source)**

| Field | Entry |
| :--- | :--- |
| Name / qualification | Dr. Maria L. Dela Cruz, MD, FPCP, FPSEDM (fictional). Principal Investigator, endocrinologist. `[x]` Physician |
| Facility | Tertiary hospital trial site, Manila (fictional) |
| Contact | `pi.site014@example.com` |

**Case processor (sponsor safety / CRO)**

| Field | Entry |
| :--- | :--- |
| Name / role | Samuel Enrique C. Patoc, Pharmacovigilance Intern (case processing, under supervision) |
| Organization | VirtualWorks (training exercise) |
| Contact | `pv-intern@example.com` |
| Date | 09-Nov-2026 |

**Sponsor:** BioVanguard Therapeutics, Global Drug Safety (`drugsafety@example.com`)

---

## Minimum Criteria for a Valid Expedited Report

| Element | Entry | Met |
| :--- | :--- | :--: |
| 1. Identifiable patient | `A.B.C.`, `PH-MNL-014`, 47 F, 58 kg | `[x]` |
| 2. Identifiable reporter | Dr. M. L. Dela Cruz (PI) | `[x]` |
| 3. Suspect product | VWX-301 25 mg PO OD (unblinded) | `[x]` |
| 4. Adverse event | Euglycaemic diabetic ketoacidosis | `[x]` |
| 5. Seriousness | Life-threatening; hospitalization | `[x]` |
| 6. Causality | Related (investigator and sponsor) | `[x]` |
| 7. Expectedness | Unexpected vs. IB v3.0 RSI | `[x]` |
| 8. Timeline | Initial report on Day 4 of 7 | `[x]` |

## Pending Follow-up Items

- Final blood and urine culture results
- Hospital discharge summary
- Outcome of the 30-day safety follow-up (about 03-Dec-2026)
- Sponsor decision on IB/RSI update, Dear Investigator letter and protocol amendment
