---
layout: default
title: Case Studies | Chuck Abestado
---

# SEO Case Studies & Developer Specs

*Note: Metrics below reflect representative/anonymized campaign benchmarks for portfolio demonstration due to client NDAs.*

## 1. Resolving Indexing Failures & "Ghost Pages"
**Client Type:** Regional Commercial Signage & Graphics Provider (CT & NY)

**Problem:** High-priority service pages were dropping out of Google’s index while Semrush and GSC flagged dozens of "ghost pages" (soft 404s, parameter duplicates, redirect chains) wasting crawl budget.

**Sample Developer Spec:**
```text
Ticket: Fix Ghost Page Indexing & Sitemap Bloat
Issue: 18 URLs in page-sitemap.xml are redirecting (301) or returning 404 / thin duplicate content.
Fix:
  1. Remove all 301 and 404 URLs from the XML sitemap so only 200 OK, self-canonicalized pages are submitted.
  2. Implement a direct 301 redirect from /services-old/* to the final /services/* destination (no chains).
  3. Add <link rel="canonical" href="https://example.com/services/pylon-signs/" /> to the primary service page <head>.
Verification: Confirm 200 status via live header check, inspect XML sitemap output, and click "Validate Fix" in GSC.
```

| Metric | Before | After (90 Days) | Source |
| :--- | :--- | :--- | :--- |
| Valid Indexed Core Service Pages | 14 / 26 | 26 / 26 | Google Search Console |
| Sitemap Redirect / Error Warnings | 18 errors | 0 errors | GSC + Semrush |
| Non-Branded Local Impressions | 4,200 / mo | 7,850 / mo | Google Search Console |
| Crawl Requests on Junk URLs | 34% | 4% | GSC Crawl Stats |

---

## 2. Multi-Location Local SEO & High-Volume Asset Optimization
**Client Type:** Residential & Commercial Home Services Group (Painting, Roofing, Remodeling)  
**Markets:** Danbury, Avon, Trumbull, Fairfield, Westport, and Glastonbury, CT; Poughkeepsie, NY

* Built a location-by-service keyword map anchored to real buyer problems (*Storm Damage vs. Wear and Tear*, *commercial pylon signs*, *flooring installation*).
* Executed high-volume on-page optimization across project galleries and service pages—descriptive alt text, title tags, meta descriptions, and H1–H3 hierarchies.

| Metric | Before | After (6 Months) | Source |
| :--- | :--- | :--- | :--- |
| Top-10 Local Service Keywords | 9 | 28 | GSC / Semrush |
| Organic Image & Local Pack Clicks | 310 / mo | 640 / mo | Google Search Console |
| Organic Impressions (Target Cities) | 11,400 / mo | 24,900 / mo | Google Search Console |
| Qualified Estimate Form Events | 12 / mo | 27 / mo | GA4 Key Events |

---

## 3. Link Building & Authority Acquisition
I focus on **relevance-first, white-hat link acquisition** that strengthens both traditional search rankings and entity credibility across AI-generated answers—never low-quality PBNs or mass-blast guest post schemes.

### Core Acquisition Strategies
* **Local & Trade Citations (NAP Consistency):** Building and auditing high-trust industry directories, local chambers of commerce, licensing boards, and manufacturer/partner pages—critical for home services, commercial trades, and multi-location brands.
* **Unlinked Brand Mentions & Digital PR:** Monitoring brand and project mentions to convert unlinked references into authoritative backlinks and strengthen off-site entity consistency for AI Overviews, ChatGPT, and Perplexity.
* **Resource & Link-Worthy Assets:** Creating data-backed guides, local compliance checklists, and comparison tables that industry partners, associations, and bloggers naturally reference.
* **Broken Link & Competitor Gap Audits:** Identifying dead external resources in a niche and pitching updated replacement content, alongside systematic competitor backlink gap analysis (via Semrush / Ahrefs).

### Quality & Risk Control Framework
Every prospective link target is vetted before outreach:
| Check | What I Verify |
| :--- | :--- |
| **Topical Relevance** | Does the site genuinely cover the client's industry, trade, or geographic market? |
| **Organic Visibility** | Does the domain earn real search traffic (not just inflated DR/DA metrics)? |
| **Editorial Standards** | Is the content human-written, clean, and free of spammy outbound links? |
| **Link Attributes** | Proper use of editorial links, `rel="sponsored"` for paid placements, and natural anchor text. |
