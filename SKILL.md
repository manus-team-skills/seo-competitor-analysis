---
name: seo-competitor-analysis
description: Create simplified, target-first SEO organic competitor reports modeled on the approved hix.ai report style. Use for `/seo-competitor-analysis`, simplified SEO reports, organic visibility diagnosis, country traffic trend reports, Ahrefs/Semrush/Similarweb/GSC organic data analysis, page-type SEO analysis, branded versus non-branded keyword review, backlink-supported SEO recovery plans, and 90-day SEO priority reports. Always generate supporting charts from normalized data before writing the report.
---

# SEO Competitor Analysis

Create **simplified, evidence-led SEO reports** that read like the approved hix.ai example: direct, target-first, concise, and action-oriented. The goal is not to display every export; it is to explain what changed, where traffic depends, what the evidence supports, and what the client should do next.

If more style guidance is needed, read `references/style_example_hix_ai.md`. If normalizing chart input files, read `references/data_dictionary.md`.

## Core Output Standard

Write the final deliverable as a polished Markdown report unless the user asks for another format. Use complete paragraphs, clear tables, and chart images embedded with Markdown image syntax. Use numeric reference-style citations for all tool exports, public pages, and derived analysis files.

Do not make unsupported causal claims. Use phrasing such as **“the data shows,” “the available data cannot confirm,” “the immediate action is,”** and **“this should be validated in first-party analytics.”** Avoid saying a change happened “because” of an algorithm update, content issue, or link activity unless the data directly proves it.

## Mandatory Workflow

1. **Collect source data.** Pull the best available organic search data from Ahrefs, Semrush, Similarweb, GSC, GA4, sitemap/robots.txt, and public pages depending on user access. If the user specifically asks to use Ahrefs, prioritize Ahrefs exports and state where other data is unavailable or only directional.
2. **Normalize analysis tables.** Save CSV files in the project directory using the names in `references/data_dictionary.md` whenever possible.
3. **Generate charts before writing.** Run:

```bash
python /home/ubuntu/skills/seo-competitor-analysis/scripts/generate_seo_charts.py \
  --project-dir /path/to/project \
  --output-dir /path/to/project/charts \
  --title "target.com"
```

4. **Use the chart manifest.** Review `/path/to/project/charts/asset_manifest.md` and embed relevant chart snippets in the final report. If a critical chart cannot be generated, add an explicit data limitation instead of inventing values.
5. **Write the report.** Follow the v3 report structure below. Preserve the hix.ai example’s direct narrative style.
6. **Validate assets before delivery.** Run:

```bash
python /home/ubuntu/skills/seo-competitor-analysis/scripts/validate_report_assets.py \
  --report /path/to/project/final_report.md \
  --charts-dir /path/to/project/charts
```

Use `--allow-missing-critical` only when missing critical charts are explicitly explained in the report.

## Standard Report Structure

Use this structure by default. Rename sections only when the user’s request clearly requires it.

```markdown
# Simplified SEO Report: [target.com]

**Prepared by:** Manus AI  
**Date:** [Month Day, Year]  
**Primary data sources:** [Ahrefs/Semrush/Similarweb/GSC/GA4/public crawl/sitemap]

## Executive Narrative

[Paragraph 1: state the main trend and the most important business implication. Keep it concise, numeric, and direct.]

[Paragraph 2: state what the site depends on, what changed, and the recommended operating posture.]

![Global organic trend](charts/global_organic_trend.png)

---

# Part 1: Organic Search Performance

## 1. Business Context and SEO Footprint
## 2. Page Type Analysis: Where Organic Demand Lands
## 3. Organic Visibility by Country
## 4. Traffic Trend: Is Organic Search Growing or Declining?
## 5. Branded vs Non-Branded Search

---

# Part 2: Backlink Strategy Evidence

## 6. Backlinks: Is [target] Building Links for SEO Growth?

---

# Part 3: What Should [target] Do Next?

## 7. Root Cause and Strategic Priorities
## 8. 90-Day Plan
## Final Verdict

---

## References
```

## Section Writing Rules

Open most sections with a **bold finding sentence** that answers the section title. Follow with one or two evidence paragraphs. Keep each section focused on interpretation rather than metric listing.

