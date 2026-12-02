# seo-os

An operating model for running SEO and AEO (AI search) work with Claude Code: **nine specialised agents, a fixed pipeline, hard rules and a backlog that records results.**

This repo describes the model so you can rebuild it for your own site. It does not contain a company's agent files or data.

The architecture idea (agents decide what and when, skills decide how) is inspired by [tarekcxl/ai-seo-system](https://github.com/tarekcxl/ai-seo-system). Everything here is written from scratch for a multi-language, CMS-driven site.

## Goal

Organic growth that produces **revenue**, not lead volume or vanity impressions:

- visibility in Google and in AI answers (ChatGPT, Copilot, Perplexity, AI Overviews, Gemini)
- AI citations and AI-referred leads, measured as their own source
- conversion on pages that already get impressions

## Layout

```
your-seo-os/
  CLAUDE.md          rules and pipeline (the "constitution")
  context/           facts every agent needs (ICP, markets, pricing source, pitfalls)
  .claude/agents/    9 agents: decide WHAT and WHEN
  .claude/skills/    skills: define HOW (analyse, prioritise, brief, evaluate)
  workflows/
    analyses/  briefs/  drafts/  evaluations/  reports/  backups/
```

File names in `workflows/`: `YYYY-MM-DD_<subject>.md`.

## The nine agents

| # | Agent | Does | Delivers |
|---|---|---|---|
| 1 | analyst | Search Console, Bing, AI-referral data, conversational queries | Opportunity list with data |
| 2 | technical analyst | Schema drift, indexing, AI-crawler reachability, hreflang | Technical issues |
| 3 | competitor analyst | SERP and AI citations, competitor sitemaps, fan-out gaps | Gap analysis |
| 4 | content strategist | Cross-reference signals, map to intent | Brief |
| 5 | project manager | Score, prioritise, keep the backlog | Backlog records |
| 6 | writer | New pages and posts using your build skills | Draft |
| 7 | optimizer | Improve existing pages, roll out to other languages | Draft or patch |
| 8 | evaluator | Facts, schema vs visible text, tone, E-E-A-T | Go / no-go |
| 9 | reporter | Weekly report, measurements at 4, 8 and 12 weeks | Report |

Not every task runs the whole pipeline. A single CTR fix might be 1 → 7 → 8 → 5. **Step 8 is never skipped before something goes live.**

## Hard rules

Details in [`docs/hard-rules.md`](docs/hard-rules.md). The short version:

1. Verify live before you claim anything
2. Test AI-facing assets with an AI-crawler user agent, not a browser
3. Roll content changes out to every language, written natively
4. Facts (prices, plans) come from one source of truth
5. Visible FAQ and FAQ schema are generated from the same Q&A list
6. Publish only after explicit approval, with a backup first and a read-back after
7. A topic seen in two or more signal sources gets priority
8. No generic advice: every insight has a URL, a metric, an action and a success measure

## Weekly rhythm

| Day | Block |
|---|---|
| Mon | Weekly analysis, then backlog update |
| Tue | Support-ticket radar |
| Wed | Backlog work: briefs, KB enrichment, FAQ rollouts |
| Fri | Review: measure projects that are due, write the weekly report |

## Backlog

A shared table with one record per project. Fields in [`templates/backlog-record.md`](templates/backlog-record.md). The key discipline: **every record gets a `result` filled in at 4, 8 or 12 weeks**, otherwise you never learn what worked.

## Output standard

- Short, tables over prose
- Every analysis ends with: **what we found, what to do, how to measure, when to measure**
- Results are written to `workflows/`, the chat gets the core plus the file path
- Progressive disclosure: load only the agent, skill and reference the task needs

## Related repos

[sitemap-radar](https://github.com/joostlorie-wq/sitemap-radar) · [fanout-content-mapping](https://github.com/joostlorie-wq/fanout-content-mapping) · [aeo-toolkit](https://github.com/joostlorie-wq/aeo-toolkit) · [ticket-radar](https://github.com/joostlorie-wq/ticket-radar) · [sales-call-insights](https://github.com/joostlorie-wq/sales-call-insights)
