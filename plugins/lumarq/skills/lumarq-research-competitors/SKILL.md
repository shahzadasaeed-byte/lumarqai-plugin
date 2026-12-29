---
name: lumarq-research-competitors
description: "See what competitors advertise on Facebook and Instagram, what their long-running ads have in common, and turn the gaps into ad ideas. Uses the LumarqAI MCP server (lumarq tools)."
---

<!-- Generated from the LumarqAI MCP workflows (McpPrompts). Do not edit by hand. -->

# Research competitor ads

See what competitors advertise on Facebook and Instagram, what their long-running ads have in common, and turn the gaps into ad ideas.

## What you need

- competitors: Competitor names, Facebook Pages or Ad Library links. Ask for it if the person has not said.
- country: Where they advertise, e.g. PK.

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

Competitors: (from the person's request)
Country: (from the person's request)

1. start_here, then list_ad_accounts; pick the account (its Meta login searches the library).
2. For each competitor you need the Facebook Page ID. If only a name was given, ask the person to open Meta's Ad Library, search the name, open the advertiser and paste the page address shown in their browser (it contains view_all_page_id). Never guess an ID.
3. search_competitor_ads with the pages, the country and active_status active. Meta's API lists ordinary ads only when they ran in the EU or UK: if nothing comes back, say so plainly, give the library_links, and ask the person to paste the text of the ads they see there.
4. analyse_competitor_ads with the ads (text, advertiser, days_running) and, if the person gives one, a brief about their own business.
5. Report in under 15 lines: the angles and offers competitors use, what their longest-running ads share, and the gaps. Never suggest copying a competitor's wording, offer or brand.
6. Offer to turn an idea into ads with write_ad_copy or a campaign with launch_campaign steps.
