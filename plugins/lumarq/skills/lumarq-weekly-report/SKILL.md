---
name: lumarq-weekly-report
description: "One short report on the last 7 days: ads, posts, comments waiting and running campaigns, plus what is planned for the week ahead. Changes nothing. Uses the LumarqAI MCP server (lumarq tools)."
---

<!-- Generated from the LumarqAI MCP workflows (McpPrompts). Do not edit by hand. -->

# Weekly report

One short report on the last 7 days: ads, posts, comments waiting and running campaigns, plus what is planned for the week ahead. Changes nothing.

## What you need

- focus: Anything to look at closely, e.g. "the Eid campaign" or "Instagram only".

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

Focus: (from the person's request)

1. start_here: note the currency, the time zone and what is connected.
2. Ads: list_ad_accounts, then get_ad_performance for last_7d at campaign level for each account (ask first if there are more than three): spend, results and cost per result against the week before.
3. Posts: list_posts with status published from 7 days ago until today. For the best and the weakest, get_post_insights.
4. Inbox: list_interactions with unread true: how many comments wait for an answer, and any complaint.
5. Campaigns: list_marketing_campaigns with status active, and get_marketing_campaign for each running one (budget against ad spend and time elapsed).
6. Next week: list_posts from today for 7 days (what is scheduled, which days have nothing), and get_seasonal_dates for anything in the next 30 days.
7. Write the report in under 20 lines with the sections Ads, Posts, Inbox, Campaigns and Next week. Leave out a section with nothing in it and say why in one line (e.g. no ad account added).
8. End with at most three suggested actions. Change nothing: offer the playbook that fits (monthly_audit, boost_winners or answer_comments).
