# Business Rules: LoanTrack

LTV and tenure limits follow RBI guidelines. Other rules are typical lender policies, simplified for this project.
Each worked example is also a test case for Week 4.

| # | Rule | Where it's built | Stories |
|---|---|---|---|
| R1 | LTV cap: loan ≤ ₹30L → max 90%; ₹30–75L → max 80%; > ₹75L → max 75% | Formula fields + validation rule | US-04, US-05 |
| R2 | Maximum tenure 30 years | Validation rule | US-04 |
| R3 | Credit bands: < 650 Reject; 650–749 Manual Review; 750+ Fast Track | Before-save Flow | US-11 |
| R4 | FOIR (all EMIs incl. new loan ÷ monthly income) ≤ 50% | Formula + validation rule | US-12 |
| R5 | Can't move to Credit Check until all 6 mandatory documents are Verified | Roll-up + validation rule | US-10 |
| R6 | Loans above ₹75L need Branch Manager approval before Sanction | Approval process | US-13 |
| R7 | Total disbursed can never exceed the loan amount | Roll-up + validation rule | US-14 |
| R8 | PAN format ABCDE1234F; store only the last 4 digits of Aadhaar | Validation rules + field-level security | US-08 |
| R9 | Documents pending more than 3 days → reminder task to the Sales Officer | Scheduled Flow path | US-07 |
| R10 | Sales Officers see own applications; Branch Managers see their branch; Credit team sees all in Credit Check | Roles + sharing rules | US-09 |

---

## R1: Loan-to-value (LTV) cap
**Formula:** LTV % = Loan Amount ÷ Property Value × 100

| Loan | Property | LTV | Slab cap | Result |
|---|---|---|---|---|
| ₹25,00,000 | ₹28,00,000 | 89.3% | 90% | ✅ Allowed |
| ₹50,00,000 | ₹60,00,000 | 83.3% | 80% | ❌ Blocked |
| ₹80,00,000 | ₹1,10,00,000 | 72.7% | 75% | ✅ Allowed |

Decisions: exactly ₹30,00,000 is in the 90% slab (Q1). Property Value is required, so LTV can never divide by zero (Q2).

## R2: Maximum tenure
| Tenure | Result |
|---|---|
| 30 years | ✅ Allowed |
| 31 years | ❌ Blocked: "Maximum tenure is 30 years" |

## R3: Credit score bands
| Score | Band | What happens |
|---|---|---|
| 640 | Reject | Stage = Rejected, reason "Low credit score" |
| 700 | Manual Review | Sent to Credit Manager for approval |
| 780 | Fast Track | Continues normally |
| Blank | Manual Review | Decision Q3: no credit history is not an automatic reject |

Valid range 300–900; anything outside is rejected as invalid (Q8).

## R4: FOIR ≤ 50%
**Formula:** FOIR % = (Existing EMIs + New EMI) ÷ Monthly Income × 100

| Income | Existing EMIs | New EMI | FOIR | Result |
|---|---|---|---|---|
| ₹1,00,000 | ₹10,000 | ₹34,713 | 44.71% | ✅ Allowed |
| ₹80,000 | ₹10,000 | ₹34,713 | 55.89% | ❌ Blocked |

Worked question: *can someone earning ₹80,000 with ₹10,000 of EMIs get a ₹40 lakh loan (8.5%, 20 years)?*
No. Max total EMI = 50% × ₹80,000 = ₹40,000, so the new EMI can be at most ₹30,000.
EMI per ₹1 lakh at 8.5% for 20 years = ₹867.83, so the max loan = 30,000 ÷ 867.83 ≈ **₹34.6 lakh**.

## R5: Stage gate
| Documents | Move to Credit Check | Result |
|---|---|---|
| 5 Verified, 1 Pending | Attempted | ❌ Blocked |
| 5 Verified, 1 Rejected | Attempted | ❌ Blocked (Rejected is not Verified, Q9) |
| 6 Verified | Attempted | ✅ Allowed |

## R6: Branch Manager approval
| Loan | Approval needed before Sanction? |
|---|---|
| ₹75,00,000 | No ("above ₹75L" means more than ₹75,00,000) |
| ₹75,00,001 | Yes |
| ₹80,00,000 | Yes |

## R7: Disbursement limit
Loan ₹40,00,000, under-construction property, paid in tranches:

| Tranche | Amount | Total disbursed | Result |
|---|---|---|---|
| 1 | ₹15,00,000 | ₹15,00,000 | ✅ |
| 2 | ₹15,00,000 | ₹30,00,000 | ✅ |
| 3 | ₹10,00,000 | ₹40,00,000 | ✅ (exactly equal is allowed) |
| 4 | ₹1 | ₹40,00,001 | ❌ Blocked |

Decision Q6: Loan Amount is used as the sanctioned amount in Phase 1.

## R8: PAN and Aadhaar
| Field | Value | Result |
|---|---|---|
| PAN | ABCDE1234F | ✅ |
| PAN | abcde1234f | ❌ lowercase |
| PAN | ABCDE1234 | ❌ too short |
| PAN | ABCD@1234F | ❌ special character |
| Aadhaar Last 4 | 5678 | ✅ |
| Aadhaar Last 4 | 567 / 56789 / 56a8 | ❌ must be exactly 4 digits |

Only Operations can see Aadhaar Last 4.

## R9: Document reminder
Application enters Documents Pending on Mon 4 Jan. If any mandatory document is still not Verified on Thu 7 Jan (3 calendar days later, Q5), a task is created for the Sales Officer. If all are Verified before then, no task.

## R10: Access
| User | Own records | Same branch, other user | Other branch | In Credit Check (any branch) |
|---|---|---|---|---|
| Sales Officer (Pune) | ✅ Edit | ❌ | ❌ | ❌ unless own |
| Branch Manager (Pune) | ✅ | ✅ | ❌ | Pune only |
| Credit Manager | — | — | — | ✅ Read/Edit |
| Operations Officer | ✅ Read all | ✅ | ✅ | ✅ |


## EMI check

EMI = P × r × (1+r)^n ÷ ((1+r)^n − 1), where r = annual rate ÷ 12 ÷ 100 and n = tenure in months.
Fill in the last two columns with your own Excel and online-calculator results.

| # | Loan | Rate | Tenure | Excel formula | Expected EMI | Excel result | Online calculator |
|---|---|---|---|---|---|---|---|
| 1 | ₹40,00,000 | 8.5% | 20 years | `=PMT(8.5%/12, 240, -4000000)` | ₹34,713 |  |  |
| 2 | ₹25,00,000 | 9.0% | 15 years | `=PMT(9%/12, 180, -2500000)` | ₹25,357 |  |  |
| 3 | ₹60,00,000 | 8.75% | 30 years | `=PMT(8.75%/12, 360, -6000000)` | ₹47,202 |  |  |
