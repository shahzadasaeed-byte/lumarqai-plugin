---
name: lumarq-monthly-audit
description: "Audit the last 30 days of ads against last month's audit, check tracking, and apply only the fixes the person approves. Uses the LumarqAI MCP server (lumarq tools)."
---

<!-- Generated from the LumarqAI MCP workflows (McpPrompts). Do not edit by hand. -->

# Monthly audit

Audit the last 30 days of ads against last month's audit, check tracking, and apply only the fixes the person approves.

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

1. start_here, then list_ad_accounts; pick the account (ask if there are several, or offer to go through each).
2. list_ad_audits: note the score and main findings of the last audit, if there is one.
3. run_ad_audit with days 30. Compare the score with the last audit: what got better, what is new, what is still open.
4. check_ad_tracking. If tracking is broken, say that sales results cannot be trusted until it is fixed.
5. propose_ad_optimisations: budget moves, cost caps and copy refreshes.
6. Present one list from high to low priority: each finding or proposal with its numbers, its fix and what to expect.
7. Ask which to carry out. Run only those, each with its suggested tool and input (pause_ad_object, update_ad_budget, shift_ad_budget, update_ad_bid_strategy; for tired copy, write_ad_copy and then refresh_ad). Report each: done, or waiting in Approvals.
8. Suggest the next audit in a month; list_ad_audits keeps the history.
