# User Stories: LoanTrack

Stories are tracked in Jira (space: QA Testing-LoanTrack, key KAN).
Each story has 2–4 acceptance criteria in Given / When / Then form.

## Summary

| Story | Jira | Title | Epic | Rule | Pain point |
|---|---|---|---|---|---|
| US-01 | KAN-14 | Website enquiry routed to the right branch | Enquiry Management | — | P1 |
| US-02 | KAN-15 | Duplicate enquiry warning | Enquiry Management | — | P1 |
| US-03 | KAN-16 | Convert an enquiry into an applicant | Enquiry Management | — | P1 |
| US-04 | KAN-17 | Automatic eligibility calculation | Application & Documents | R2 | P3 |
| US-05 | KAN-18 | Block loans above the RBI LTV cap | Application & Documents | R1 | P3 |
| US-06 | KAN-19 | Automatic document checklist | Application & Documents | — | P2 |
| US-07 | KAN-20 | Reminder for pending documents | Application & Documents | R9 | P2 |
| US-08 | KAN-21 | PAN format and Aadhaar privacy | Application & Documents | R8 | — |
| US-09 | KAN-22 | Staff see only their branch's applications | Application & Documents | R10 | — |
| US-10 | KAN-23 | Only complete files reach credit check | Credit & Approval | R5 | P2 |
| US-11 | KAN-24 | Credit score bands | Credit & Approval | R3 | P3 |
| US-12 | KAN-25 | Block unaffordable loans (FOIR) | Credit & Approval | R4 | P3 |
| US-13 | KAN-26 | Branch Manager approval for large loans | Credit & Approval | R6 | P4 |
| US-14 | KAN-27 | Disbursements can't exceed the loan amount | Disbursement & Reporting | R7 | — |
| US-15 | KAN-28 | Branch performance dashboard | Disbursement & Reporting | — | P5 |

Epics: KAN-9 Enquiry Management · KAN-10 Application & Documents · KAN-11 Credit & Approval ·
KAN-12 Disbursement & Reporting · KAN-13 AI Assistant (stories added in Week 6)

---

## Epic 1: Enquiry Management (KAN-9)

### US-01 (KAN-14): Website enquiry routed to the right branch
*As a Sales Officer, I want website enquiries to be routed to my branch automatically, so that no enquiry is lost.*

- **AC1:** Given a customer submits the website form, when it is submitted, then a Lead is created with Lead Source = Website.
- **AC2:** Given the enquiry's City is Pune, when the Lead is created, then it is assigned to the "Pune Enquiries" queue.
- **AC3:** Given the enquiry's City is Bengaluru, when the Lead is created, then it is assigned to the "Bengaluru Enquiries" queue.

### US-02 (KAN-15): Duplicate enquiry warning
*As a Sales Officer, I want to be warned when an enquiry already exists, so that the same customer isn't contacted twice.*

- **AC1:** Given a Lead exists with mobile 9876543210, when a new Lead with the same mobile is saved, then a duplicate warning is shown.
- **AC2:** Given a Lead exists with email ravi@example.com, when a new Lead with the same email is saved, then a duplicate warning is shown.
- **AC3:** Given no Lead has the same mobile or email, when a new Lead is saved, then it saves with no warning.

### US-03 (KAN-16): Convert an enquiry into an applicant
*As a Sales Officer, I want to convert a qualified enquiry into an applicant, so that I can start a loan application.*

- **AC1:** Given a qualified Lead, when it is converted, then an Account and a Contact are created.
- **AC2:** Given the Lead has Monthly Income and City filled in, when it is converted, then those values appear on the Contact.
- **AC3:** Given a Lead is converted, when conversion finishes, then no Opportunity is created.

---

## Epic 2: Application & Documents (KAN-10)

### US-04 (KAN-17): Automatic eligibility calculation
*As a Sales Officer, I want EMI, LTV and FOIR calculated automatically, so that I don't make calculation mistakes.*

- **AC1:** Given a loan of ₹40,00,000 at 8.5% for 20 years, when saved, then EMI shows ₹34,713 (±₹1).
- **AC2:** Given a loan of ₹40,00,000 on a ₹50,00,000 property, when saved, then LTV shows 80%.
- **AC3:** Given income ₹1,00,000, existing EMIs ₹10,000 and new EMI ₹34,713, when saved, then FOIR shows 44.71%.
- **AC4:** Given a tenure of 31 years, when saved, then an error says the maximum tenure is 30 years.

### US-05 (KAN-18): Block loans above the RBI LTV cap
*As a Branch Manager, I want loans above the RBI LTV cap to be blocked, so that we stay within regulations.*

- **AC1:** Given a loan of ₹27,00,000 on a ₹30,00,000 property (90%), when saved, then it saves.
- **AC2:** Given a loan of ₹27,00,000 on a ₹29,99,000 property (90.03%), when saved, then an LTV error is shown.
- **AC3:** Given a loan of ₹50,00,000 on a ₹60,00,000 property (83.3%, cap 80%), when saved, then an LTV error is shown.
- **AC4:** Given a loan of ₹75,00,001 on a ₹93,75,000 property (80%, cap 75%), when saved, then an LTV error is shown.

### US-06 (KAN-19): Automatic document checklist
*As a Sales Officer, I want a document checklist created automatically when I start an application, so that I don't miss any document.*

