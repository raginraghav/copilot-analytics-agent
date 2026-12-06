# Multi-Agent Analytics Assistant (Copilot Studio)

An analytics assistant built in Microsoft Copilot Studio. An orchestrator agent routes business questions to three specialists (sales, operations and renewals), and each one reasons like a senior analyst instead of just returning a number.

## The problem

Business users have plenty of dashboards but still email the analytics team with questions like *"why did SLA drop?"* or *"which renewals are at risk?"*. A single general-purpose chatbot can fetch numbers, but it tends to:

- answer "what" when the user asked "why"
- jump to the first plausible explanation
- mix up definitions between departments
- give no clear next step

## The approach

```mermaid
flowchart TD
    U[Business user<br/>Teams / web] --> O[Orchestrator agent]
    O -->|pipeline, bookings, win rate| S[Sales Analyst]
    O -->|tickets, SLA, backlog, CSAT| P[Operations Analyst]
    O -->|contracts, churn, renewal risk| R[Renewals Analyst]
    S --> K[(Sales semantic model)]
    P --> L[(ITSM semantic model)]
    R --> M[(Renewals semantic model)]
    SK[[Senior analyst<br/>reasoning skill]] -.shared by.-> S
    SK -.-> P
    SK -.-> R
```

**Why multiple agents.** Each specialist has a narrow scope, its own data and its own definitions, so it answers more accurately than one agent that knows a little about everything. The orchestrator handles routing and combines answers when a question spans domains.

**Why a shared reasoning skill.** All three specialists include the same [senior analyst reasoning skill](skills/senior-analyst-reasoning.md). It makes them:

- classify the question (descriptive, diagnostic, predictive, prescriptive)
- confirm a change is real before explaining it
- generate competing hypotheses across people, process, technology, demand and data, and eliminate them against the data
- use 5 Whys until they reach something the business can act on
- recommend actions in three tiers (immediate, short term, structural), each with an owner and a metric

## What's in this repo

| Path | Contents |
|---|---|
| [`agents/orchestrator.md`](agents/orchestrator.md) | Instructions for the primary routing agent |
| [`agents/specialists.md`](agents/specialists.md) | Instructions for the Sales, Operations and Renewals agents |
| [`skills/senior-analyst-reasoning.md`](skills/senior-analyst-reasoning.md) | Shared reasoning framework and answer format |
| [`docs/example-conversations.md`](docs/example-conversations.md) | Example questions and answers on synthetic data |

## How to build it in Copilot Studio

1. Create one agent per specialist. Paste its instructions from `agents/specialists.md`, followed by the reasoning skill.
2. Connect each specialist to its data: a Power BI semantic model, a Fabric lakehouse or a Dataverse table.
3. Create the orchestrator agent and paste `agents/orchestrator.md`.
4. Add the three specialists to the orchestrator as **connected agents**, with a one-line description of each so routing works.
5. Test with the questions in `docs/example-conversations.md`. Check single-domain, cross-domain and ambiguous questions.
6. Publish to Microsoft Teams for a pilot group.

## Design choices

- **Narrow agents over one big one:** easier to test, easier to trust, and each team can own its specialist.
- **Same answer format everywhere:** users learn to read one structure.
- **Confidence stated on every answer:** encourages users to question results instead of accepting them blindly.
- **Guardrails in the instructions:** no individual-level HR or compensation data, and data permissions respected.

---
*All examples use synthetic data. No client or employer data, prompts or configuration are included.*
