# As-Is Process: How loans are handled today

Today Griha Home Finance has no CRM. Loans are handled with Excel, email, WhatsApp, phone calls and paper files.

| # | Step | Who | How it's done today | What goes wrong |
|---|---|---|---|---|
| 1 | Enquiry | Sales Officer | Website form emails a shared inbox; walk-ins and calls written in each officer's own Excel sheet | Enquiries missed or duplicated; no single list |
| 2 | Eligibility check | Sales Officer | Calculates EMI and FOIR by hand or in a personal Excel calculator | Different officers get different answers; mistakes |
| 3 | Application and documents | Sales Officer | Applicant sends documents on WhatsApp/email; officer prints them into a paper file; tracks in Excel | Documents lost; no checklist; no reminder when something is pending |
| 4 | Credit check | Credit Manager | Receives the paper file; pulls CIBIL report manually | Incomplete files sent back; no record of why |
| 5 | Sanction | Credit Manager / Branch Manager | Approval by email; sanction letter made in Word | Large loans sometimes sanctioned without Branch Manager sign-off |
| 6 | Legal and technical check | Operations Officer | Sends property papers to a lawyer and valuer by email | No tracking of who has the papers and for how long |
| 7 | Disbursement | Operations Officer | Records payments in an Excel sheet | Risk of paying out more than sanctioned for staged loans |

## Top 5 pain points

| # | Pain point | Business impact |
|---|---|---|
| P1 | Enquiries are spread across inboxes and personal Excel sheets | Lost customers; about 20% of enquiries never followed up |
| P2 | No document checklist or reminders | Incomplete files reach credit; 3–5 days lost per application |
| P3 | Eligibility (EMI, LTV, FOIR) calculated by hand | Errors; loans that break RBI LTV limits could be approved (regulatory risk) |
| P4 | Approvals happen over email with no audit trail | Can't prove who approved what; large loans may skip Branch Manager approval |
| P5 | Managers have no live view of the pipeline | Delays found late; no data on time to sanction or rejection reasons |

## How LoanTrack will fix each pain point

| Pain point | Salesforce feature |
|---|---|
| P1 | Leads, branch queues, web-to-lead, duplicate rule |
| P2 | Flow that creates the 6 documents, reminder task, stage gate |
| P3 | Formula fields (EMI, LTV, FOIR) and validation rules |
| P4 | Approval process with history |
| P5 | Reports and a branch dashboard |