For the Executive Narrative, write two compact paragraphs. The first paragraph should name the main organic trend and size it. The second should explain what the site currently depends on and whether the next move is recovery, protection, expansion, or validation.

For Page Type Analysis, classify landing pages by meaningful SEO intent, not just URL folder. Typical clusters include model/chat access, AI writing, AI detection/humanizer, AI media, homework/study, translation, tools/templates, hubs/blog, homepage/brand, apps, pricing, and support. Include a table with page type, evidence, traffic/click share where available, and interpretation.

For Country Visibility, compare country-level traffic and keyword footprint where possible. If only a current snapshot exists, do not imply trend. If trend data exists, state whether each priority market ended higher or lower than it started.

For Branded vs Non-Branded Search, report both keyword count and click/traffic weight. The key question is whether non-branded breadth has become non-branded click strength.

For Backlinks, answer whether the domain is actively building links for SEO growth, whether the pattern is natural, PR-led, SEO-team-led, or potentially spammy, and what strategy is visible from the last 6-12 months of link evidence. This section must not be a metric dump. It must open with the main verdict, then use a finding → evidence → insight flow to interpret link quality, anchor intent, destination-page targeting, country/language focus, and recent monthly growth drivers.

For Root Cause and Strategic Priorities, avoid unsupported root-cause claims. Frame the section as **the clearest operational diagnosis supported by the data**. Use a table with Priority, What to do, Evidence behind it, Why it matters, and Success signal.

For the 90-Day Plan, use three time windows: Days 0-30, Days 31-60, and Days 61-90. Each row should describe a focus and concrete actions.

## Backlink Strategy Analysis Standard

Use this standard for `## 6. Backlinks: Is [target] Building Links for SEO Growth?`. Start the section by telling the reader whether the domain appears to be actively building links for SEO, passively earning brand/PR links, or showing no clear backlink strategy. Then answer the strategic questions below in a narrative sequence. The section must rely only on backlink-analysis evidence and must avoid unsupported accusations; use wording such as **“suggests,” “is consistent with,” “does not prove,”** and **“requires manual link-quality review”** when classifying intent or risk.

| Question to answer | Evidence to use | Required interpretation |
|---|---|---|
| Are they acquiring high-quality links, low-quality links, or high quantity with weak quality? | Referring-domain authority/DR distribution, source domain quality buckets, link-type mix, spam/TLD patterns, source-language mix, and top source pages. | State whether quality appears durable, mixed, low-quality, or suspicious. Do not call it black-hat unless the backlink evidence clearly supports manipulative patterns. |
| Is the backlink building natural or spammy? | Link velocity, new/lost referring domains, anchor distribution, destination mix, repeated source footprints, source geography/language, and quality distribution. | Explain whether the pattern is consistent with natural PR/brand recognition, deliberate SEO link building, scaled low-quality acquisition, or a mixed pattern. |
| Do they have a backlink strategy? | Consistent growth over time, concentration of new links to money pages, non-branded anchor use, repeated page-type targets, and market/language focus. | State the visible strategy plainly. If the data is inconclusive, say no clear strategy is visible rather than inventing one. |
| What was their strategy in the last 12 months? | Monthly referring-domain growth, strongest growth months, top pages that gained links in those months, anchor mix, and page-type destination mix. | Describe what they focused on: homepage/brand PR, feature/tool pages, templates, blog/hub content, comparison pages, or other SEO landing pages. |
| What does anchor text imply? | Branded, URL, generic, topical non-branded, exact/partial-match commercial anchors. | If anchors are mostly branded/URL/generic, interpret the pattern as more likely PR, brand recognition, citations, or natural mentions. If non-branded or commercial anchors are material, interpret it as more consistent with SEO-team link building to rankings or money pages. |
| What does destination-page distribution imply? | Backlinks to homepage versus feature/tool pages, blog/hub pages, templates, comparison pages, app pages, pricing, or other page types. | If homepage dominates, explain that it is more consistent with PR, brand, or natural citations. If feature/tool/comparison/template pages receive a material share of new links, explain that it is more consistent with SEO-led link acquisition. |
| Which country or market are they focused on? | Source country where available, source TLD, source language, and target-market page language. | Identify whether backlink acquisition is US/English/global, country-specific, multilingual, or unclear. Distinguish TLD/language proxy evidence from confirmed country data. |
| Which recent month drove growth, and which pages gained links? | Last 6-month monthly new referring-domain table and strongest-month page growth table. | Name the strongest month and the pages or page types that benefited. Explain what that says about the strategy in that period. |

