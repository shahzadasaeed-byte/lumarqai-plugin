# LumarqAI plugin

Connects an AI agent to LumarqAI's MCP server: Facebook, Instagram and Google ads,
Google Analytics, social posts and WhatsApp. It adds seventeen workflows as skills
(the first five are LumarqAI playbooks):

| Skill | What it does |
| --- | --- |
| lumarq-launch-campaign | Plans a campaign from a goal and budget, reviews it with you, creates it paused |
| lumarq-weekly-report | One short report on the last 7 days: ads, posts, comments waiting, running campaigns and the week ahead |
| lumarq-monthly-audit | Audits 30 days of ads against last month, checks tracking, and applies only the fixes you approve |
| lumarq-boost-winners | Finds posts that did far better than usual and boosts the ones you pick, as paused campaigns |
| lumarq-seasonal-campaign | Plans Ramadan, Eid, 11.11 or White Friday: dates from the calendar, posts in the right weeks, a paused ad campaign |
| lumarq-performance-review | Results for a period against the one before; best and worst campaigns, audiences, placements |
| lumarq-audit-and-fix | Audits for wasted spend and tired ads; applies only the fixes you approve |
| lumarq-refresh-ad-copy | Finds ads that are wearing out, writes new copy and swaps it in |
| lumarq-optimise-account | Proposes budget shifts, bid caps and copy refreshes; carries out only the ones you approve |
| lumarq-build-audiences | Builds retargeting, customer and lookalike audiences and uses them in a campaign |
| lumarq-research-competitors | Shows what competitors advertise, what their long-running ads share, and ideas from the gaps |
| lumarq-check-tracking | Checks the pixel and Conversions API, then finds where people drop off before buying |
| lumarq-clients-overview | One look across the ad accounts of all your workspaces, then a report link to send a client |
| lumarq-plan-marketing-campaign | Turns a sale or launch into one campaign: dates, budget, posts and a paused ad campaign, with results in one place |
| lumarq-answer-comments | Goes through new Facebook and Instagram comments, drafts replies in each person's language and sends the approved ones |
| lumarq-check-setup | Shows which accounts are connected and what is missing |
| lumarq-plan-content-week | Writes a week of posts as drafts and schedules the approved ones |

## What the server's tools can do in your name

The plugin connects to one server, `https://lumarqai.com/mcp`. Besides reading reports, its
tools can send, publish, delete, spend money and change access. The agent is offered only the
tools allowed by the permissions you grant when you connect (read, draft, publish, spend), your
role in the workspace and your plan. Tools for a platform work only after you connect it in
LumarqAI, and not every platform is open to all customers yet.

**Wait for a person's approval in LumarqAI (the default setting)**

| Action | Tools |
| --- | --- |
| **Publish** a post on your social accounts now | `publish_post` |
| **Send** a public reply to a comment, as your Page or account | `reply_to_interaction` |
| **Send** WhatsApp messages to customers: a reply, a template to one person, or a broadcast to many. Meta may charge you for templates and broadcasts | `reply_on_whatsapp`, `send_whatsapp_template`, `create_whatsapp_broadcast` |
| Submit a WhatsApp template to Meta for review | `create_whatsapp_template` |
| **Spend**: turn on a campaign, ad set or ad, so it starts spending your ad budget | `resume_ad_object` |
| **Spend**: change budgets and bids | `update_ad_budget`, `shift_ad_budget`, `update_ad_bid_strategy` |
| Replace a running ad's text (the new copy is switched on, the old ad paused) | `refresh_ad` |
| Create campaigns, ad sets and ads, always paused or as drafts | `create_ad_campaign`, `create_app_campaign`, `create_catalog_campaign`, `create_search_campaign`, `create_tiktok_campaign`, `create_linkedin_campaign`, `boost_post`, `duplicate_ad_object`, `add_ad_set`, `add_ad` |
| Pause or change existing ads | `pause_ad_object`, `update_ad_set`, `update_ad_creative`, `add_negative_keywords` |
| Create audiences and product sets in your ad account | `create_ad_audience`, `create_product_set` |
| **Change access**: disconnect a Meta, Google, TikTok or LinkedIn login and delete its stored tokens | `disconnect_platform` |

If your workspace is set to Controlled Autonomy, publishing, replies, WhatsApp messages to one
customer and ad edits run without waiting for a person. Spending changes and broadcasts do so
only if your workspace has also allowed it in Spend Guard and set a daily cap. Disconnecting a login always waits for a person.

**Run straight away, without an approval step**

| Action | Tools |
| --- | --- |
| **Schedule** a post. Once a person has approved the post, it is published by itself at that time | `schedule_post` |
| **Delete** from LumarqAI: a media file, an ad monitor, or a scheduled brief with its past reports. This can't be undone | `delete_media`, `delete_ad_monitor`, `delete_brief` |
| **Send email** to members of your workspace: report briefs and ad alerts | `create_brief`, `update_brief`, `send_brief_now`, `update_ad_watch`, `run_ad_watch`, `create_ad_monitor`, `update_ad_monitor` |
| **Share** a read-only ad report by a link that anyone who has it can open, or stop that link | `create_client_report`, `revoke_client_report` |
| **Change access**: add or remove the ad accounts, social accounts, WhatsApp numbers and Analytics properties the workspace uses | `add_ad_account`, `remove_ad_account`, `add_social_account`, `remove_social_account`, `add_whatsapp_number`, `remove_whatsapp_number`, `add_analytics_property`, `remove_analytics_property` |
| Store customer details you provide: WhatsApp contacts and their consent, customer lists (hashed), and leads from your lead forms | `add_whatsapp_contacts`, `update_whatsapp_contact`, `upload_customer_list`, `sync_ad_leads` |
| Stop a WhatsApp broadcast that is still sending | `cancel_whatsapp_broadcast` |
| Create and edit drafts, plans, media and settings inside LumarqAI | `create_post_draft`, `update_post_draft`, `submit_post_for_review`, `archive_post`, `add_media`, `import_media`, `create_marketing_campaign`, `update_marketing_campaign`, `add_to_marketing_campaign`, `remove_from_marketing_campaign`, `update_brand_profile`, `run_ad_audit`, `mark_interactions_read`, `mark_whatsapp_read`, `dismiss_watch_alert`, `dismiss_onboarding` |

Tools that write text or plans, such as `write_ad_copy`, use your LumarqAI credits.

**What the tools can't do:** approve a post or a change request (only a person can, in
LumarqAI), buy or change your LumarqAI plan, change who is in your workspace or their roles,
or delete posts already published or campaigns on an ad platform.

You can disconnect the agent at any time in LumarqAI under Settings › AI.

## Connecting

The first tool call opens LumarqAI in your browser to sign in and choose the workspace and what
the agent may do. You need a LumarqAI account on a paid plan.

Install steps for Claude Code, Cursor and other MCP apps are in the README of the plugin
repository and on the Connect AI page of the LumarqAI website.
