---
name: lumarq-seasonal-campaign
description: "Plan Ramadan, Eid, 11.11, Black Friday or another season: dates worked out from the calendar, posts in the right weeks and a paused ad campaign, grouped as one marketing campaign. Uses the LumarqAI MCP server (lumarq tools)."
---

<!-- Generated from the LumarqAI MCP workflows (McpPrompts). Do not edit by hand. -->

# Seasonal campaign

Plan Ramadan, Eid, 11.11, Black Friday or another season: dates worked out from the calendar, posts in the right weeks and a paused ad campaign, grouped as one marketing campaign.

## What you need

- event: Which season; leave empty for the next one. One of: ramadan, eid_ul_fitr, eid_ul_adha, eleven_eleven, black_friday, twelve_twelve, new_year, independence_day_pk, national_day_ae, national_day_sa.
- offer: What is on offer: products, discount, delivery cut-off. Only these facts are used.
- budget: Total ad budget with currency, e.g. "PKR 60,000".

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

Event: (from the person's request)
Offer: (from the person's request)
Budget: (from the person's request)

1. start_here, then get_seasonal_dates (for the country the person sells in, if they say). Use the event named, or show the next few and ask.
2. Plan from the event's dates: posts and ads start on its promote_from day, run through the busiest shopping days, and a greeting goes out on the day itself.
3. Ask for the offer if it was not given. Use only facts the person gives: never invent discounts, prices or delivery dates.
4. list_marketing_campaigns: use the one for this event if it exists; otherwise create_marketing_campaign (name like "Eid ul-Fitr 2027", starts_on the promote_from day, ends_on the event's last day, the budget only as a plan).
5. Posts: agree a short plan (teaser, offer launch, reminders, last delivery day, greeting), write each with generate_post_captions in the language the person uses (Urdu, Roman Urdu or English), save with create_post_draft scheduled inside the dates, then add_to_marketing_campaign.
6. Ads: plan_ad_campaign from the offer and budget, show the plan, then create_ad_campaign (paused, through approval) and add_to_marketing_campaign.
7. Finish with get_marketing_campaign: dates, posts, ads and what waits for approval. Mention that Islamic dates depend on the moon sighting and can move by a day.