- **AC1:** Given a new Loan Application, when it is saved, then 6 Loan Document records are created with Status = Pending and Mandatory = true.
- **AC2:** Given the checklist is created, then the document types are PAN, Aadhaar, Salary Slips, Bank Statements, ITR / Form 16 and Property Papers.
- **AC3:** Given an existing Loan Application, when it is edited and saved, then no extra documents are created.

### US-07 (KAN-20): Reminder for pending documents
*As a Sales Officer, I want a reminder when documents are pending too long, so that applications don't stall.*

- **AC1:** Given an application in Documents Pending with at least 1 mandatory document not Verified, when 3 days pass, then a task is created for the Sales Officer.
- **AC2:** Given all mandatory documents are Verified within 3 days, when 3 days pass, then no task is created.

### US-08 (KAN-21): PAN format and Aadhaar privacy
*As an IT Admin, I want PAN checked and only the last 4 Aadhaar digits stored, so that our data is correct and private.*

- **AC1:** Given PAN = ABCDE1234F, when saved, then it saves.
- **AC2:** Given PAN = abcde1234f or ABCD1234F, when saved, then a PAN format error is shown.
- **AC3:** Given Aadhaar Last 4 = 123 or 12a4, when saved, then an error says exactly 4 digits are required.
- **AC4:** Given a Sales Officer opens a Loan Document, when they view it, then Aadhaar Last 4 is not visible.

### US-09 (KAN-22): Staff see only their branch's applications
*As a Branch Manager, I want staff to see only the applications they should, so that customer data stays private.*

- **AC1:** Given the Pune Sales Officer, when they search for a Bengaluru application, then they cannot see it.
- **AC2:** Given the Pune Branch Manager, when they open the Loan Applications list, then they see all Pune applications.
- **AC3:** Given an application at Stage = Credit Check, when the Credit Manager opens it, then they can view and edit it.

---

## Epic 3: Credit & Approval (KAN-11)

### US-10 (KAN-23): Only complete files reach credit check
*As a Credit Manager, I want only applications with all documents verified to reach me, so that I don't waste time on incomplete files.*

- **AC1:** Given 1 mandatory document is Pending, when Stage is changed to Credit Check, then an error is shown and the stage doesn't change.
- **AC2:** Given all 6 mandatory documents are Verified, when Stage is changed to Credit Check, then it saves.
- **AC3:** Given 1 mandatory document is Rejected, when Stage is changed to Credit Check, then an error is shown.

### US-11 (KAN-24): Credit score bands
*As a Credit Manager, I want applications sorted by credit score, so that I only review the borderline ones.*

- **AC1:** Given credit score 649, when saved, then Band = Reject, Stage = Rejected and Rejection Reason = "Low credit score".
- **AC2:** Given credit score 650 or 749, when saved, then Band = Manual Review and the application goes to the Credit Manager for approval.
- **AC3:** Given credit score 750, when saved, then Band = Fast Track.
- **AC4:** Given no credit score, when saved, then Band = Manual Review. *(Assumption Q3)*

### US-12 (KAN-25): Block unaffordable loans (FOIR)
*As a Credit Manager, I want loans with FOIR above 50% blocked, so that customers can afford their EMIs.*

- **AC1:** Given income ₹1,00,000 and total EMIs ₹50,000 (FOIR 50.00%), when Stage is changed to Credit Check, then it saves.
- **AC2:** Given income ₹1,00,000 and total EMIs ₹50,010 (FOIR 50.01%), when Stage is changed to Credit Check, then a FOIR error is shown.

### US-13 (KAN-26): Branch Manager approval for large loans
*As a Branch Manager, I want to approve loans above ₹75 lakh before sanction, so that large risks get senior review.*

- **AC1:** Given a ₹80 lakh loan, when it is submitted for approval, then it goes to the Branch Manager and the record is locked.
- **AC2:** Given the Branch Manager approves, then Stage = Sanctioned and the sanction email is sent.
- **AC3:** Given the Branch Manager rejects, then Stage = Rejected.
- **AC4:** Given a loan of exactly ₹75,00,000, when it moves to Sanction, then Branch Manager approval is not required.

---

## Epic 4: Disbursement & Reporting (KAN-12)

### US-14 (KAN-27): Disbursements can't exceed the loan amount
*As an Operations Officer, I want to record disbursements in instalments without paying out too much, so that we never exceed the sanctioned amount.*

- **AC1:** Given a sanctioned loan of ₹40,00,000, when disbursements of ₹20,00,000 and ₹20,00,000 are saved, then both save and Total Disbursed = ₹40,00,000.
- **AC2:** Given ₹40,00,000 already disbursed, when another disbursement of ₹1 is saved, then an error is shown.
- **AC3:** Given an application not yet Sanctioned, when it is opened, then the Disbursement section is not shown.

### US-15 (KAN-28): Branch performance dashboard
*As a Branch Manager, I want a live dashboard of my branch, so that I can spot delays without phoning staff.*

- **AC1:** Given the Pune Branch Manager, when they open "Branch Performance", then it shows only Pune data.
- **AC2:** Given the dashboard is open, then it shows applications by stage, pending documents by age, and rejections by reason.
- **AC3:** Given 12 Pune applications are in Credit Check, when the dashboard is opened, then the Credit Check count shows 12.

---

## Epic 5: AI Assistant (KAN-13)
Stories to be added in Week 6.
