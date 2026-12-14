# Data Model (ERD): LoanTrack

Solid lines (`--`) are **master-detail**; dashed lines (`..`) are **lookups**.
Field details are in the [data dictionary](../requirements/data-dictionary.md).

```mermaid
erDiagram
  LEAD |o..o| CONTACT : "converts to (no Opportunity)"
  ACCOUNT ||--o{ CONTACT : "has"
  CONTACT ||..o{ LOAN_APPLICATION : "applies (lookup)"
  PROPERTY ||..o{ LOAN_APPLICATION : "secures (lookup)"
  LOAN_APPLICATION ||--|{ LOAN_DOCUMENT : "master-detail"
  LOAN_APPLICATION ||--o{ DISBURSEMENT : "master-detail"

  LEAD {
    text Name
    text City
    currency Loan_Amount_Needed
    picklist Lead_Source
    picklist Preferred_Branch
  }
  ACCOUNT {
    text Name
  }
  CONTACT {
    text Name
    currency Monthly_Income
  }
  LOAN_APPLICATION {
    autonumber Name "LA-0001"
    lookup Applicant FK
    lookup Property FK
    currency Loan_Amount
    picklist Stage
    picklist Branch
    formula LTV_EMI_FOIR
    rollup Pending_Mandatory_Docs
    rollup Total_Disbursed
  }
  PROPERTY {
    text Name
    currency Property_Value
    picklist Legal_Status
    picklist Technical_Status
  }
  LOAN_DOCUMENT {
    masterdetail Loan_Application FK
    picklist Document_Type
    picklist Status
    checkbox Mandatory
  }
  DISBURSEMENT {
    masterdetail Loan_Application FK
    number Instalment_Number
    currency Amount
    date Disbursement_Date
  }
```

## Relationship decisions

| Relationship | Type | Why |
|---|---|---|
| Lead → Account + Contact | Lead conversion | The enquiry becomes the applicant. **No Opportunity is created:** Loan Application is the deal record (see below). |
| Account → Contact | Standard | Salesforce default. |
| Contact → Loan Application | Lookup | An applicant exists on their own and can apply again after a rejection. |
| Property → Loan Application | Lookup | A property exists on its own (it has its own legal and technical status) and can be reused by a new application. |
| Loan Application → Loan Document | Master-detail | A document belongs to exactly one application, is deleted with it, and inherits its sharing. Needed for the **Pending Mandatory Docs** roll-up (R5). |
| Loan Application → Disbursement | Master-detail | A payout belongs to exactly one application. Needed for the **Total Disbursed** roll-up (R7). |

## Why not Opportunity?
Opportunity is built for sales deals (amount, close date, probability, sales stages). A home loan needs its own fields
(property, tenure, income, credit score, LTV, EMI, FOIR), its own stages and rules (R3, R5, R6), and master-detail
children with roll-ups. Using both would store amount and stage twice. Credit and Operations users on Salesforce
Platform licences also can't access Opportunities, but they can use custom objects.

**Lookup or master-detail, the rule of thumb:** use master-detail when the child can't exist without the parent and
you need roll-ups or inherited sharing; use a lookup when both records have a life of their own.
