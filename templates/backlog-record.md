# Backlog record

One record per project.

| Field | Meaning |
|---|---|
| `title` | Short, specific |
| `url` | Page or pages affected (one row per language if rolled out) |
| `type` | New page, optimisation, technical fix, FAQ, internal links, rollout |
| `signals` | Sources that surfaced it (search data, calls, tickets, sitemap radar, AI prompts) |
| `evidence` | The numbers: impressions, CTR, position, citations, frequency |
| `action` | What exactly will be done |
| `impact` | 1 to 5, expected value if it works |
| `effort` | 1 to 5 |
| `score` | impact ÷ effort, with a bonus when 2+ signals agree |
| `status` | idea, briefed, drafted, evaluated, live, measured |
| `live_date` | When it went live |
| `baseline` | The metric before the change, with date range |
| `measure_on` | Dates for the 4, 8 and 12-week checks |
| `result` | Filled in at each check: metric now, delta, verdict (worked / flat / worse) |
| `learning` | One sentence to reuse next time |

## Rule

A project is not done when it goes live. It is done when `result` is filled in.
