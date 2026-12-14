# Stakeholders: LoanTrack

| Stakeholder | Goal | Pain points today | What they need from LoanTrack |
|---|---|---|---|
| **Sales Officer** | Convert enquiries into sanctioned loans quickly | Enquiries in different Excel sheets; chasing documents on WhatsApp; calculating EMI by hand | One list of their enquiries; automatic document checklist; reminders; eligibility calculator |
| **Credit Manager** | Approve good loans, reject risky ones | Gets incomplete files; no history of earlier decisions | Only complete files reach credit; credit score band shown; approval with a record |
| **Operations Officer** | Complete property checks and pay out correctly | No tracking of legal/technical checks; disbursements tracked in Excel | Property status fields; disbursement records that can't exceed the sanctioned amount |
| **Branch Manager** | Grow the branch and control risk | No live view of the pipeline; large loans approved by email | Branch dashboard; approval step for loans above ₹75 lakh |
| **Applicant** (customer) | Get the loan quickly with little effort | Asked for the same document twice; no idea of status | Clear document list; fewer delays (no portal in this phase) |
| **IT Admin** | Keep the system secure and easy to run | Data spread across files and emails; no access control | One system; role-based access; Aadhaar stored as last 4 digits only |

## Pain points covered
| Pain point (as-is) | Stakeholders affected |
|---|---|
| P1 Lost enquiries | Sales Officer, Branch Manager |
| P2 Missing documents | Sales Officer, Credit Manager, Applicant |
| P3 Manual calculations | Sales Officer, Credit Manager |
| P4 Approvals with no audit trail | Credit Manager, Branch Manager |
| P5 No pipeline visibility | Branch Manager |

## Key observations
- The Sales Officer has the most pain and will use LoanTrack the most, so build for them first.
- The Applicant doesn't log in to LoanTrack; they benefit indirectly.
- Branch Manager and Credit Manager care most about **risk and control**.
