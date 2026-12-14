# Data Dictionary: LoanTrack

Currency: INR. Percent fields are stored as decimals in formulas (8.5% = 0.085).
Fields marked **Calc** are read-only and calculated by Salesforce.

## Objects and relationships

| Object | API name | Relationship | Why |
|---|---|---|---|
| Lead (standard) | Lead | — | The enquiry |
| Account / Contact (standard) | Account, Contact | Created when a Lead converts | The applicant |
| Loan Application | Loan_Application__c | Lookup → Contact, Lookup → Property, Lookup → User | Main object |
| Property | Property__c | Looked up from Loan Application | Exists on its own; can be reused, e.g. after a rejection |
| Loan Document | Loan_Document__c | Master-Detail → Loan Application | Belongs to one application; needed for the Pending Docs roll-up |
| Disbursement | Disbursement__c | Master-Detail → Loan Application | Belongs to one application; needed for the Total Disbursed roll-up |
| Opportunity (standard) | — | **Not used** | Lead conversion creates Account + Contact only; Loan Application is the deal record |

---

## Lead (standard object)

| Label | API name | Type | Required | Values / notes | Rule |
|---|---|---|---|---|---|
| First Name / Last Name | (standard) | Text | Last Name: Yes | | |
| Company | (standard) | Text | Yes (Salesforce requires it) | Fill with "Individual" for home loan enquiries | |
| Mobile | (standard) | Phone | Yes | Duplicate rule matches on this | US-02 |
| Email | (standard) | Email | No | Duplicate rule matches on this | US-02 |
| City | (standard, Address) | Text | Yes | Drives the assignment rule | US-01 |
| Lead Source | (standard) | Picklist | Yes | Website, Branch Walk-in, Property Portal, Referral, Builder Tie-up | |
| Loan Amount Needed | Loan_Amount_Needed__c | Currency(16,0) | No | | |
| Monthly Income | Monthly_Income__c | Currency(16,0) | No | Maps to Contact on conversion | US-03 |
| Preferred Branch | Preferred_Branch__c | Picklist | No | Pune, Bengaluru; maps to Contact | |

## Contact (standard object): fields added for conversion

| Label | API name | Type | Required | Notes |
|---|---|---|---|---|
| Monthly Income | Monthly_Income__c | Currency(16,0) | No | Mapped from Lead |
| Preferred Branch | Preferred_Branch__c | Picklist | No | Mapped from Lead |

---

## Loan Application (Loan_Application__c)

| Label | API name | Type | Required | Values / notes | Rule |
|---|---|---|---|---|---|
| Application Number | Name | Auto Number | Auto | Format LA-{0000} | |
| Applicant | Applicant__c | Lookup(Contact) | Yes | | |
| Sales Officer | Sales_Officer__c | Lookup(User) | Yes | Default: record owner | R9, R10 |
| Branch | Branch__c | Picklist | Yes | Pune, Bengaluru | R10 |
| Loan Purpose | Loan_Purpose__c | Picklist | Yes | Purchase, Construction, Balance Transfer | |
| Loan Amount | Loan_Amount__c | Currency(16,0) | Yes | Also used as the sanctioned amount (Q6) | R1, R6, R7 |
| Property | Property__c | Lookup(Property) | Yes | Required so LTV can be calculated (Q2) | R1 |
| Interest Rate | Interest_Rate__c | Percent(2,2) | Yes | e.g. 8.50% | |
| Tenure (Years) | Tenure_Years__c | Number(2,0) | Yes | 1–30 | R2 |
| Monthly Income | Monthly_Income__c | Currency(16,0) | Yes | | R4 |
| Existing EMIs | Existing_EMIs__c | Currency(16,0) | Yes | Default 0 | R4 |
| Credit Score | Credit_Score__c | Number(3,0) | No | 300–900; blank = no credit history (Q3, Q8). Sales Officers can't edit it | R3 |
| PAN | PAN__c | Text(10) | Yes | Format ABCDE1234F (added from Q4) | R8 |
| Stage | Stage__c | Picklist | Yes | Enquiry, Eligibility Check, Documents Pending, Credit Check, Sanctioned, Legal & Technical Check, Disbursement, Rejected, Withdrawn. History tracked | R5, R6 |
| Rejection Reason | Rejection_Reason__c | Picklist (dependent on Stage) | When Stage = Rejected | Low credit score, LTV above cap, FOIR above limit, Incomplete documents, Property legal issue, Other | R3 |
| Eligibility Band | Eligibility_Band__c | Picklist | Set by Flow | Reject, Manual Review, Fast Track | R3 |
| Property Value | Property_Value__c | Calc: Formula (Currency) | — | `Property__r.Property_Value__c` | R1 |
| LTV % | LTV__c | Calc: Formula (Percent) | — | `Loan_Amount__c / Property_Value__c` | R1 |
| Max LTV Allowed | Max_LTV_Allowed__c | Calc: Formula (Percent) | — | `IF(Loan_Amount__c <= 3000000, 0.90, IF(Loan_Amount__c <= 7500000, 0.80, 0.75))` | R1 |
| EMI | EMI__c | Calc: Formula (Currency) | — | See EMI formula below | R4 |
| FOIR % | FOIR__c | Calc: Formula (Percent) | — | `(Existing_EMIs__c + EMI__c) / Monthly_Income__c` | R4 |
| Pending Mandatory Docs | Pending_Mandatory_Docs__c | Calc: Roll-Up (COUNT) | — | Loan Documents where Mandatory = true AND Status ≠ Verified | R5 |
| Total Disbursed | Total_Disbursed__c | Calc: Roll-Up (SUM) | — | Sum of Disbursement Amount | R7 |

