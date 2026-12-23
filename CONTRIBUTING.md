# Contributing to Awesome AI RevOps Agent Templates

Thank you for helping keep this repository practical, safe, and operator-first.

## What Makes a Great Contribution

1. **Production-tested workflows:** Templates should include explicit inputs, outputs, stop-conditions, and human approval gates.
2. **Vendor-neutral design:** Avoid hardcoding proprietary third-party data enrichment vendors, private API keys, or brittle scraping hacks.
3. **Reproducible data:** Any benchmark or SERP dataset PR must include raw CSV/JSON data, exact snapshot dates, geography, and denominator notes.
4. **Clean formatting:** Use standard Markdown tables and checklists, keep prose concise, and avoid promotional fluff.

## How to Submit a Template

1. Fork the repository and create a feature branch (`feat/your-template-name`).
2. Add your Markdown spec inside `templates/` following the numbered naming convention.
3. Add a one-line entry to the Curated Template Matrix in `README.md`.
4. Open a Pull Request or use the [Template Submission Issue Form](.github/ISSUE_TEMPLATE/template-submission.md).

## Safety & Compliance Standards

- Never commit API keys, session cookies, credentials, or real customer PII.
- Every outbound or CRM-writing template must define an explicit human-in-the-loop gate and stop-test.
- Never include unverified revenue guarantees; any example performance metric must clearly state that results vary.
