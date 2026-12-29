---
name: lumarq-refresh-ad-copy
description: "Find ads that are wearing out and write new copy for them. Uses the LumarqAI MCP server (lumarq tools)."
---

<!-- Generated from the LumarqAI MCP workflows (McpPrompts). Do not edit by hand. -->

# Refresh tired ads

Find ads that are wearing out and write new copy for them.

## What you need

- brief: What the ads sell and the current offer (only facts given here are used).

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

Brief: (from the person's request)

1. start_here, then list_ad_accounts; pick the account.
2. Find tired ads: run_ad_audit (creative_fatigue, high_frequency, ctr_drop findings; for videos also video_fatigue and weak_hook) or get_ad_performance at ad level (rising frequency, falling CTR).
3. If there is no brief, ask what the ads sell and the current offer.
4. For each tired ad call write_ad_copy with the brief and its current text in avoid. Show the options side by side.
5. When the person picks copy, call refresh_ad with the ad_id and the chosen primary_text, headline or description: it adds a copy of the ad with the new text in the same ad set and pauses the tired one (keep_old_running to test both). Ads that promote an existing post cannot change text: offer a new paused campaign with create_ad_campaign instead.
6. Report each result: done, or waiting in Approvals. Offer to compare the new and old ad after 5–7 days.
