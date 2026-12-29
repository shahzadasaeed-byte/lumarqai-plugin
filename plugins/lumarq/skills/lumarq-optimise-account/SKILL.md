---
name: lumarq-optimise-account
description: "Get proposals to move budget to what works, cap rising costs and refresh tired copy, then carry out only the ones the person approves. Uses the LumarqAI MCP server (lumarq tools)."
---

<!-- Generated from the LumarqAI MCP workflows (McpPrompts). Do not edit by hand. -->

# Optimise an ad account

Get proposals to move budget to what works, cap rising costs and refresh tired copy, then carry out only the ones the person approves.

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

1. start_here, then list_ad_accounts; pick the account (ask if there are several).
2. propose_ad_optimisations. Present each proposal from high to low priority: what it changes, why (its numbers) and what to expect. If there are none, say the last 14 days give no clear reason to change anything.
3. Ask which ones to carry out. Run only those, each with the tool and input in its action (shift_ad_budget, update_ad_budget, update_ad_bid_strategy). Do not change amounts unless the person asks.
4. For copy_refresh proposals, write new copy first: write_ad_copy with the person's brief and the current_copy in avoid; let the person choose, then refresh_ad with the ad_id and the chosen text. Proposals without an action promote an existing post: offer a new paused campaign instead.
5. Report each result: done, or waiting in Approvals. Every change can be undone from LumarqAI. Suggest checking again in a week; changes need a few days to show.
