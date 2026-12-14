# QA Requirements Review: Day 1

Static review of business rules R1–R10 before the build (shift-left testing).

## Calculations verified by hand

Example: loan ₹40,00,000 · property ₹50,00,000 · 8.5% · 20 years · income ₹1,00,000 · existing EMIs ₹10,000

| Check | Working | Result | Limit | Outcome |
|---|---|---|---|---|
| LTV | 40,00,000 ÷ 50,00,000 × 100 | 80% | 80% (₹30–75L slab) | Allowed (exactly on the boundary) |
| EMI | P × r × (1+r)^n ÷ ((1+r)^n − 1), r = 0.0070833, n = 240 | ₹34,713 | — | Matches Excel `=PMT(8.5%/12, 240, -4000000)` |
| FOIR | (10,000 + 34,713) ÷ 1,00,000 × 100 | 44.71% | 50% | Allowed |

Most EMI this applicant can have in total: 50% × ₹1,00,000 = ₹50,000, so the new loan's EMI can be at most ₹40,000.

## Questions and assumptions

| # | Rule | Question | Assumption | Why it matters for testing |
|---|---|---|---|---|
| Q1 | R1 LTV | Is a loan of exactly ₹30,00,000 in the 90% or 80% slab? | 90% slab ("up to" = ≤ ₹30L) | Decides the expected result of TC-LTV-03 |
| Q2 | R1 LTV | What if Property Value is blank or 0? | Application can't be saved until Property Value is entered | Prevents divide-by-zero; a negative test case |
| Q3 | R3 Credit | What about a borrower with no credit history (no score)? | Goes to Manual Review, not Reject | A case the rule doesn't cover; needs its own test |
| Q4 | R8 PAN | PAN is validated, but no PAN field is in the Day 8 field list. Where is it stored? | Add a PAN field to Loan Application | A gap found before build; avoids a failing test later |
| Q5 | R9 Reminder | "More than 3 days": calendar or working days? | Calendar days | Decides when the reminder task should appear |
| Q6 | R7 Disbursement | The rule says "sanctioned amount", but there's no Sanctioned Amount field | Use Loan Amount as the sanctioned amount for Phase 1 | Decides the limit in disbursement tests |
| Q7 | R10 Access | Only a Pune Branch Manager persona exists | Bengaluru Branch Manager access tested by role design only | Known gap in access testing |
| Q8 | R3 Credit | Is a credit score outside 300–900 (e.g. 50 or 1000) accepted? | Rejected as invalid | Extra negative tests |
| Q9 | R5 Stage gate | Does a document with status Rejected block Credit Check? | Yes: it is "not Verified" | Expected result of US-10 AC3 |
| Q10 | R4 FOIR | FOIR is checked only "when moving to Credit Check". What if income is edited later? | Out of scope for Phase 1; noted as a risk | Possible defect after credit check |
| Q11 | Stages | No rule guards Sanctioned → Legal and technical check (found while drawing the stage diagram, Day 5) | Allowed once the sanction letter is issued; no system check in Phase 1 | Test that the move works; log as a risk |
| Q12 | R10 Access | No Bengaluru Branch Manager user, but the role exists (Day 6 security matrix) | Role created; user added only if a licence is free | Same gap as Q7; access for that role can't be tested by login |

## Risk ranking

| Risk level | Area | Why |
|---|---|---|
| **High** | LTV, FOIR, approvals (R1, R4, R6) | Regulatory (RBI) and money risk |
| **High** | Disbursement limit (R7) | Paying out too much is a direct financial loss |
| **High** | Access by branch, Aadhaar privacy (R8, R10) | Data privacy and breach risk |
| **Medium** | Stage gate, documents Flow, credit bands (R3, R5) | Process errors, delays |
| **Low** | Reminders, list views, layouts (R9) | Inconvenient, not harmful |

## Initial test ideas
- Boundary: LTV at ₹30,00,000 / ₹30,00,001 / ₹75,00,000 / ₹75,00,001
- Boundary: credit score 649 / 650 / 749 / 750; tenure 30 / 31; FOIR 50.00% / 50.01%
- Negative: property value 0, PAN in lowercase, credit score blank, Aadhaar with letters
