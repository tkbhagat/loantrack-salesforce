# Stage Transition Diagram: LoanTrack

Allowed moves between Loan Application stages. **If there is no arrow, the move is blocked.**
Labels show the rule that must pass. This diagram is the basis for state transition tests (Week 4, Day 20).

```mermaid
stateDiagram-v2
  state "Eligibility check" as Eligibility
  state "Documents pending" as Documents
  state "Credit check" as Credit
  state "Legal and technical check" as Legal

  [*] --> Enquiry
  Enquiry --> Eligibility : Lead converted
  Eligibility --> Documents : R1 LTV + R2 tenure pass
  Documents --> Credit : R5 all docs verified + R4 FOIR ≤ 50%
  Credit --> Sanctioned : R3 band OK + R6 approval if > ₹75L
  Sanctioned --> Legal : Sanction letter issued
  Legal --> Disbursement : Legal clear + technical approved
  Disbursement --> [*]

  Eligibility --> Rejected
  Documents --> Rejected
  Credit --> Rejected
  Legal --> Rejected

  Enquiry --> Withdrawn
  Eligibility --> Withdrawn
  Documents --> Withdrawn
  Credit --> Withdrawn
  Sanctioned --> Withdrawn
  Legal --> Withdrawn

  Rejected --> [*]
  Withdrawn --> [*]
```

## Allowed moves (test: should pass when the rule is met, fail when it isn't)

| # | From | To | Guard |
|---|---|---|---|
| T1 | Enquiry | Eligibility check | Lead converted |
| T2 | Eligibility check | Documents pending | R1 LTV within cap, R2 tenure ≤ 30 |
| T3 | Documents pending | Credit check | R5 all 6 mandatory documents Verified, R4 FOIR ≤ 50% |
| T4 | Credit check | Sanctioned | R3 band Fast Track, or Manual Review approved by Credit Manager; R6 Branch Manager approval if loan > ₹75L |
| T5 | Sanctioned | Legal and technical check | Sanction letter issued (no rule yet, see Q11) |
| T6 | Legal and technical check | Disbursement | Legal Status = Clear, Technical Status = Approved |
| T7–T10 | Eligibility / Documents / Credit / Legal | Rejected | A rule fails (e.g. R3 score < 650 is automatic); Rejection Reason required |
| T11–T16 | Any stage before Disbursement | Withdrawn | Customer exits |

## Blocked moves (test: should be rejected with an error)

| # | Attempted move | Why it's blocked |
|---|---|---|
| X1 | Enquiry → Sanctioned | Skips eligibility, documents and credit |
| X2 | Documents pending → Sanctioned | Skips credit check |
| X3 | Documents pending → Credit check with a document Pending or Rejected | R5 stage gate |
| X4 | Credit check → Sanctioned for a ₹80L loan without approval | R6 |
| X5 | Sanctioned → Disbursement | Skips legal and technical check |
| X6 | Disbursement → Withdrawn | Money already paid; that's a loan closure (out of scope) |
| X7 | Rejected → any stage | Rejected is final; the customer must reapply |

## Design decisions
- Rejected is possible from Eligibility, Documents, Credit, and Legal and technical check (a legal issue can stop a sanctioned loan).
- Withdrawn is possible at any stage before Disbursement.
- Rejected and Withdrawn are final.
