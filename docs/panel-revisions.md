# Panel revisions (final defense, Oct 20–23, 2026)

The panel's revision list for `2026IT005` and what was done for each item. The Revision
Compliance Form (RCF) with screenshots was signed by the panel in December 2026 for both
the manuscript and the system.

- **S** items are system revisions. The PR column shows where each one was built.
- **M** items are manuscript revisions. They were made in the manuscript, not in this repo.

## System (S1–S8)

| Item | What the panel asked | What was done | PR |
| --- | --- | --- | --- |
| S1 | Scenario-based demonstration: labeled test accounts per persona (Calamba vs. non-Calamba, clear vs. flagged document, passing vs. failing grades, complete vs. incomplete), an account the panel can explore, and "qualified as a student" instead of "pasado" | Scenario test cases run on the deployed site with one account per persona. Non-Calamba and failing-grade applicants are refused at sign-up, before an account exists. Idle sign-out now warns 2 minutes ahead. "Qualified as a Student" used everywhere | #54, #55, #59 |
| S2 | Define the qualification rules; resolve the OCR vs. staff redundancy; show OCR accuracy; fix the residency logic; check the 2x2 photo; state the grade standard | Rule-based screening with each rule shown per applicant (rules checklist). The system filters, staff decide: only a staff Confirm makes a document "Verified by staff", with "Confirm all that passed". OCR accuracy test on 275 images. Residency only from the Voter's ID showing the City of Calamba (own or parent's/guardian's). White-background photo check on upload. No grade below 75 for First Year; GWA 2.25, 26 units, no failing grade for transferees | #46, #51, #54, #55, #59 |
| S3 | Key information in the first screen; a bold Calamba-only notice and an eligibility check before sign-up; ID upload first; the medical exam in the six-step guide | "Who can apply" and the Apply Now / Check if I'm eligible buttons in the first screen. "No, I do not live in Calamba City" ends sign-up. Sign-up starts with the Voter's ID and pre-fills the address. Six steps end with Result & Medical | #51, #52, #56, #59 |
| S4 | No permanent account just to apply (guest account with a reference number); temporary data kept apart; screen eligibility before long forms; a retention plan; forced first login after the code; the contact number's purpose | Temporary applicant account only after eligibility passes, with a reference number (REF-000046). Archive at cycle end, zip download, then removal of non-accepted applicants' data. Personal, Family & Financial and Health stay locked until the grades pass. After the sign-up code the applicant must sign in with a second emailed code. Contact number is for calls only (no SMS) | #55, #57, #58, #59 |
| S5 | Normalize the application table, remove system-generated fields, match the ERD to the DFD | Done in the manuscript (normalized ERD and DFD). The live database was not restructured; listed as a recommendation in the README | Manuscript only |
| S6 | Year ranges and computed age; contact number format; ID-based auto-fill | Age 15–65 computed from the date of birth; completion years in order, 1950 to next year; a parent at least 12 years older. Contact numbers: 11 digits starting with 09. Address and precinct from the Voter's ID; name, birth details and parents from the birth certificate | #54, #59 |
| S7 | CSV import/export for exam scores; state that the exam is face-to-face; allowance monitoring in scope | Score sheet download, CSV upload with a preview before saving. "Entrance exam taken onsite" on the homepage and Applicant Results. Allowance posting through the Registrar role (records only, no money handled) | #26, #54, #59 |
| S8 | Roles by function; the System Admin should not handle applicants; applicant slots vs. the 100 per batch; consistent result statuses with definitions | System Admin, Guidance Head, Guidance Staff, Registrar, each with a one-line duty. The System Admin can't open applicant tabs (the server refuses them). Total applicant slots for the whole cycle, separate from the 100-per-batch exam size. One set of status names with a "What do these statuses mean?" legend | #53, #54, #59 |

## Manuscript (M1–M5)

| Item | What the panel asked | What was done |
| --- | --- | --- |
| M1 | Consistent terms (applicant, student, scholar); a formal CCC source; the as-is and to-be process | Terms defined in Chapter 1; CCC Scholar Guidelines attached as Appendix J; as-is and to-be process in the Background. The title was not changed (a title change is a separate process with the dean) |
| M2 | Support or reword Objective 2 ("automated" matching) | Reworded to "rule-based eligibility screening with OCR-assisted document checking, confirmed by staff"; Chapters 1, 4 and 5 explain why staff still confirm |
| M3 | Add the corrected role hierarchy | Role table (role, function, can do, cannot do) in Chapter 3 |
| M4 | Detail the security checks; describe manual testing on the deployed site; scenario-based test cases; revisit UAT | Security checks listed with test IDs (Table 5.1); manual testing on iskolusyon.dev and Vercel previews, no emulator; scenario test cases and OCR accuracy results added; UAT noted as done on the earlier flow |
| M5 | Scope and limitations: face-to-face exam, no SMS, two-way messaging as future work; consistent population figures | Stated in Chapter 1 and Chapter 5; population figures read 1,500 to 3,000 applicants a year, about 1,000 or fewer registrants, 8,000 to 9,000 students |
