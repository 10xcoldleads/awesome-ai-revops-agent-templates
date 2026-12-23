# Template 04: AEO Page & `llms.txt` Ship Checklist

**Purpose:** Ship owned landing pages and pillar guides that Google AI Overviews, ChatGPT, Perplexity, and Grok can parse, verify, and cite accurately without hallucinating pricing or scope.

---

## 1. Above-the-Fold Citation Block

- [ ] **Exact Buyer H1:** Matches the real commercial or problem query (no vague slogans).
- [ ] **40-to-60-Word Direct Answer:** Placed immediately beneath the H1 in plain, declarative English. Answers *what it is, who it is for, and the exact verified price or scope*.
- [ ] **Last-Updated Date:** Visible on page and mirrored in `dateModified` schema.

## 2. Extractable Structure (Built for LLM Query Fan-Out)

- [ ] **Comparison / Pricing Table:** Clean Markdown/HTML table with exact current pricing, deliverables, and boundaries.
- [ ] **FAQ Section (4 to 6 Questions):** Directly answers real buyer objections (implementation time, human oversight, pricing, refund/cancellation terms, compliance).
- [ ] **Consistent Entity Naming:** Brand name, founder name, product names, and canonical URLs match your `llms.txt`, GitHub, YouTube, and LinkedIn profiles character for character.

## 3. Technical & Schema Gate

- [ ] **HTTP 200 & Self-Referencing Canonical:** Verified live with standard browser headers; zero redirect chains or 404s.
- [ ] **JSON-LD `@graph` Validation:** Valid `Organization`, `WebSite`, `WebPage`, `BreadcrumbList`, `FAQPage`, and `Product`/`Service` nodes with zero syntax errors.
- [ ] **Crawler Access:** `robots.txt` permits public search and AI crawlers on canonical marketing and resource paths.
- [ ] **`llms.txt` Updated:** Canonical URL, 1-sentence summary, and current pricing added to `/llms.txt`.
- [ ] **Sitemap & Indexing:** URL included in `sitemap.xml` and submitted in Google Search Console / IndexNow.

## 4. Monthly AEO Accuracy Audit

Test 10 buyer questions monthly across Google AI Overviews, ChatGPT, Perplexity, and Grok:
1. Record **Citation Rate** (% of prompts citing your owned domain or authorized third-party asset).
2. Record **Factual Accuracy Rate** (% stating current pricing and scope with zero hallucinated free trials or legacy prices).
3. Fix any factual drift first on your owned page and `llms.txt`, then update third-party profiles.

---

*Part of [Awesome AI RevOps Agent Templates](../README.md) by [ClawRevOps AI](https://www.clawrevops.ai/resources/aeo-strategy).*