Write this section as a concise strategic diagnosis. A strong backlink section should normally include four compact parts: **main finding**, **quality and risk**, **strategy and intent**, and **recent growth focus**. Use at least one table when it clarifies the evidence, but keep the interpretation in paragraphs. The reader should finish the section understanding whether backlinks are being built for SEO, whether the approach is natural or risky, what page types are being pushed, what market is being targeted, and what changed recently.

## Mandatory Charts and Graphs

Generate and embed every chart supported by the available data. The report should normally include at least three charts, and stronger reports include five or more.

| Chart | Default filename | Use when |
|---|---|---|
| Global organic trend | `global_organic_trend.png` | Any traffic trend data exists. Place immediately after Executive Narrative. |
| Top countries | `top_countries_bar.png` | Country-level traffic snapshot exists. |
| Country trend | `country_trend.png` | Country-level history exists. |
| Page type distribution | `page_type_traffic_bar.png` | Landing pages can be grouped by page type. |
| Top landing pages | `top_landing_pages_bar.png` | Page-level traffic/click data exists. |
| Branded vs non-branded | `branded_nonbranded_comparison.png` | Keyword brand classification exists. |
| Largest page losses | `largest_page_losses_bar.png` | Six-month page loss data exists. |
| Largest keyword losses | `largest_keyword_losses_bar.png` | Six-month keyword loss data exists. |
| Backlink anchor mix | `backlink_anchor_mix_bar.png` | Anchor text classification exists. |
| Backlink destination mix | `backlink_destination_mix_bar.png` | Backlink destination page-type data exists. |
| Backlink monthly growth | `backlink_monthly_growth.png` | Last 6-12 months of new/lost referring-domain or backlink growth data exists. |
| Strongest-month backlink target pages | `backlink_growth_pages_bar.png` | Page-level link acquisition data exists for the strongest recent growth month. |
| Backlink country or TLD focus | `backlink_country_focus_bar.png` | Source country or source TLD proxy data exists. |
| Backlink language focus | `backlink_language_focus_bar.png` | Source-language or language-proxy data exists. |

If the chart script cannot create a mandatory chart because an input file is missing, include a plain-language limitation in the relevant section and cite the chart manifest or analysis note.

## Citation and Evidence Rules

Cite every dataset, export, public page, and analysis file using numeric reference-style Markdown citations. Treat derived analysis files as sources when they contain calculations, classifications, or normalized data. Example:

```markdown
Global estimated organic search traffic declined 50.8% across the measured period.[1] [2]

## References

[1]: tables/semrush_top20_countries.csv "Semrush country and rank-history exports, collected YYYY-MM-DD"
[2]: tables/similarweb_total_visits_6m.csv "Similarweb traffic-source exports, collected YYYY-MM-DD"
```

Never cite tool screenshots or browser observations vaguely. Save key findings to notes, CSVs, or Markdown analysis files, then cite those files in References.

## Deliverable Package

Attach the final Markdown report first. Also attach a package containing charts, normalized CSVs, analysis notes, sitemap/robots evidence, and the chart asset manifest. Do not convert to PDF unless the user explicitly requests it.

## Quality Checklist

Before delivery, confirm that:

1. The report uses the v3 structure or explains why it was adapted.
2. The opening narrative states the main trend and action posture without fluff.
3. All major claims are backed by citations.
4. Charts were generated by `generate_seo_charts.py` where source data exists.
5. The final report passes `validate_report_assets.py`, or any missing chart categories are explicitly documented.
6. The Backlink Analysis section answers link quality, natural vs SEO-led or spammy pattern, visible strategy, anchor intent, destination-page targeting, country/language focus, strongest recent growth month, and pages that gained links in that month.
7. Backlink conclusions are framed as evidence-backed interpretation, not accusations; only use black-hat or spam language when the backlink data clearly supports that risk.
8. Recommendations are prioritized and tied to evidence, not generic SEO advice.
9. The final verdict tells the user what to do next in plain language.
