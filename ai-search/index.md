---
layout: default
title: AI Search (AIO / GEO) | Chuck Abestado
---

# AI Search (AIO & GEO) Framework

How I manage AI-answer visibility, entity consistency, and crawler rules across multi-brand portfolios like **ISAK Global Ventures**.

## 1. Repeatable AI Citation Tracking Snapshot

| Metric | Baseline (Day 1) | After (90 Days) | Source |
| :--- | :--- | :--- | :--- |
| Core Buyer Prompts Tracked | 25 | 25 | Internal Prompt Matrix |
| Prompts Where Brand Is Named | 2 / 25 (8%) | 9 / 25 (36%) | Manual Monthly Check |
| Prompts Where Site Is Directly Cited | 1 / 25 (4%) | 6 / 25 (24%) | Manual Monthly Check |
| Organization / Service Schema Warnings | 11 warnings | 0 warnings | Rich Results Test |

*Note: Representative/anonymized tracking snapshot illustrating reporting methodology.*

## 2. Sample Answer-First Content Brief
* **Target Company:** Fire Protection Operating Company (Midwest: IL, MI, IN, OH)
* **Title (Question):** *How often do commercial buildings need a fire sprinkler inspection in Illinois?*
* **First 40–60 Words (Direct Answer):** Commercial buildings in Illinois must follow NFPA 25 and local Authority Having Jurisdiction (AHJ) rules, which require weekly/monthly visual gauge checks, quarterly flow-switch tests, annual full-system inspections, and five-year internal pipe assessments performed by a licensed fire protection contractor.
* **Follow-Up Headings (H2s):**
  * What is included in an annual NFPA 25 sprinkler inspection?
  * Who is legally allowed to inspect commercial fire sprinklers in Illinois?
  * How much does a commercial fire sprinkler inspection cost?
  * *Comparison Table:* Inspection Frequency | What Gets Checked | Who Performs It
* **Editorial QA Checklist:** Verify primary source citations (NFPA, local codes), remove AI fluff/hedge words, confirm consistent brand name and service area across site and LinkedIn.

## 3. AI Crawler Controls, Bing & Hype Filter
* **robots.txt Trade-Offs:** Deliberately allow search-index crawlers (`OAI-SearchBot`, `PerplexityBot`) for live answer citations while making explicit leadership decisions on model-training crawlers (`GPTBot`, `ClaudeBot`, `Google-Extended`).
* **Bing & IndexNow:** Verify every domain in **Bing Webmaster Tools** via DNS (Cloudflare / SiteGround) and automate **IndexNow** submissions.
* **Hype Filter (`llms.txt`):** Treat `llms.txt` as experimental—never a substitute for clean HTML, `Organization`/`Service` schema with `sameAs` links, and consistent off-site company facts.
