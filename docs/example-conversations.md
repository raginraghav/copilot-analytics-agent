# Example conversations

Illustrative only. The numbers come from the synthetic ITSM dataset, not from any real organisation.

---

## Single domain: operations

**User:** Why is our resolution SLA below target this year?

**Orchestrator:** You'd like to know why resolution SLA has been under the 85% target in 2025. I'll ask the Operations Analyst.

**Operations Analyst (via orchestrator):**

> **Answer:** Resolution SLA is about 79% for the year, and most of the gap comes from tickets handed between groups.
>
> **What the data shows:**
> - Tickets with no reassignment meet SLA 87% of the time; with two reassignments, 68%; with four, 53%.
> - CSAT follows the same pattern, from 4.2 with no hand-offs down to 2.4 with four.
> - Demand is steady across the year, so volume does not explain the gap.
>
> **Likely cause:** Tickets are not reaching the right group first time.
> Ruled out: volume spikes (volume is flat); one weak region (both regions show the same pattern).
>
> **Recommended actions:**
> - *Immediate:* review the ten categories with the highest reassignment rate.
> - *Short term:* update assignment rules and refresh L1 triage training.
> - *Structural:* align the service catalogue with team ownership.
>
> **Confidence:** Medium. Would be higher with the reassignment reason codes.

---

## Cross-domain: renewals and operations

**User:** Which renewals next quarter should I worry about?

**Orchestrator:** I'll ask the Renewals Analyst for contracts due next quarter, and the Operations Analyst for service performance on those accounts.

**Combined answer:** Lists the accounts with renewals due, highlights those where service SLA or CSAT has dropped in the last 90 days, and recommends that account owners start conversations early with a service improvement plan in hand.
