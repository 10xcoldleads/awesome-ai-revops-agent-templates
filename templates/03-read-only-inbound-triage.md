# Template 03: Read-Only Inbound Triage & Social Capture Spec

**Purpose:** Capture inbound leads, social comments, and inbox threads in strict **read-only mode**, structure clean lead records, and stage draft replies for human review without risking account bans or accidental sends.

---

## 1. Core Safety Principle: Read-Only First

Never grant automated write, DM-blast, or mass-follow permissions on personal social or executive email accounts. Separate **observation and enrichment** (automated, read-only) from **outbound communication** (human-approved drafts).

## 2. Standard Lead Record Schema

| Field | Format | Required? | Notes |
| --- | --- | --- | --- |
| `captured_at` | ISO-8601 timestamp | Yes | Store with explicit timezone offset |
| `source_channel` | Enum (`email`, `skool`, `whatsapp`, `social_comment`, `web_form`) | Yes | Track exact origin |
| `contact_name` | Full name or handle | Yes | Normalize whitespace |
| `company_or_role` | String | Optional | Extracted strictly from visible public/inbound text |
| `intent_tier` | Enum (`hot_buyer`, `warm_question`, `partner_press`, `noise`) | Yes | Drives triage queue order |
| `verbatim_trigger` | Short excerpt (<= 240 chars) | Yes | Exact quote that triggered capture |
| `recommended_next_step` | Single concrete action | Yes | e.g., "Approve draft reply", "Send AEO guide", "Archive" |
| `draft_reply` | Plain text | Conditional | Staged for human review; never auto-sent |

## 3. Triage Routing Rules

1. **Hot Buyer (`hot_buyer`):** Mentions pricing, timeline, implementation help, or asks to book a call. Notify owner immediately with a 3-sentence draft reply ready for 1-click approval.
2. **Warm Question (`warm_question`):** Asks how a workflow or template works. Stage a helpful, link-light reply pointing to one verified resource.
3. **Partner / Press (`partner_press`):** Podcast invite, newsletter citation request, or partnership note. Route to founder review queue.
4. **Noise / Spam (`noise`):** Log and archive silently; zero draft generated.

## 4. Verification Checklist

- [ ] Connector runs strictly on read-only scopes or draft-creation endpoints.
- [ ] Zero auto-sending on social DMs, comments, or executive email threads.
- [ ] Duplicate detection deduplicates by email/handle + 24-hour window so no contact is worked twice.

---

*Part of [Awesome AI RevOps Agent Templates](../README.md) by [ClawRevOps AI](https://www.clawrevops.ai/ninjas).*
