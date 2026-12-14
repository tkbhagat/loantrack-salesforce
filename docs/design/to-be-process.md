# To-Be Process Map: LoanTrack

How a home loan flows once LoanTrack is live. Each lane is a user; the **LoanTrack (automatic)** lane shows
steps Salesforce does by itself. Every automatic step replaces manual work from the as-is process
([as-is-process.md](../requirements/as-is-process.md)).

```mermaid
flowchart LR
  subgraph SO["Sales Officer"]
    direction TB
    A2["2. Qualify and convert lead"]
    A3["3. Run eligibility calculator"]
    A5["5. Collect and verify documents"]
  end
  subgraph SYS["LoanTrack (automatic)"]
    direction TB
    S1["1. Enquiry captured<br/>web-to-lead, branch queue, duplicate check"]
    S4["4. Application set up<br/>6 documents created, EMI/LTV/FOIR calculated"]
    S4b["Reminder task after 3 days<br/>if documents still pending (R9)"]
    S6["6. Stage gate check<br/>R5 all docs verified, R4 FOIR ≤ 50%"]
    S7["7. Credit band set (R3)<br/>below 650 = auto reject"]
    S10["10. Sanction recorded<br/>stage updated, sanction email sent"]
    S13["13. Payout limit (R7)<br/>and live branch dashboard"]
  end
  subgraph CM["Credit Manager"]
    direction TB
    C8["8. Credit review<br/>Manual Review band 650–749"]
  end
  subgraph BM["Branch Manager"]
    direction TB
    B9["9. Approve loans above ₹75L (R6)"]
  end
  subgraph OPS["Operations Officer"]
    direction TB
    O11["11. Legal and technical check"]
    O12["12. Record disbursements"]
  end

  S1 --> A2 --> A3 --> S4 --> A5 --> S6 --> S7 --> C8 --> B9 --> S10 --> O11 --> O12 --> S13
  S4 -.-> S4b -.-> A5
```

## Steps

| # | Step | Who | Automated? | Fixes pain point | Rule |
|---|---|---|---|---|---|
| 1 | Enquiry captured from website form, routed to branch queue, duplicates flagged | LoanTrack | ✅ | P1 | — |
| 2 | Qualify enquiry and convert to Account + Contact (no Opportunity) | Sales Officer | | P1 | — |
| 3 | Run the eligibility calculator, create the Loan Application | Sales Officer | | P3 | R4 |
| 4 | 6 Loan Documents created; EMI, LTV, FOIR calculated; LTV and tenure checked | LoanTrack | ✅ | P2, P3 | R1, R2 |
| 5 | Collect and verify documents; reminder task if still pending after 3 days | Sales Officer + LoanTrack | Partly | P2 | R9 |
| 6 | Move to Credit Check only if all documents Verified and FOIR ≤ 50% | LoanTrack | ✅ | P2, P3 | R4, R5 |
| 7 | Credit band set from credit score; below 650 rejected automatically | LoanTrack | ✅ | P3 | R3 |
| 8 | Review Manual Review band (650–749) and approve or reject | Credit Manager | | P4 | R3 |
| 9 | Approve loans above ₹75 lakh before sanction | Branch Manager | | P4 | R6 |
| 10 | Stage set to Sanctioned, sanction email sent | LoanTrack | ✅ | P4 | — |
| 11 | Legal (ownership) and technical (valuation) checks on the property | Operations Officer | | — | — |
| 12 | Record each disbursement (full or in tranches) | Operations Officer | | — | R7 |
| 13 | Block payouts above the loan amount; dashboard shows the live pipeline | LoanTrack | ✅ | P5 | R7 |

## QA note
Every automatic step can fail silently (for example, a Flow that doesn't fire), so steps 1, 4, 5, 6, 7, 10 and 13
are high-value test targets in Week 4.