**EMI formula (Salesforce syntax):**
```
Loan_Amount__c * (Interest_Rate__c / 12) * (1 + Interest_Rate__c / 12) ^ (Tenure_Years__c * 12)
/ ((1 + Interest_Rate__c / 12) ^ (Tenure_Years__c * 12) - 1)
```

---

## Property (Property__c)

Record types: **Ready**, **Under Construction**.

| Label | API name | Type | Required | Values / notes | Rule |
|---|---|---|---|---|---|
| Property Name | Name | Text(80) | Yes | e.g. "Flat 302, Baner" | |
| Address | Address__c | Text Area(255) | Yes | | |
| City | City__c | Picklist | Yes | Pune, Bengaluru | |
| Property Value | Property_Value__c | Currency(16,0) | Yes | From technical valuation | R1 |
| Legal Status | Legal_Status__c | Picklist | Yes | Pending (default), Clear, Issue Found | |
| Technical Status | Technical_Status__c | Picklist | Yes | Pending (default), Approved, Rejected | |
| Expected Completion Date | Expected_Completion_Date__c | Date | Under Construction only | Shown only on that record type | |

## Loan Document (Loan_Document__c)

| Label | API name | Type | Required | Values / notes | Rule |
|---|---|---|---|---|---|
| Document Number | Name | Auto Number | Auto | DOC-{0000} | |
| Loan Application | Loan_Application__c | Master-Detail | Yes | | R5 |
| Document Type | Document_Type__c | Picklist | Yes | PAN, Aadhaar, Salary Slips, Bank Statements, ITR / Form 16, Property Papers | |
| Mandatory | Mandatory__c | Checkbox | — | Default true | R5 |
| Status | Status__c | Picklist | Yes | Pending (default), Received, Verified, Rejected | R5, R9 |
| Aadhaar Last 4 | Aadhaar_Last_4__c | Text(4) | No | Exactly 4 digits; visible to Operations only | R8 |

## Disbursement (Disbursement__c)

| Label | API name | Type | Required | Values / notes | Rule |
|---|---|---|---|---|---|
| Disbursement Number | Name | Auto Number | Auto | DIS-{0000} | |
| Loan Application | Loan_Application__c | Master-Detail | Yes | | R7 |
| Instalment Number | Instalment_Number__c | Number(2,0) | Yes | 1, 2, 3… | |
| Amount | Amount__c | Currency(16,0) | Yes | | R7 |
| Disbursement Date | Disbursement_Date__c | Date | Yes | | |
| Construction Stage | Construction_Stage__c | Picklist | No | Full Payment (Ready), Foundation, Structure / Slab, Finishing, Possession | |