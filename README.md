# LoanTrack — Home Loan Origination on Salesforce

LoanTrack is a Salesforce application for **Griha Home Finance**, a fictional housing finance
company with branches in Pune and Bengaluru. It tracks each home loan from first enquiry to
disbursement, enforces lending rules (including RBI loan-to-value limits), and gives managers
a live view of the pipeline.

> Personal portfolio project. The company and all applicant data are fictional.

## Scope
- Enquiry management (Leads, web-to-lead, branch queues)
- Loan applications, document checklist and stage gates
- Credit review and approval routing
- Disbursement tracking, including staged payouts
- Branch-level security and reporting
- Agentforce assistant for loan staff

## Project documentation
| Area | Location |
|---|---|
| Requirements | [docs/requirements](docs/requirements) |
| Design | [docs/design](docs/design) |
| Configuration | [docs/configuration](docs/configuration) |
| Testing | [docs/testing](docs/testing) |
| Test automation | [tests](tests) |
| AI agent testing | [ai-tests](ai-tests) |

## Tech stack
Salesforce (Lightning, Flow, Approval Processes, Agentforce) · Jira · Playwright · TypeScript · GitHub Actions

## Status
🚧 In progress — requirements phase.
