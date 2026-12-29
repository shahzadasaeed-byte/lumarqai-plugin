---
name: lumarq-build-audiences
description: "Create audiences of people who already know the business (site visitors, Page/Instagram engagers, customers) and lookalikes of them, then use them in a campaign. Uses the LumarqAI MCP server (lumarq tools)."
---

<!-- Generated from the LumarqAI MCP workflows (McpPrompts). Do not edit by hand. -->

# Build retargeting and lookalike audiences

Create audiences of people who already know the business (site visitors, Page/Instagram engagers, customers) and lookalikes of them, then use them in a campaign.

## What you need

- country: Country for lookalikes, e.g. PK.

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

Lookalike country: (from the person's request)

1. start_here, then list_ad_accounts; pick the account.
2. list_ad_assets: which pixels (and whether they fire), Pages, Instagram accounts and audiences exist. Do not make an audience that already exists.
3. Suggest a short set and agree it with the person, e.g.: website visitors 30 days; added to cart but did not buy (event AddToCart, exclude_event Purchase, 14 days); Instagram or Page engagers 90 days; a 1% lookalike of the best source in the country. Without a firing pixel, skip website audiences and say why.
4. Create each with create_ad_audience. They spend nothing; if one waits for approval, say where to approve it.
5. Customer lists: suggest the person uploads a CSV in LumarqAI under Ads › Audiences, so contact details do not pass through this chat. If they choose to paste them here, use upload_customer_list (hashed on arrival), then create_ad_audience with the customer_list_id. Only lists of customers who agreed to hear from the business.
6. Explain that audiences take hours to fill and need about 100 people. To use them, run plan_ad_campaign with retarget_audience_ids (adds a retargeting ad set) and exclude_audience_ids (e.g. customers), then create_ad_campaign.
