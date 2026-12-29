---
name: lumarq-plan-content-week
description: "Write a week of Facebook and Instagram posts, save them as drafts and schedule the approved ones. Uses the LumarqAI MCP server (lumarq tools)."
---

<!-- Generated from the LumarqAI MCP workflows (McpPrompts). Do not edit by hand. -->

# Plan a week of posts

Write a week of Facebook and Instagram posts, save them as drafts and schedule the approved ones.

## What you need

- theme: What the week is about (launch, offer, season, event). Ask for it if the person has not said.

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

Theme: (from the person's request)

1. start_here and list_social_accounts: where posts can go.
2. Propose a short plan (day, angle, format) and agree it with the person.
3. For each post call generate_post_captions, let the person pick an option, then create_post_draft.
4. Submit the drafts for review (submit_post_for_review) or schedule them (schedule_post) as the person asks. Publishing goes through Approvals when the workspace requires it.
5. Finish with the list of drafts and their dates.
