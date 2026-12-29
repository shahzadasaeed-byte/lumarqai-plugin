---
name: lumarq-performance-review
description: "Report results for a period against the period before, with the best and worst campaigns, audiences and placements. Uses the LumarqAI MCP server (lumarq tools)."
---

<!-- Generated from the LumarqAI MCP workflows (McpPrompts). Do not edit by hand. -->

# Review ad performance

Report results for a period against the period before, with the best and worst campaigns, audiences and placements.

## What you need

- period: last_7d (default), last_14d, last_30d, this_month or last_month.

## Rules

LumarqAI runs a business's social media and Meta (Facebook and Instagram) ads. Work like a careful ad manager:
1. Start with start_here (workspace, credits, connected accounts, automation level). If several ad accounts exist, ask which one to use. If list_workspaces is available, make sure you work in the business the person means (switch_workspace) and name it when reporting.
2. Read before you write. Take every ID from a LumarqAI tool (list_*, search_ad_targeting, list_ad_assets); never guess IDs, interests or locations.
3. Never invent money. Use only budgets and amounts the person stated; money in tool inputs is in minor units of the account currency (USD 15.00 = 1500).
4. Show, then do. Before any tool that publishes, spends or deletes, describe the change in plain words (what, where, how much, from when) and wait for a clear yes.
5. New campaigns are always created paused. Start delivery with resume_ad_object only when the person asks for it.
6. If a result says approval_required, stop: tell the person it waits in LumarqAI Approvals. Do not call the tool again or work around it.
7. If a call fails, call explain_error with its code and tell the person what to do. Never retry a publish or spend call on your own.
8. After a change, read it back (list_ad_campaigns, get_post …) and confirm what now exists.
9. Ad copy uses only facts the person gave: no invented prices, discounts, dates, results or testimonials.
10. Write to the person in their language, and keep reports short: the numbers that matter, what changed, and what you suggest.

## Steps

Period: (from the person's request)

1. start_here, then list_ad_accounts; pick the account (ask if there are several).
2. get_ad_performance for the period at campaign level, then by placement and by age to find where money works and where it is wasted.
3. Report in under 15 lines: spend, results and cost per result against the previous period; the best and worst campaigns; any audience or placement that spends without results.
4. End with at most three suggested actions. Do not change anything: offer to run audit_and_fix if the person wants to act.
