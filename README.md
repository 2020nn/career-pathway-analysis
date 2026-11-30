# Data-Driven Career Transition: From IT Service Desk to Software Asset Management, IT Governance and GRC

An AI-assisted, human-governed case study on planning a career move in the Australian technology market. Instead of applying broadly and hoping for the best, I treated my own career transition as a small research and governance project: I defined the question, gathered evidence, tested the advice I had been given against the data, made a decision, and then executed and measured it.

> **Status:** In progress (started November 2026). Results and metrics are updated as the search progresses.

---

## The question

I have hands-on experience in IT service desk work, software licence audits, user access reviews, ICT procurement support and front-line AML/CTF compliance. My target is a step up into one of four areas:

- Software Asset Management (SAM) / IT Asset Management (ITAM)
- IT Governance
- IT Service Management (ITSM)
- IT Governance, Risk and Compliance (GRC)

I was given a common piece of advice: *join a large organisation in a service desk role, then move internally.* Before committing to that path, I wanted to know:

1. How do people in Australia actually reach these roles?
2. How often do they come from a service desk background, and how long does it take?
3. Is an internal move from the service desk a realistic route, or is a direct step-up more effective?

## What I did

| Phase | Activity | Output |
|---|---|---|
| 1. Market research | Reviewed role requirements and modelled application outcomes (10,000-run simulation) | [Application outcome model](findings/application-outcome-model.md) |
| 2. Desk research | Reviewed practitioner blogs, forums and public sector career frameworks | [Desk research summary](findings/desk-research.md) |
| 3. Career pathway analysis | Analysed the career histories of 120 professionals in Sydney, Brisbane and Melbourne (30 per target role) | [Career pathway findings](findings/career-pathways.md) |
| 4. Decision | Compared "service desk then internal move" against "direct step-up" using the evidence | [Decision record](decisions/001-direct-step-up.md) |
| 5. Execution | Rebuilt my resume and LinkedIn profile, and ran a targeted networking plan | [Progress and metrics](progress/metrics.md) |
| 6. Governance | Defined how AI was used, where humans decided, and how personal data was handled | [AI use governance](governance/ai-use-governance.md) |

## Key findings

- **The service desk is a minority route.** Across 120 professionals, only 7 moved into their role directly from a service desk or IT support position. Around one in five had service desk experience somewhere in their history.
- **Service Management is the most natural next step from the service desk.** 9 of 30 Service Management professionals had service desk experience, the highest of the four roles.
- **SAM/ITAM is reached through procurement, licensing and consulting.** Procurement, contracts and licensing or vendor roles were a common immediately prior step for SAM professionals.
- **Internal moves from the service desk were rare.** Only 7 people across all four roles moved into the role within the same organisation as their previous position.
- **These roles are typically reached mid-career.** The median time from first role to the target role ranged from 6 years (IT GRC) to 11 years (Service Management).

## Decision

The evidence did not support the internal-move route as the primary strategy. I chose to prioritise **direct applications to step-up roles**, leading with:

- **Software Asset Management**: drawing on licence audit, licence ordering and renewal, and ICT procurement experience.
- **Service Management**: drawing on major incident communications, ITSM tool configuration and migration testing.

Service desk roles are considered only where an internal pathway can be verified in advance, such as public sector agencies with formal higher duties arrangements.

## How AI was used, and how it was governed

AI (Claude) was used as a research and drafting assistant. Every decision in this project was made by me. The controls I applied included:

- **Human approval** before any external action, such as sending a connection request or submitting an application.
- **Data minimisation:** only aggregated, anonymised counts are published. No names or individual profile details are retained or shared.
- **Verification:** every AI-generated draft goes through a rebuttal and verification step before use (see [workflow](workflow/application-workflow.md)).
- **Honesty constraint:** AI-drafted materials may only use experience that is in my verified master resume. Nothing is invented or inflated.

Full detail is in [AI use governance](governance/ai-use-governance.md).

## Limitations

- The samples are small (66 and 120 profiles) and drawn from LinkedIn search results, which favour more visible profiles.
- Roles were classified by job-title keywords, so some careers were placed in an "other" category.
- The findings describe paths people have taken. They do not predict any individual outcome.

## Repository structure

```
README.md
findings/
  career-pathways.md          120-profile career pathway analysis
  application-outcome-model.md  Simulation of application outcomes
  desk-research.md            Practitioner and public sector sources
decisions/
  001-direct-step-up.md       Decision record
governance/
  ai-use-governance.md        Controls, data handling and risk register
workflow/
  application-workflow.md     Six-step AI-assisted application workflow
progress/
  metrics.md                  Networking and profile metrics over time
```

---

*Author: Scarlett (Minju) Kim. Bilingual English/Korean. Feedback and conversations are welcome via LinkedIn.*
