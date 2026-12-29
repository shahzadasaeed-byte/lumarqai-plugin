---
name: lumarq-plan-marketing-campaign
description: "Turn a sale, launch or season into one campaign: dates, budget, a week of posts and a paused ad campaign, grouped so the results add up in one place. Uses the LumarqAI MCP server (lumarq tools)."
---

<!-- Generated from the LumarqAI MCP workflows (McpPrompts). Do not edit by hand. -->

# Plan a marketing campaign

Turn a sale, launch or season into one campaign: dates, budget, a week of posts and a paused ad campaign, grouped so the results add up in one place.

## What you need

- brief: What it is for: the offer, the dates, who it is for. Ask for it if the person has not said.
- budget: Total ad budget with currency, e.g. "PKR 50,000".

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
Budget: (from the person's request)

1. start_here, then list_marketing_campaigns: if a campaign for this already exists, use it instead of making another.
2. Confirm the name, goal, first and last day and the budget with the person, then create_marketing_campaign with the brief as description. The budget there is only a plan; it changes no ad budget.
3. Posts: write them with generate_post_captions and save each with create_post_draft (scheduled inside the campaign's dates), then add_to_marketing_campaign with post_id.
4. Ads: plan_ad_campaign from the brief, show the plan, then create_ad_campaign (always created paused, through approval). Once it exists, add_to_marketing_campaign with ad_account_id and ad_campaign_id. Existing ad campaigns can be added the same way.
5. End with get_marketing_campaign: what is in it, what still needs approval, and the budget against what the ad campaigns may spend over the dates.
