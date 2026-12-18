# Decisions log

A record of the design choices in ContractLens: what I chose, what I considered, and why. Write each entry in your own words, right when you make the decision, even if it is only three lines. This file is my interview prep.

## How to write an entry

Copy this template, give it the next number, and fill it in.

```
## 000: Short title of the decision

Date: YYYY-MM-DD
Status: Decided | Revisit later | Replaced by #___

What I needed to decide:
One or two sentences on the problem.

Options I considered:
- Option A: pro / con
- Option B: pro / con

What I chose and why:
One to three sentences. Be specific.

Trade-off I accepted:
What this choice costs, and when I would change it.

Evidence (optional):
Eval numbers, a test, a doc link, or "not measured yet".
```

## Decisions to record during the build

Tick these off as you make each one. These are the questions interviewers are most likely to ask.

- [ ] Why contracts, and why the CUAD dataset
- [x] Which fields to extract, and which CUAD categories they map to
- [ ] Parsing: send the PDF straight to the model, or extract text or run OCR first
- [ ] How the JSON schema is enforced, and what happens when the model output does not match it
- [ ] What counts as "needs review" (missing field, failed rule, low confidence, or all three)
- [ ] Database choice: Azure SQL or PostgreSQL
- [ ] Processing: background worker in the API, or a separate queue and worker
- [ ] How many contracts to evaluate on, and why that number
- [ ] How precision and recall are calculated per field, and what counts as a match (exact, normalized, or close enough)
- [ ] Retries and timeouts on model calls
- [ ] How contract text is kept from acting as instructions to the model
- [ ] Hosting: Container Apps vs App Service
- [ ] What Claude Code wrote vs what I wrote, and how I reviewed it
- [ ] The one thing I would change with more time

## Entries

## 001: 

Date: 2026-12-18
Status: Decided

What I needed to decide:
Which language and framework to use for the backend.

Options I considered:
- Node.js with TypeScript: my strongest stack, fastest to build
- ASP.NET Core with C#: matches what many employers I am applying to use

What I chose and why:
ASP.NET Core on .NET 10, because the jobs I am targeting ask for .NET and I want a second real .NET project I can walk through. The frontend stays in Next.js, where I am already productive.

Trade-off I accepted:
Slower to build than Node for me right now. I accepted that because learning C# well is part of the goal of this project.

Evidence:
Not applicable.


## 002: 

Date: 2026-12-18
Status: Decided

What I needed to decide:
Which database to use for our project.

Options I considered:
- Azure SQL or PostgreSQL

What I chose and why:
- Azure SQL over postgreSQL to match target employers and keep the demo free long term. Would switch to PostgreSQL if I added vector search.

Trade-off I accepted:
 - Ties the project to Microsoft/Azure, while PostgreSQL runs anywhere and has more mature vector search (pgvector). The free tier auto-pauses when idle, so the first request after a pause is slow.

Evidence:
Not applicable.


## 003: Contract fields to extract

Date: 2026-12-17
Status: Decided

What I needed to decide:
Which fields the app extracts. Each must be a CUAD category so I can measure accuracy.

Options I considered:
- All 41 CUAD categories: complete, but too big and many are too rare to measure
- A focused set of 8: easier to build, covers what contract systems track

What I chose and why:
Parties, Effective Date, Expiration Date, Renewal Term, Notice Period To Terminate Renewal, Governing Law, Termination For Convenience, Cap On Liability. They cover who, when, renewal deadlines, exit rights and liability.

Trade-off I accepted:
33 categories left out. Cap On Liability labels are noisy. CUAD is US-only contracts.

Evidence:
Every field appears in at least 22% of the 510 CUAD contracts (enough to measure on the 102-contract test split).


