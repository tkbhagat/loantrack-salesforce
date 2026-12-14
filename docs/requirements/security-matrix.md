# Security Matrix: LoanTrack

Who can **C**reate, **R**ead, **E**dit and **D**elete each object, and **which records** (own, branch, all).
Built in Week 2, Day 12. Tested in Week 4 (access tests, rule R10).

**Principle:** only the System Admin deletes records, so there is always an audit trail.

## Object access by user

| User | Lead | Account / Contact | Loan Application | Property | Loan Document | Disbursement |
|---|---|---|---|---|---|---|
| **Sales Officer** (Pune, Bengaluru) | CRE: own + branch queue | CRE: own | CRE: **own only** | CRE: own | CRE: on own applications | R: on own applications |
| **Branch Manager** (Pune) | RE: Pune | R: Pune | RE: **all Pune** (role hierarchy) | R: Pune | R: Pune | R: Pune |
| **Credit Manager** | — (Platform licence) | R: all | RE: **all in Credit Check** (sharing rule) | R: all in Credit Check | R: all in Credit Check | R: all |
| **Operations Officer** | — (Platform licence) | R: all | R: **all** | RE: all (legal and technical status) | R: all | CRE: all (permission set) |
| **System Admin** | CRED: all | CRED: all | CRED: all | CRED: all | CRED: all | CRED: all |

Loan Document and Disbursement are master-detail children, so their record access follows the parent Loan Application.

## How it's built

### Org-wide defaults (OWD)
| Object | OWD | Why |
|---|---|---|
| Lead | Private | Enquiries stay with the branch queue and owner |
| Account / Contact | Public Read Only | Applicant details needed by Credit and Operations |
| Loan Application | **Private** | Sales Officers see only their own (R10) |
| Property | **Private** | Property and valuation data is sensitive |
| Loan Document, Disbursement | Controlled by parent | Master-detail |

### Role hierarchy
```
CEO
├── Branch Manager Pune ── Sales Officer Pune
├── Branch Manager Bengaluru ── Sales Officer Bengaluru
├── Credit Manager
└── Operations
```
Branch Managers see everything their Sales Officers own, through the role hierarchy.

### Profiles and permission sets
| Name | Type | Gives |
|---|---|---|
| Sales Officer | Profile (clone of Standard User) | Leads, Contacts, Loan Applications, Properties, Loan Documents; no delete |
| Credit | Profile (clone of Standard User / Platform) | Read applications, properties, documents |
| Operations | Profile (clone of Standard User / Platform) | Read all applications (View All); edit Property statuses |
| Credit Review | Permission set | Edit Credit Score; move Stage to Sanctioned |
| Disbursement Management | Permission set | Create and edit Disbursements |

### Sharing rule
| Rule | Type | Shares | With | Access |
|---|---|---|---|---|
| Credit Check applications | Criteria-based | Loan Applications where Stage = Credit Check | Public group "Credit Team" | Read/Write |

## Field-level security (sensitive fields)

| Field | Sales Officer | Branch Manager | Credit Manager | Operations | Rule |
|---|---|---|---|---|---|
| Aadhaar Last 4 (Loan Document) | Hidden | Hidden | Hidden | Read/Edit | R8 |
| Credit Score (Loan Application) | Read only | Read only | Read/Edit | Read only | R3 |
| PAN (Loan Application) | Read/Edit | Read | Read | Read | R8 |
| Stage (Loan Application) | Edit (up to Credit Check) | Edit | Edit (to Sanctioned) | Edit (Legal, Disbursement) | R5, R6 |

## Access test ideas (Week 4)
- Pune Sales Officer can't see a Bengaluru application, or another Pune officer's application.
- Pune Branch Manager sees every Pune application and no Bengaluru ones.
- Credit Manager sees an application only once it reaches Credit Check.
- Sales Officer can't see Aadhaar Last 4 and can't edit Credit Score.
- No user except the System Admin can delete a Loan Application.
