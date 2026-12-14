# Fit-Gap Analysis and Prioritisation: LoanTrack

For each user story: the Salesforce feature that delivers it, whether it's a **fit** (standard feature),
**configuration** (custom objects, fields, Flows, built with clicks), or a **gap** that would need code.

**Result: every story is delivered with standard features or configuration. No code (Apex) is needed.**

## Fit-gap by story

| Story | Jira | Requirement | Salesforce feature | Fit / Config / Gap | Code? | MoSCoW | Build |
|---|---|---|---|---|---|---|---|
| US-01 | KAN-14 | Website enquiry routed to branch | Web-to-Lead, queues, lead assignment rule | Fit | No | Must | Week 3, Day 13 |
| US-02 | KAN-15 | Duplicate enquiry warning | Matching rule + duplicate rule on Lead | Fit | No | Should | Week 3, Day 17 |
| US-03 | KAN-16 | Convert enquiry to applicant | Lead conversion, field mapping, Opportunity off | Fit | No | Must | Week 3, Day 13 |
| US-04 | KAN-17 | EMI, LTV, FOIR calculated | Formula fields, cross-object formula | Config | No | Must | Week 2, Day 9 |
| US-05 | KAN-18 | Block loans above LTV cap | Validation rule | Config | No | Must | Week 2, Day 10 |
| US-06 | KAN-19 | Automatic document checklist | Record-triggered Flow (after save) | Config | No | Must | Week 3, Day 14 |
| US-07 | KAN-20 | Reminder for pending documents | Flow scheduled path | Config | No | Should | Week 3, Day 15 |
| US-08 | KAN-21 | PAN format, Aadhaar privacy | Validation rules (REGEX), field-level security | Config | No | Must | Week 2, Days 10 and 12 |
| US-09 | KAN-22 | Staff see only their branch | OWD Private, role hierarchy, sharing rule | Fit | No | Must | Week 2, Day 12 |
| US-10 | KAN-23 | Only complete files reach credit | Roll-up summary + validation rule | Config | No | Must | Week 2, Days 9–10 |
| US-11 | KAN-24 | Credit score bands | Record-triggered Flow (before save) + approval | Config | No | Must | Week 3, Days 14 and 16 |
| US-12 | KAN-25 | Block unaffordable loans (FOIR) | Formula + validation rule | Config | No | Must | Week 2, Days 9–10 |
| US-13 | KAN-26 | Branch Manager approval > ₹75L | Approval process, record lock | Fit | No | Must | Week 3, Day 16 |
| US-14 | KAN-27 | Disbursements can't exceed loan | Roll-up summary + validation rule; Dynamic Forms | Config | No | Must | Week 2, Days 9–11 |
| US-15 | KAN-28 | Branch performance dashboard | Reports, dynamic dashboard | Fit | No | Should | Week 3, Day 18 |

## Other items considered

| Item | Decision | MoSCoW |
|---|---|---|
| Eligibility calculator on the Contact page | Screen Flow (config) | Could, Week 3, Day 15 |
| "Documents pending" and "Loan sanctioned" emails | Email templates (fit) | Could, Week 3, Day 15 |
| Standard Opportunity for the loan deal | Considered and rejected: Loan Application custom object replaces it (see [data model](../design/data-model.md)) | Won't |
| Customer portal / mobile app | Out of scope (O3) | Won't |
| CIBIL credit bureau integration | Out of scope (O2); would need an API integration, a real gap | Won't |
| Payments / bank transfers | Out of scope (O1) | Won't |

## MoSCoW summary

| Priority | Stories |
|---|---|
| **Must** (12) | US-01, 03, 04, 05, 06, 08, 09, 10, 11, 12, 13, 14 |
| **Should** (3) | US-02, 07, 15 |
| **Could** | Eligibility calculator, email templates |
| **Won't (Phase 1)** | Opportunity, customer portal, CIBIL integration, payments |

## Build plan

| Week | Days | Focus | Stories |
|---|---|---|---|
| Week 2: data model and security | 7–12 | Org and users, objects, fields, formulas, roll-ups, validation rules, layouts, security | US-04, 05, 08, 09, 10, 12, 14 |
| Week 3: automation, approvals, data, reports | 13–18 | Leads, Flows, approvals, data import, reports and dashboard | US-01, 02, 03, 06, 07, 11, 13, 15 |

## Configuration vs code: how the decision was made
Use clicks first: standard features, then configuration (fields, validation rules, Flows, approvals).
Write code only when configuration can't meet the requirement or would be too complex to maintain.
In LoanTrack, every requirement fits configuration, which keeps the app easier to maintain and test.
