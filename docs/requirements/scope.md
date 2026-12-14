# Scope: LoanTrack (Phase 1)

## Objective
Give Griha Home Finance one Salesforce app to track home loans from enquiry to
disbursement for its Pune and Bengaluru branches.

## In scope
| # | Item | Fixes pain point |
|---|---|---|
| S1 | Enquiry capture (website form, walk-in) and routing to the right branch | P1 |
| S2 | Loan applications with automatic eligibility calculation (LTV, EMI, FOIR) | P3 |
| S3 | Automatic document checklist and pending-document reminders | P2 |
| S4 | Credit check with credit score bands | P3 |
| S5 | Approval for loans above ₹75 lakh, with history | P4 |
| S6 | Property legal and technical checks | — |
| S7 | Disbursement tracking, including staged payments | — |
| S8 | Branch-based security (staff see only their own branch's data) | — |
| S9 | Reports and a branch dashboard | P5 |
| S10 | AI assistant for staff (Agentforce) | — |
| S11 | 2 branches: Pune and Bengaluru | — |

## Out of scope (Phase 1)
| # | Item | Reason |
|---|---|---|
| O1 | Actual payments / bank transfers | Handled by the core banking system |
| O2 | Credit bureau (CIBIL) integration | Credit score entered manually for now |
| O3 | Customer portal / mobile app | Applicants deal with staff directly in Phase 1 |
| O4 | Loan repayment / EMI collection after disbursement | Separate loan servicing system |
| O5 | Other branches | Added after Phase 1 succeeds |

## Assumptions
- Credit scores are entered by staff from the CIBIL report.
- All data in the project is made up; no real PAN or Aadhaar numbers.

## Constraints
- Salesforce Developer Edition (limited user licences).
- Configuration only (clicks, not code).
- 6-week timeline.

## Success measures
| # | Measure | Today (as-is) | Target | How it's measured in LoanTrack |
|---|---|---|---|---|
| M1 | Enquiries not followed up | ~20% | 0% | Report: Leads with no activity |
| M2 | Applications reaching credit with missing documents | Common | 0 | Validation rule R5 blocks it |
| M3 | Time from application to sanction | 15–20 days | ≤ 10 days | Report on Stage history dates |
| M4 | Loans above ₹75L sanctioned without Branch Manager approval | Happens | 0 | Approval process R6 |
| M5 | Loans breaking RBI LTV limits | Possible (manual) | 0 | Validation rule R1 |
| M6 | Managers' view of the pipeline | Phone calls | Live dashboard | Branch Performance dashboard |
