---
name: lumarq-launch-campaign
description: "Plan a Facebook/Instagram or Google Search campaign from a goal and budget, review it with the person, and create it paused. Uses the LumarqAI MCP server (lumarq tools)."
---

<!-- Generated from the LumarqAI MCP workflows (McpPrompts). Do not edit by hand. -->

# Launch a campaign from a goal

Plan a Facebook/Instagram or Google Search campaign from a goal and budget, review it with the person, and create it paused.

## What you need

- goal: What to achieve and what is advertised (product, offer, who buys it, where). Ask for it if the person has not said.
- daily_budget: Daily budget with currency, e.g. "PKR 3,000" or "USD 20".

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

Goal: (from the person's request)
Daily budget: (from the person's request)

1. start_here, then list_ad_accounts. Pick the ad account (ask if there are several) and note its currency.
2. If the daily budget is missing, ask for it. Do not suggest a number unless asked.
3. Google Ads account: ask for the page the ads open and a few words people search for, then call plan_search_campaign. Present each ad group (keywords with monthly searches and bids, headlines, descriptions), the negative keywords, the bidding and why, and the clicks-a-day estimate; list anything in "missing" or "problems". Apply the person's edits to create_search_campaign_input and, when they confirm, call create_search_campaign. Then continue at step 7.
Facebook/Instagram account: ask for the landing link and images (public https links), or a published post to promote, if they were not given. If the person wants people to message them on WhatsApp, plan with destination whatsapp (it needs an added WhatsApp number).
4. Call plan_ad_campaign with the goal, the budget in minor units, and any places, countries, link and media.
5. Present the plan: objective and why, each audience (locations, ages, interests) and why it is worth testing, the ad copy, the budget. List anything in "missing" or "problems" and ask for it.
6. Apply the person's edits to create_ad_campaign_input. When they give several images, or want to test texts, offer one ad with format dynamic (images plus primary_texts and headlines, e.g. from write_ad_copy) so Meta finds the best mix; for sales campaigns LumarqAI makes one ad per version instead. When they confirm, call create_ad_campaign with it.
7. If it needs approval, say so and stop. Otherwise read it back with list_ad_campaigns and confirm it exists, paused.
8. Explain that nothing spends until it is resumed, and suggest running it 5–7 days before judging the audiences.
