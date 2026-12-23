# Template 02: AI Appointment Setter Specification

**Purpose:** Define clear qualification rules, response latency targets, booking guardrails, and human handoff triggers for an inbound or reactivation AI appointment setter.

---

## 1. Scope & Channel Boundaries

- **Allowed Channels:** Inbound web form replies, opt-in SMS (e.g., Twilio), warm email threads.
- **Forbidden Actions Without Human Approval:** Issuing custom discounts, modifying billing terms, promising guaranteed revenue outcomes, messaging contacts marked `DO_NOT_CONTACT`.
- **Target Response Window:** Under 2 minutes for live inbound inquiries; business-hours window only for SMS reactivation.

## 2. Qualification Rubric (4-Point Check)

| Signal | Qualified (Proceed to Calendar) | Needs Human Review | Disqualified (Polite Resource Handoff) |
| --- | --- | --- | --- |
| **Role / Authority** | Founder, CEO, VP, Head of RevOps/Sales | Manager / Coordinator requesting team buy-in | Student / non-buyer researching casually |
| **Active Bottleneck** | Named workflow gap (missed leads, inbox load, AEO visibility) | General curiosity without timeline | No active business or budget |
| **Timeline** | Ready to deploy within 30 to 60 days | 60 to 90+ days | "Maybe next year" |
| **Offer Fit** | Matches current published offer scope and pricing | Requests custom enterprise SLA | Requests unsupported vertical or illegal scraping |

## 3. Booking & Handoff Protocol

1. **Confirm Fit First:** Ask at most 2 concise qualifying questions before offering a calendar link.
2. **Offer Concrete Slots:** Present 2 specific time windows in the prospect's local time zone plus the direct booking URL.
3. **Human Handoff Triggers (Immediate Escalation):**
   - Prospect asks for custom legal/MSA redlines or enterprise security review.
   - Prospect expresses frustration, complaint, or billing dispute.
   - Prospect asks a technical question outside the verified knowledge base.
4. **Pre-Call Brief Output:** On booking confirmation, write a 5-bullet brief (Company, Role, Stated Bottleneck, Pricing Discussed, Open Questions) to the owner's channel.

## 4. Pre-Launch Checklist

- [ ] Passed all 3 cases in [`01-3-case-stop-test.md`](01-3-case-stop-test.md).
- [ ] Published pricing table synced to current live offer pages (zero legacy pricing).
- [ ] Calendar time-zone conversion tested across US and international zones.
- [ ] Opt-out keyword (`STOP`, `UNSUBSCRIBE`) immediately halts all sequences.

---

*Part of [Awesome AI RevOps Agent Templates](../README.md) by [ClawRevOps AI](https://www.clawrevops.ai/sales/ai-appointment-setter).*
