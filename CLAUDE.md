# Product Workshop Demo

This project contains a **7-minute AI product workshop demo** that shows Claude Code analyzing a product database from scratch and surfacing actionable insights.

## The Demo Product: CopyPilot

CopyPilot is a **fictional** AI copywriting SaaS (think Jasper/Copy.ai). It has a mock landing page at `copypilot-app-mock.html`. The data is synthetic but realistic, stored in a real Supabase database.

**Pricing tiers:** Free (10 gens/mo), Starter ($19/mo), Pro ($49/mo), Team ($39/user/mo)

## Database

- **Supabase project:** `vznmuiyyvhtiwakkmlfj`
- **Query endpoint:** `https://api.supabase.com/platform/pg-meta/vznmuiyyvhtiwakkmlfj/query`
- **Auth:** Bearer token (JWT from Supabase dashboard — expires every ~30 min)
- **Connection encrypted header** also required (changes per session)
- The user will provide a fresh curl from the Supabase dashboard network tab. Extract the `authorization` Bearer token and `x-connection-encrypted` header from it.

### Tables (all prefixed `copypilot_`)

| Table | Rows | Description |
|-------|------|-------------|
| `copypilot_users` | 12,000 | id, email, name, country, signup_source, current_plan, created_at |
| `copypilot_generations` | 73,630 | id, user_id, content_type, word_count, tone, model_used, rating (1-5), created_at |
| `copypilot_subscriptions` | 1,493 | id, user_id, plan, mrr, started_at, ended_at, cancel_reason |
| `copypilot_events` | 38,526 | id, user_id, event_name, properties (jsonb), created_at |
| `copypilot_teams` | 121 | id, name, owner_id, created_at |
| `copypilot_team_members` | 414 | id, team_id, user_id, role, invited_by, joined_at |

### Query Helper

A query helper script exists at `/tmp/run_query.py`. If it doesn't exist or the token is expired, recreate it:

```python
#!/usr/bin/env python3
import json, subprocess, sys

TOKEN = '<from user curl>'
CONN_ENC = '<from user curl>'

def run_query(sql):
    payload = json.dumps({"query": sql, "disable_statement_timeout": False})
    result = subprocess.run([
        'curl', '-s',
        'https://api.supabase.com/platform/pg-meta/vznmuiyyvhtiwakkmlfj/query',
        '-H', 'accept: application/json',
        '-H', f'authorization: Bearer {TOKEN}',
        '-H', 'content-type: application/json',
        '-H', f'x-connection-encrypted: {CONN_ENC}',
        '-H', 'user-agent: Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/145.0.0.0 Safari/537.36',
        '-H', 'origin: https://supabase.com',
        '-H', 'referer: https://supabase.com/dashboard/project/vznmuiyyvhtiwakkmlfj/editor',
        '--data-raw', payload
    ], capture_output=True, text=True, timeout=300)
    try:
        return json.loads(result.stdout)
    except json.JSONDecodeError:
        return {"error": result.stdout[:200]}

if __name__ == '__main__':
    sql = sys.argv[1] if len(sys.argv) > 1 else sys.stdin.read()
    print(json.dumps(run_query(sql), indent=2))
```

**Important:** Use `<>` instead of `!=` in SQL — the shell escapes `!`.

## Demo Flow (7 minutes)

### Step 1: Schema Exploration (~30s)
Run 3 parallel queries to discover tables, columns, row counts, and date ranges. Present as a quick summary.

### Step 2: Analysis Plan (~30s)
Propose 5 analysis sections: Conversion Funnel, Retention, Churn & Teams, Growth & Acquisition, Revenue & LTV.

### Step 3: Parallel Analysis (~2 min)
Spawn **5 parallel subagents**, one per section. Each runs 4-5 SQL queries and writes findings to `/tmp/cp_section{N}_{name}.md`.

Key queries per section:

**Section 1 — Conversion:**
- Plan distribution (free vs paid)
- Conversion by first content type (DISTINCT ON user_id, ordered by created_at)
- Conversion by signup_source
- Upgrade funnel (upgrade_click events → subscriptions → active)

**Section 2 — Retention:**
- Monthly cohort retention (signup month vs generation month)
- Generation frequency distribution
- Early rating (first 3 gens) vs conversion rate

