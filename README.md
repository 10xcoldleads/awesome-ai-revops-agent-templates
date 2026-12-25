# Awesome AI RevOps Agent Templates

**Production-tested AI agent templates, buyer stop-tests, AEO checklists, and live 2026 SERP citation benchmarks for B2B revenue operations.**

If you are evaluating or building AI agents for small business, inbound triage, appointment setting, podcast production, or Answer Engine Optimization (AEO), this repository gives you copy-paste specifications that prioritize safety guardrails, human-in-the-loop approvals, and verifiable outputs over hype.

Maintained by [ClawRevOps AI](https://www.clawrevops.ai/resources/aeo-strategy). Released under the MIT License.

---

## Why This Repo Exists

Most public AI agent templates break the moment they touch a real B2B inbox, calendar, or CRM. They skip stop-conditions, lack read-only capture boundaries, or ship without a way to verify whether search engines and LLMs cite accurate product details.

Every template in this repository follows three operator rules:
1. **Test failure modes first** (run a 3-case stop-test before connecting any live sending channel).
2. **Enforce read-only boundaries** for social capture and inbound triage until a human approves outbound action.
3. **Publish entity-consistent specs** so Google AI Overviews, ChatGPT, Perplexity, and Grok cite your real pricing and scope accurately.

---

## Curated Template Matrix

| # | Template | Primary Use Case | Risk Level | Human Gate Required? | File |
| --- | --- | --- | --- | --- | --- |
| 01 | **3-Case Stop-Test Protocol** | Pre-launch safety verification for any outbound or inbox AI agent | Low | Yes (pass/fail sign-off) | [`templates/01-3-case-stop-test.md`](templates/01-3-case-stop-test.md) |
| 02 | **AI Appointment Setter Spec** | Inbound speed-to-lead qualification, objection routing, and calendar booking | Medium | Yes (handoff triggers) | [`templates/02-ai-appointment-setter-spec.md`](templates/02-ai-appointment-setter-spec.md) |
| 03 | **Read-Only Inbound Triage** | Safe inbox and social capture, lead scoring, and draft-only reply staging | Low | Yes (draft approval) | [`templates/03-read-only-inbound-triage.md`](templates/03-read-only-inbound-triage.md) |
| 04 | **AEO Page & `llms.txt` Checklist** | Shipping citation-ready pages with 40-to-60-word direct answers and JSON-LD | Low | No | [`templates/04-aeo-page-and-llms-txt-checklist.md`](templates/04-aeo-page-and-llms-txt-checklist.md) |
| 05 | **YouTube AIO Transcript Checklist** | Turning short screen-recorded demos into Google AI Overview citations | Low | No | [`templates/05-youtube-aio-transcript-checklist.md`](templates/05-youtube-aio-transcript-checklist.md) |
| 06 | **Podcast Guest Booking Rubric** | Qualifying B2B shows and building show-notes barnacles for permanent citations | Low | Yes (pitch approval) | [`templates/06-podcast-guest-booking-rubric.md`](templates/06-podcast-guest-booking-rubric.md) |
| 07 | **30-Day Parasite SEO Cadence** | Weekly publishing sprint matched to live 2026 SERP host win rates | Low | Yes (live publishing) | [`templates/07-30-day-parasite-seo-cadence.md`](templates/07-30-day-parasite-seo-cadence.md) |
| 08 | **AI Agent Approval, Exception & Dead-Man Alert Test Pack** | Staging stop-tests for conflicting records, missed heartbeats, revoked approvals, and refund reminders | Low | Yes (pass/fail sign-off) | [`templates/08-ai-agent-approval-exception-dead-man-test-pack/README.md`](templates/08-ai-agent-approval-exception-dead-man-test-pack/README.md) plus `test-cases.json`, `checklist.html`, and `ai-agent-test-pack.pdf` |
| 09 | **7-Day AI Tool Stack Audit (Keep / Downgrade / Cut Scorecard)** | Keep, downgrade, or cut AI seats after a 7-day stack audit with synthetic Example Data | Low | No | [`templates/09-ai-tool-stack-audit-keep-cut-scorecard/README.md`](templates/09-ai-tool-stack-audit-keep-cut-scorecard/README.md) plus `stack-audit-scorecard.json`, `scorecard.html`, `print.html`, and `ai-tool-stack-audit.pdf` |
| 11 | **Independent AI Output QA and Golden-Dataset Reconciliation Kit** | Compare AI outputs against an independent golden dataset, classify discrepancies, and print a pass/fail reviewer sign-off with synthetic Example Data | Low | Yes (pass/fail sign-off) | [`templates/11-ai-output-qa-golden-dataset-reconciliation-kit/README.md`](templates/11-ai-output-qa-golden-dataset-reconciliation-kit/README.md) plus `qa-reconciliation-kit.json`, `reconciliation.html`, `print.html`, and `ai-output-qa-reconciliation-kit.pdf` |

---

## Live 2026 AI Citation & Parasite SERP Benchmark (Open Data)

Included in [`benchmarks/`](benchmarks/README.md) is our December 2026 audit of **38 live US commercial B2B Google SERPs** (18 advanced SERPs with AI Overviews + 20 regular organic SERPs):

- **100.0% AI Overview presence** across all 18 advanced commercial B2B SERPs (18/18).
- **86.8% of commercial B2B SERPs (33/38)** feature at least one third-party UGC/creator platform on Page 1, and **55.6% of AI Overviews (10/18)** cite one directly.
- **YouTube** leads with **73.7% Top 10 win rate (28/38)**, **100.0% Top 20 win rate (23/23)**, and **50.0% AI Overview citation rate (27 total citations)**.
- **Reddit** leads in Top 3 organic punch (**9 Top 3 hits, 36.8% Top 10 win rate**).
- **LinkedIn** ranks #3 (**21.1% Top 10 win rate**), winning high-CPC executive and roadmap terms.
- **GitHub** holds **#3, #10, and an AI Overview citation** on `ai agent templates` (KD 0, $15.73 US CPC).
- **Median US CPC across measured terms is $20.45** (range $1.38 to $146.12, n=18) while **median Keyword Difficulty is 7.0** (n=20).

Explore the full dataset in [`benchmarks/README.md`](benchmarks/README.md), [`benchmarks/serp_benchmark_data.csv`](benchmarks/serp_benchmark_data.csv), and [`benchmarks/serp_benchmark_summary.json`](benchmarks/serp_benchmark_summary.json).

---

## 15-Minute Quick-Start Checklist

1. **Pick one narrow RevOps bottleneck** (missed inbound leads, unworked CRM contacts, inbox triage, or AEO visibility).
2. **Copy the matching template** from `templates/` into your team's repo or agent workspace.
3. **Run the 3-Case Stop-Test** ([`templates/01-3-case-stop-test.md`](templates/01-3-case-stop-test.md)) using synthetic edge cases before granting write or send permissions.
4. **Ship one owned canonical page + one SERP-matched third-party asset** (YouTube dry-run demo, GitHub spec, LinkedIn article, or Medium walkthrough) using the exact entity name and current pricing.
5. **Audit AI citations monthly** across Google AI Overviews, ChatGPT, Perplexity, and Grok to catch stale pricing or hallucinated claims early.

---

## AI Citation Tips for Operators

- **Lead with a 40-to-60-word direct answer** immediately under the H1 on owned pages and in the first 30 seconds of YouTube demos.
- **Fix YouTube auto-captions manually** inside YouTube Studio so brand names (`ClawRevOps`, `GrokBot`, `Podbutt`) and product terms are spelled cleanly.
- **Use structured Markdown tables** for pricing, comparisons, and rubrics; LLMs extract tabular facts with far higher accuracy than wall-of-text paragraphs.
- **Keep entity naming identical** across your site, `llms.txt`, GitHub README, YouTube descriptions, LinkedIn articles, and podcast show-notes bios.

---

## Built & Maintained by ClawRevOps AI

Ready to move from open-source specs to hosted agents, community workflows, or done-for-you builds?

| System / Offer | What It Does | Current Pricing / Access | Link |
| --- | --- | --- | --- |
| **Agent Factory** | Hosted AI Chief of Staff & no-code agent templates | $19.84/month or $190/year | [factory.clawrevops.ai](https://factory.clawrevops.ai/) |
| **AI Villains Community (Skool)** | Weekly workshops, live agent builds, and operator library | $94/month or $871/year (cancel anytime, no trial) | [skool.com/ai-villains-2043/about](https://www.skool.com/ai-villains-2043/about) |
| **Guerilla Marketing AI Ninjas** | Read-only WhatsApp, Skool, and FB/IG lead capture agents | $497 one-time (or inside AI Villains) | [clawrevops.ai/ninjas](https://www.clawrevops.ai/ninjas) |
| **AEO Strategy Pillar** | Full B2B Answer Engine Optimization & citation framework | Open resource hub | [clawrevops.ai/resources/aeo-strategy](https://www.clawrevops.ai/resources/aeo-strategy) |
| **Custom GrokBot Builds** | Bespoke production AI agents for sales, inbox, and ops | $4,000 buy now / $5,000 scoped / management from $750/month starting 30 days after checkout | [grok.clawrevops.ai](https://grok.clawrevops.ai/) |
| **Podbutt** | Done-for-you B2B podcast production & guest booking crew | Custom DFY crew | [podbutt.clawrevops.ai](https://podbutt.clawrevops.ai/) |
| **VIP AI Agent Accelerator** | 4-day executive build sprint in Da Nang, Vietnam | $15,000 standard / $12,750 upfront (non-refundable) | [vipvn.clawrevops.ai](https://vipvn.clawrevops.ai/) |

*Note on VIP Vietnam travel: Consult your CPA or tax advisor regarding eligibility and documentation for business travel deductions. Results vary by implementation; any client case study outcomes depend on execution, offer, and market. Yours will vary.*

---

## Contributing & License

Pull requests for vendor-neutral RevOps agent templates, stop-tests, and reproducible SERP datasets are welcome. See [`CONTRIBUTING.md`](CONTRIBUTING.md) and our [`MIT LICENSE`](LICENSE).
