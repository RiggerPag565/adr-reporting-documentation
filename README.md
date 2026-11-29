# Task 2: ADR Reporting & Documentation

**Intern:** Samuel Enrique C. Patoc  
**Program:** VirtualWorks Pharmacovigilance Internship  

## Overview
This repository contains my original submission for **Task 2: ADR Reporting & Documentation**. It simulates real-world pharmacovigilance case processing and standardized **Suspected Adverse Drug Reaction (ADR) Form** completion—aligning with **Philippine FDA (DOH Administrative Order No. 2011-0009)** reporting standards, **WHO VigiFlow** minimum data requirements, and medication safety principles from Wachter and Gupta's *Understanding Patient Safety* (3rd ed.).

## Repository Structure
* [`README.md`](README.md) – Project overview, standardized ADR reporting methodology, data privacy rules, and academic references.
* [`patient_cases.md`](patient_cases.md)  – Three anonymized, valid ADR clinical scenarios (occurring at normal doses during normal clinical use) containing complete product, timeline, laboratory, and medical history details.
* [`adr_reporting_forms.md`](adr_reporting_forms.md) – Completed, structured Suspected ADR Reporting Forms for each scenario, including dechallenge/rechallenge evaluation, seriousness grading, causality assessment, and VigiFlow minimum dataset verification.

## Key Documentation & Pharmacovigilance Principles Applied
1. **Strict Valid ADR Selection:** All documented cases represent true causal ADRs occurring at standard therapeutic or prophylactic doses during normal clinical use—distinguishing confirmed ADRs from unverified adverse events.
2. **Accurate Timeline Separation:** Explicitly distinguishes **Suspected Medication Therapy Dates** (start and stop dates of drug administration) from **Reaction Dates** (date of symptom onset and date of recovery)—a critical quality-control check in pharmacovigilance data entry.
3. **Concomitant vs. Rescue Medication Filtering:** Lists baseline co-administered medications and supplements under *Concomitant Medical Products*, while strictly **excluding drugs used to treat the acute reaction** (e.g., antihistamines, corticosteroids) in accordance with standard ADR form rules.
4. **Seriousness & Outcome Grading:** Applies international ICH E2A / FDA seriousness criteria (distinguishing *Not Serious* outpatient reactions from *Serious Adverse Events* requiring hospitalization or intervention to prevent permanent impairment) alongside Wachter & Gupta's *Understanding Patient Safety* framework.
5. **Confidentiality & Non-Liability:** Protects patient identity using initials only (`M.C.D.`, `R.P.T.`, `J.R.P.`). In accordance with pharmacovigilance governance, submission of a suspected ADR report does not constitute an admission of medical error or legal liability by the reporter, healthcare facility, or manufacturer.

## References
1. Department of Health (Philippines). *Administrative Order No. 2011-0009: National Policy and Program on Pharmacovigilance*. Manila: DOH; 2011.
2. Food and Drug Administration (FDA) Philippines. *Guidelines on Pharmacovigilance and Suspected Adverse Drug Reaction (ADR) Reporting*. Muntinlupa City: Center for Drug Regulation and Research.
3. World Health Organization – Uppsala Monitoring Centre (WHO-UMC). *The Use of the WHO-UMC System for Standardised Case Causality Assessment* & *VigiFlow Reporting Standards*.
4. Wachter RM, Gupta K. *Understanding Patient Safety*. 3rd ed. New York, NY: McGraw-Hill Education; 2018. (Chapter 1: Nonpreventable vs. Preventable Adverse Events & Harm Classification).
5. Naranjo CA, Busto U, Sellers EM, et al. A method for estimating the probability of adverse drug reactions. *Clin Pharmacol Ther*. 1981;30(2):239–245.