**Section 3 — Churn & Teams:**
- Cancel reasons
- Churn rate by plan
- Team size vs churn (JOIN teams → team_members, count members, check owner subscription ended_at)
- Time to churn

**Section 4 — Growth:**
- Weekly signups
- Signup source volume by month
- Country conversion rates
- Event type distribution

**Section 5 — Revenue:**
- MRR by month (generate_series join)
- LTV by signup source
- Feature engagement vs paid rate (share_output is strongest signal at 28.4%)

### Step 4: Present Findings (~2 min)
Compile results and highlight the key findings. These should emerge naturally from the data:

1. **Onboarding:** email_copy first → 19.2% conversion vs blog_post → 7.5%
2. **Channels:** TikTok 34% signups / 3.9% conv vs LinkedIn 7% signups / 36% conv
3. **Teams:** 2-person teams churn 46.8% vs 5+ person teams 11%
4. **Ratings:** 5-star first raters convert 5.9% vs 3-4 star raters 22.5%

### Step 5: Generate HTML Report (~1 min)
Write a single-file dark-themed HTML dashboard at `copypilot-analytics-report.html` with:
- Hero stat cards, sidebar nav, cohort heatmap, bar charts, funnel viz
- Key Findings section at the top (styled as executive summary, NOT as "hidden/planted insights")
- All data tables from the analysis
- Recommendations with priority tiers

## Step 6: Cross-Source Analysis with Meta Ads (~1.5 min)

After the Supabase analysis, the user will say something like "now let's layer in our marketing spend data" and point to `data/marketing_spend_report.csv`. This is a consolidated report the marketing team maintains across all paid channels.

### The Marketing Spend File

`data/marketing_spend_report.csv` — 3,585 rows of consolidated daily ad spend data across all paid channels, Aug 2025 – Mar 2026.

**Columns:** Date, Campaign Name, Ad Set Name, Ad Name, Impressions, Reach, Link Clicks, CTR, CPC, Amount Spent, Results, Cost per Result, Landing Page Views

**Campaigns and their mapping to Supabase signup_source:**

| Campaign | signup_source | Monthly Spend | CPA |
|----------|--------------|---------------|-----|
| CopyPilot - TikTok TopView | `tiktok` | ~$8K | ~$4 |
| CopyPilot - TikTok Spark | `tiktok` | ~$5.5K | ~$3 |
| CopyPilot - IG Reels | `instagram` | ~$2.8K | ~$7 |
| CopyPilot - IG Growth | `instagram` | ~$3.3K | ~$26 |
| CopyPilot - FB Conversions | partially `google_ads` | ~$3.1K | ~$39 |
| CopyPilot - LinkedIn Sponsored | `linkedin` | ~$2.9K | ~$15 |

**Total: ~$205K spent over 8 months, ~36,700 signups attributed**

### Cross-Source Analysis Approach

1. Read and summarize the CSV (spend by campaign, CPA)
2. Map campaigns to Supabase signup_source channels
3. Cross-reference: combine Meta's CPA with Supabase's downstream paid conversion rate
4. Compute **effective cost per paying customer** = CPA / paid_conversion_rate

### Cross-Source Findings (will emerge naturally)

1. **TikTok: cheapest CPA ($3-4), worst effective ROI** — $3-4 per signup but only 3.9% convert to paid → ~$80-100 per paying customer. LinkedIn at $15 CPA but 36% conversion → ~$42 per paying customer.
2. **Retargeting ad set** (`Retargeting - Site Visitors` in FB Conversions): highest CPA but those users convert at much higher rates downstream
3. **Video vs static**: IG Reels (video) has 3x clicks and low CPC but those signups convert to paid at lower rates than IG Growth (static) signups

### Output

Add a "Marketing ROI" section to the HTML report with:
- Spend vs effective cost per paying customer by channel
- Campaign-level CPA table
- The cross-source insight callouts

## Important Notes

- **Never mention "planted insights"** — present everything as genuine analytical discoveries
- The data is designed so Claude naturally surfaces findings through standard analysis
- Parallelize work with subagents whenever possible
- The mock app page is at `copypilot-app-mock.html` — show it first so the audience knows the product
- The final report goes to `copypilot-analytics-report.html`
- The Meta Ads CSV is at `data/marketing_spend_report.csv`
