---
name: lumarq-boost-winners
description: "Find the posts that did far better than usual and promote the ones the person picks, as paused campaigns. Uses the LumarqAI MCP server (lumarq tools)."
---

<!-- Generated from the LumarqAI MCP workflows (McpPrompts). Do not edit by hand. -->

# Boost winning posts

Find the posts that did far better than usual and promote the ones the person picks, as paused campaigns.

## What you need

- days: How far back to look. One of: 7, 14, 30, 60.
- daily_budget: Daily budget per boost with currency, e.g. "PKR 1,500".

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

Days: (from the person's request)
Daily budget: (from the person's request)

1. start_here, then list_ad_accounts; pick the account and note its currency.
2. find_boost_candidates for the period (default 30 days): posts published from LumarqAI, ranked by engagement against the average.
3. list_ad_campaigns: leave out posts that already have a boost campaign ("Boost …" or "WhatsApp boost …").
4. Show the top three with their numbers and why each stands out. If none is clearly above average, say so plainly and suggest posting more before boosting.
5. Ask which to boost, the daily budget (never suggest one unless asked), for how many days, and who to reach. Use search_ad_targeting for places and interests, and take page_id from list_ad_assets.
6. boost_post with the candidate's boost input, objective engagement unless the person wants visits (traffic). If they want people to message them on WhatsApp, add destination whatsapp (engagement only; it needs an added WhatsApp number). It is created paused, through approval.
7. Read it back with list_ad_campaigns. Nothing spends until it is resumed with resume_ad_object; suggest checking results after 3–5 days.
