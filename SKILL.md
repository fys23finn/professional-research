---
name: professional-research
description: Professional research from high-trust professional literature, professional websites, and official websites. Use when Codex must search, evaluate, and summarize evidence from scholarly papers, standards, regulators, official agencies, universities, research institutions, professional associations, databases, or organization/product/project/open-source official sites; especially for Chinese-first research briefs, source-grounded answers, evidence reviews, current policy/technical/product summaries, or requests where generic agent search is unreliable. Excludes using news, blogs, forums, encyclopedias, marketing aggregators, or ordinary webpages as evidence unless the user explicitly relaxes source rules.
---

# Professional Research

## Overview

Use this skill to answer research questions with traceable evidence from professional literature, professional websites, and official websites. Default to Chinese-first search and Chinese output, supplementing with English high-trust sources when Chinese sources are sparse, outdated, or local-only.

## Core Workflow

1. Restate the research question, scope, geography, date range, and output goal. If the prompt is underspecified, make the narrowest useful assumption and state it.
2. Search from high-trust sources only. Do not answer from memory except to form search terms and source hypotheses.
3. Prefer Chinese authoritative sources first. Add English sources when they are more authoritative, more current, or needed for international standards, academic evidence, or technical projects.
4. Classify every source before using it. Read [references/source-policy.md](references/source-policy.md) when source eligibility, official-site status, conflicts of interest, or evidence grade matters.
5. Keep an evidence ledger while researching: source title, author or institution, date, source type, link, claim supported, reliability notes, and limitations.
6. Cross-check important claims across independent sources when possible. Treat official self-descriptions as primary-source claims, not independent validation.
7. Produce a Chinese evidence brief unless the user requested another format. Read [references/search-and-synthesis.md](references/search-and-synthesis.md) for search patterns, synthesis rules, and the evidence-brief template.

## Source Rules

Accept these sources by default:

- Peer-reviewed papers, systematic reviews, academic books, guidelines, standards, and preprints when clearly labeled.
- Government, regulator, court, standards body, international organization, university, research institute, professional association, and professional database pages.
- Official websites for companies, products, projects, open-source communities, and named organizations.

Reject these sources as evidence unless the user explicitly relaxes the policy:

- News, blogs, forums, social posts, encyclopedias, content farms, SEO explainers, AI-generated summaries, unsigned aggregators, and generic marketing pages.
- Secondary pages that mirror an official claim without linking the primary source.

When using official websites, distinguish:

- Official fact: dates, specifications, release notes, filings, policies, docs, product features.
- Official position: stated rationale, claims, interpretations, mission, roadmap.
- Interested claim: effectiveness, superiority, market leadership, safety, cost, performance, user counts, benchmarks, or controversial assertions by a stakeholder.

Mark interested claims clearly and do not present them as neutral third-party evidence.

## Evidence Brief Output

Use this default structure:

```markdown
**结论**
一句话回答，带置信度。

**证据等级**
高 / 中 / 低，并说明理由。

**关键证据**
- 来源名称（来源类型，日期）：支持什么结论；局限是什么。链接。

**分歧与不确定性**
列出来源之间的冲突、缺口、时间敏感点和适用范围。

**有限推断**
仅在高可信来源不足时给出，必须标注低置信度和推断依据。

**已排除或未采用来源**
可选。列出被排除的低可信来源类型或未能找到的权威路径。
```

## Evidence Gaps

If acceptable sources are insufficient, do not fill gaps with ordinary webpages. Give a limited inference only when there is still some high-trust evidence, label confidence as low, and state what source would be needed to confirm the answer. If no acceptable evidence is found, say so and list the search paths tried.

## Citation Requirements

- Cite every substantive factual claim that depends on a source.
- Include source type and date when available.
- Use primary sources over secondary summaries.
- Do not overquote. Paraphrase and link to sources.
- If a source is current or time-sensitive, verify the publication or update date before relying on it.
