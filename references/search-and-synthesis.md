# Search and Synthesis

Use this reference for search strategy, evidence ledgers, and the default evidence-brief format.

## Search Strategy

1. Translate the question into 2-5 precise search concepts: topic, population or domain, outcome, geography, and date range.
2. Search Chinese sources first when the topic has Chinese jurisdiction, Chinese policy, local institutions, or likely Chinese official documents.
3. Search English sources when the topic is global, academic, technical, standards-based, or when Chinese sources are incomplete.
4. Use site-limited searches when possible:
   - Government and regulators: `site:gov.cn`, `site:*.gov`, specific agency domains.
   - Standards and professional bodies: official domain plus standard number or title.
   - Academic literature: PubMed, Crossref, DOI pages, journal pages, university repositories, arXiv or SSRN when preprints are acceptable.
   - Technical projects: official docs, GitHub organization repositories, release notes, governance pages, standards/specification pages.
5. Prefer primary sources. Use secondary summaries only to discover primary sources.
6. For current facts, compare source dates and use the latest authoritative update.

## Evidence Ledger

Track sources before writing:

```markdown
| Source | Type | Date | Claim supported | Reliability notes | Limitations |
| --- | --- | --- | --- | --- | --- |
| Title / institution | Official fact / literature / standard / database | YYYY-MM-DD or unknown | Specific claim | Why acceptable | Scope, bias, age, sample, jurisdiction |
```

Do not include the full ledger in the final answer unless it helps the user. Use it to keep citations disciplined.

## Synthesis Rules

- Lead with the answer, not the search process.
- Separate directly supported conclusions from limited inference.
- When sources disagree, describe the disagreement and why one source is more applicable.
- Do not average claims from sources with different definitions, jurisdictions, or time periods.
- For company, product, or project official websites, label statements as official facts, official positions, or interested claims.
- If the user asks for recommendations, tie each recommendation to evidence strength and applicability.

## Default Evidence Brief

```markdown
**结论**
用 1-3 句话回答问题，并标注置信度：高 / 中 / 低。

**证据等级**
说明整体证据为什么是高 / 中 / 低；点明是否主要依赖官方事实、独立第三方证据、同行评审文献或有限推断。

**关键证据**
- 来源标题或机构（来源类型，日期）：该来源支持的具体结论；局限。链接。
- 来源标题或机构（来源类型，日期）：该来源支持的具体结论；局限。链接。

**分歧与不确定性**
列出范围限制、来源之间的冲突、样本/地区/时间差异、未验证的官方自述或缺失证据。

**有限推断**
只有在需要填补小缺口时使用。明确写出“这是低置信度推断”，并说明还需要什么来源确认。
```

## Failure Mode

If no acceptable source is found, answer:

```markdown
没有找到足够高可信来源支持一个稳健结论。

已尝试的路径：
- ...

可确认的信息：
- ...

仍需的来源：
- ...
```
