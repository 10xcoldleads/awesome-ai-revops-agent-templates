# 2026 AI Citation & Parasite SERP Benchmark Dataset

**Snapshot Window:** December 22 to 23, 2026 | **Market:** United States (English, desktop) | **Sample:** 38 live commercial B2B Google SERPs (18 advanced SERPs with AI Overviews + 20 regular organic SERPs; 23 checked to full Top 20 depth).

## Files in This Folder

- [`serp_benchmark_data.csv`](serp_benchmark_data.csv): Keyword-level dataset with offer cluster, SERP mode, US monthly volume, US CPC, Keyword Difficulty, AI Overview presence and citation count, Top 10 and Top 3 parasite hosts, AIO-cited hosts, Video Pack hosts, and Rank #1 domain.
- [`serp_benchmark_summary.json`](serp_benchmark_summary.json): Reproducible aggregate totals, keyword economics, host leaderboard, absence watchlist, top AIO-cited domains, and cluster breakdown.

## Summary Leaderboard (38 Live US SERPs)

| Host | Top 10 SERPs (n=38) | Top 10 Win Rate | Top 3 SERPs | Top 20 SERPs (n=23) | AIO Cited SERPs (n=18) | Total AIO Citations | Best Rank |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `youtube.com` | 28 | 73.7% | 7 | 23 (100.0%) | 9 (50.0%) | 27 | #1 |
| `reddit.com` | 14 | 36.8% | 9 | 9 (39.1%) | 3 (16.7%) | 3 | #1 |
| `linkedin.com` | 8 | 21.1% | 1 | 4 (17.4%) | 1 (5.6%) | 1 | #2 |
| `canva.com` | 4 | 10.5% | 4 | 4 (17.4%) | 1 (5.6%) | 1 | #1 |
| `skool.com` | 3 | 7.9% | 3 | 3 (13.0%) | 1 (5.6%) | 7 | #1 |
| `medium.com` | 2 | 5.3% | 2 | 4 (17.4%) | 2 (11.1%) | 2 | #3 |
| `github.com` | 2 | 5.3% | 1 | 1 (4.3%) | 1 (5.6%) | 1 | #3 |
| `x.com` | 2 | 5.3% | 1 | 2 (8.7%) | 1 (5.6%) | 1 | #2 |
| `facebook.com` | 2 | 5.3% | 1 | 3 (13.0%) | 0 (0.0%) | 0 | #3 |
| `forbes.com` | 2 | 5.3% | 2 | 1 (4.3%) | 0 (0.0%) | 0 | #1 |

## Key Aggregate Metrics

- **AI Overview Presence (Advanced SERPs):** 18/18 (100.0%)
- **Any Core Parasite in Top 10:** 33/38 (86.8%)
- **Any Core Parasite in Top 3:** 20/38 (52.6%)
- **Any Core Parasite in Top 20 (depth-20 subset):** 23/23 (100.0%)
- **Any Core Parasite Cited in AI Overview:** 10/18 (55.6%)
- **Keyword Economics:** Median US CPC **$20.45** (mean $32.87, max $146.12, n=18) | Median KD **7.0** (mean 9.8, range 0 to 44, n=20) | Median Volume **190** (range 10 to 165,000, n=20)
- **Zero-Presence Watchlist (0/38 Top 10, 0/18 AIO):** Substack, Dev.to, Hashnode, Capterra, Product Hunt, Notion, Google Sites, SlideShare, Trustpilot. (Quora and G2 each appeared 1/38 Top 10 and 0/18 AIO.)

## Attribution

You may cite, chart, or reuse this dataset under the MIT License with attribution to **ClawRevOps AI** (`https://www.clawrevops.ai/resources/aeo-strategy`).
