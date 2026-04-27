---
name: niche-hunter
description: Surface profitable affiliate sub-niches scored by commission rate, SERP gap, trend slope, and content difficulty. Use when standing up a new affiliate site, expanding an existing site into adjacent verticals, or sanity-checking a niche before committing to content production. Triggers on "find me a niche", "research niche", "profitable affiliate niche", "niche research", "sub-niche analysis".
license: MIT
author: Solid State (Visionaire Labs)
version: 0.1.0
homepage: https://solidstate.cc/skills/niche-hunter
---

# Niche Hunter

Niche Hunter takes a vertical and returns a ranked list of affiliate sub-niches you can actually win in. The output is honest about what's measured vs. estimated, names its sources, and produces a "first 5 posts" outline for the top picks so the user can move from research to production in one step.

## When to use this skill

Trigger when the user asks for any of:

- "Find me an affiliate niche in X"
- "Research sub-niches under X"
- "Is X a profitable niche?"
- "What niches should I expand my site into?"
- "Give me a niche analysis for X"

Do NOT use this skill for: keyword-only research (no niche framing), generic SEO audits of an existing site, or competitive comparisons of two specific products (that's the AI Tool Compare skill).

## Inputs

Required:

- `vertical` — a category in plain English ("home office gear", "indoor air quality", "small-business accounting software")

Optional:

- `commission_floor` — minimum commission rate to include (default: 4%)
- `region` — geographic market (default: US)
- `language` — output language (default: English)
- `budget_per_post` — content production budget per post in USD (default: $150). Used to score difficulty.

## Outputs

Two artifacts in the working directory:

1. `niches.csv` — ranked sub-niches with columns: rank, sub_niche, commission_rate, top_program, monthly_search_volume, top10_quality_score, trend_slope_12mo, difficulty_score, composite_score, source_notes
2. `brief.md` — markdown brief with:
   - Top 10 sub-niches summarized
   - Detailed write-up on the top 3 (programs, search intent, top-10 SERP snapshot, content gap analysis, recommended angle)
   - "First 5 posts" outline per top-3 niche (title, type, target keyword, primary affiliate target)
   - Methodology section listing data sources and any estimation steps

## Methodology

**Data sources** (in order of preference):

1. Affiliate-network public listings (Impact, ShareASale, CJ, Awin, Amazon Associates) for commission rates
2. Google Search Console / Ahrefs / Semrush if API keys are available, else SerpAPI for top-10 SERP snapshots
3. Google Trends for the 12-month slope
4. Manual estimation only as a last resort, and always flagged in the output

**Composite score formula:**

```
composite = (commission_rate_score * 0.30)
          + (serp_gap_score * 0.30)
          + (trend_slope_score * 0.20)
          + (1 / difficulty_score * 0.20)
```

Each sub-score is normalized 0–1. The formula is exposed in `brief.md` so the user can re-weight if their constraints differ.

**Honesty rules:**

- Any commission rate that wasn't pulled from a network listing this run must be tagged `[estimated]` in the CSV.
- Any SERP top-10 quality score derived without an API call (e.g., user has no SerpAPI key) must be tagged `[unverified]`.
- Refuse to invent a difficulty score if the input vertical is so vague the SERP snapshot is meaningless. In that case, ask the user to narrow the vertical and stop.

## Files in this skill

- `SKILL.md` — this file
- `scripts/run.py` — the runner. Takes inputs as CLI flags, writes the two output artifacts.
- `references/scoring.md` — the full scoring rubric and formula derivation
- `references/sources.md` — list of data sources and their access patterns
- `references/example-output.md` — a worked example for "indoor air quality"

## Example

```
> niche-hunter --vertical "indoor air quality" --commission_floor 5 --region US

→ niches.csv (12 sub-niches ranked)
→ brief.md (top 10 summarized, top 3 deep-dived)
  Top pick: "HEPA filter replacement for older purifier models"
  - 8.2% avg commission across 4 programs
  - SERP top-10 dominated by manufacturer pages and one weak affiliate site
  - 12mo trend slope: +18%
  - Difficulty score: 4/10 (achievable with $150/post budget)
```

## Limitations

- Commission rates change. Re-run quarterly.
- SERP snapshots are point-in-time. The skill captures a date in `brief.md` so the user knows when results are stale.
- Trend slope is signal, not certainty. A rising trend doesn't guarantee future revenue.
- Niche Hunter does not handle YMYL niches (medical, financial advice) — refuses with an explanation if the input vertical falls into one.
