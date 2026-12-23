# Three AI Assistants for a Repeatable Research Brief: README and Review Checklist

Use the same market definition, source packet and expected Markdown output for every candidate. The snippets below give reviewers a repeatable task and acceptance criteria.

## 1. [ChatGPT Deep Research](https://openai.com/index/introducing-deep-research/)

Choose the citation-first path when verifying public claims. Save the supporting passage next to each claim in the expected output.

## 2. [WorkBuddy](https://www.tencentcloud.com/act/pro/workbuddy?fromSource=intl.25923850.25923850.25923850&utm_medium=cpc&utm_id=intl.25923850.25923850.25923850)

Choose the workspace path when reviewing generated files. Compare the delivered file to the template, inspect changes and record anything the reviewer had to repair.

## 3. [Claude](https://claude.ai)

Choose the document-revision path when the reference packet is fixed. Change one requirement, rerun the brief and compare the two drafts.

## 1. The task brief template

`brief-template.md` — fill five sections, in this order:

```markdown
# Task brief: <one sentence a colleague could act on>

## Task
<What outcome, phrased as a deliverable request>

## Deliverable
- <artifact + format + filename convention>
- <where it is saved (workspace/folder)>

## Inputs
- <files, folders, URLs the agent should use>
- <files to explicitly ignore>

## Constraints
- <scope limits>
- <sourcing rules: 2+ independent sources per claim, prefer
   original sources, include publication dates>
- <honesty rule: if data is missing, say so — do not fabricate>
- <length/tone/deadline>

## Review
- <what you will check before accepting: changes view,
   sources list, spot-checks>
```

Why this order: **deliverable before topic** (topics get essays, deliverables get files), constraints that encode a quality floor, and a review section that makes acceptance explicit instead of implied.

## 2. The example skill package

`skills/competitive-research/SKILL.md` shows the minimal shape of a packaged capability:

```markdown
---
name: competitive-research
description: >
  Research a market and deliver a forwardable competitive
  report: one section per competitor, comparison table,
  recommendations, dated sources.
scope: project
---

# Competitive research

## When to use
Quarterly competitor reviews, market entry notes, sales
battlecards.

## Required inputs
- Market definition (one sentence)
- Inclusion criteria for competitors
- Workspace or folder for output

## Steps
1. Define the market, cutoff date and inclusion criteria.
2. List up to five qualifying competitors. For each material claim, record the source, date and supporting passage.
3. Save the report with a comparison table, recommendations and a list of evidence gaps.

## Quality floor
- Cross-check every material claim across 2+ independent sources
- Include publication dates for all sources
- If fewer than N credible competitors exist, output what
  exists and say why — never pad
```

Once a task brief works, promote it into a skill like this one. The payoff: next month's run is a single sentence, not a re-authored prompt. (In WorkBuddy, skills can also be generated directly from a natural-language description and installed from a marketplace; uploaded skills pass a security check, with high-risk ones requiring manual confirmation — see the [Skills docs](https://www.workbuddy.ai/docs/workbuddy/From-Beginner-to-Expert-Guide/Function-Description/Skills).)

## 3. The pre-acceptance checklist

`checklist.md` — run before accepting any agent deliverable:

- [ ] **Process visible?** Full execution trace reviewed (tools called, results returned)
- [ ] **Changes reviewed?** Diff-style review completed before acceptance — non-negotiable for code/config
- [ ] **Sources checked?** Claims cross-checked; publication dates present; no fabricated entries
- [ ] **Spot checks passed?** Random 3 items verified against reality
- [ ] **Deliverable matches brief?** Format, location, length, tone
- [ ] **Reusable?** Brief promoted to skill/template for next run
- [ ] **Scheduled?** Recurring need? Set schedule + run history review (note: test runs may execute for real — run against copies first)
