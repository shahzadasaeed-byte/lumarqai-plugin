<p><img src="assets/lumarq-logo.svg" alt="LumarqAI" width="72" height="72"></p>

# LumarqAI plugin

Run Facebook, Instagram and Google ads, social posts and WhatsApp conversations from
your AI agent with [LumarqAI](https://lumarqai.com): Google Search campaigns, keywords
and search terms, Google Analytics, and WhatsApp chats, templates and broadcasts sit
next to the Meta tools. Not every platform is open to all customers yet. By default,
publishing now, customer messages and ad changes wait for a person's approval;
[other actions run straight away](#what-it-can-do-in-your-name).

The plugin connects your agent to LumarqAI's MCP server (`https://lumarqai.com/mcp`) and
adds seventeen workflows as skills (the first five are LumarqAI playbooks):

| Skill | What it does |
| --- | --- |
| `lumarq-launch-campaign` | Plans a campaign from a goal and budget, reviews it with you, creates it paused |
| `lumarq-weekly-report` | One short report on the last 7 days: ads, posts, comments waiting, running campaigns and the week ahead |
| `lumarq-monthly-audit` | Audits 30 days of ads against last month, checks tracking, and applies only the fixes you approve |
| `lumarq-boost-winners` | Finds posts that did far better than usual and boosts the ones you pick, as paused campaigns |
| `lumarq-seasonal-campaign` | Plans Ramadan, Eid, 11.11 or White Friday: dates from the calendar, posts in the right weeks, a paused ad campaign |
| `lumarq-performance-review` | Results for a period against the one before; best and worst campaigns, audiences, placements |
| `lumarq-audit-and-fix` | Audits for wasted spend and tired ads; applies only the fixes you approve |
| `lumarq-refresh-ad-copy` | Finds ads that are wearing out, writes new copy and swaps it in |
| `lumarq-optimise-account` | Proposes budget shifts, bid caps and copy refreshes; carries out only the ones you approve |
| `lumarq-build-audiences` | Builds retargeting, customer and lookalike audiences and uses them in a campaign |
| `lumarq-research-competitors` | Shows what competitors advertise, what their long-running ads share, and ideas from the gaps |
| `lumarq-check-tracking` | Checks the pixel and Conversions API, then finds where people drop off before buying |
| `lumarq-clients-overview` | One look across the ad accounts of all your workspaces, then a report link to send a client |
| `lumarq-plan-marketing-campaign` | Turns a sale or launch into one campaign: dates, budget, posts and a paused ad campaign, with results in one place |
| `lumarq-answer-comments` | Goes through new Facebook and Instagram comments, drafts replies in each person's language and sends the approved ones |
| `lumarq-check-setup` | Shows which accounts are connected and what is missing |
| `lumarq-plan-content-week` | Writes a week of posts as drafts and schedules the approved ones |

## Install in Claude Code

```
/plugin marketplace add shahzadasaeed-byte/lumarqai-plugin
/plugin install lumarq@lumarq
```

Then run `/mcp` and choose LumarqAI. LumarqAI opens in your browser: sign in and choose what
the agent may do (read, drafts, publishing, ad spend) and which workspaces it may use.

## Other apps

Claude, ChatGPT, Cursor, Codex, Gemini CLI and other MCP apps can connect to
`https://lumarqai.com/mcp` directly. Step-by-step setup:
[lumarqai.com/connect-ai](https://lumarqai.com/connect-ai).

For Cursor, you can also copy the folders in `plugins/lumarq/skills/` into
`.cursor/skills/`.

## What it can do in your name

The server's tools do more than read reports. With the permissions you grant, they can:

- **Publish** posts, and **schedule** approved posts to go out by themselves
- **Send** public comment replies, WhatsApp messages and broadcasts to customers, and email
  reports to members of your workspace
- **Spend**: turn on ads and change budgets and bids; WhatsApp templates and broadcasts can also
  cost money
- **Delete** media files, ad monitors and scheduled briefs from LumarqAI
- **Change access**: disconnect a platform login, add or remove the accounts your workspace
  uses, and share an ad report by a link anyone can open

By default, publishing now, replies, customer messages, ad changes and disconnecting a login
wait for a person's approval in LumarqAI. Scheduling, deleting from LumarqAI, emailing reports,
sharing report links and adding or removing accounts run straight away.
[Every action and its tool names](plugins/lumarq/README.md#what-the-servers-tools-can-do-in-your-name).

## Safety

- Budget changes are checked against your workspace's spending limits (Spend Guard).
- A workspace set to Controlled Autonomy lets some changes run without waiting for a person.
- New campaigns are always created paused.
- You can disconnect the agent at any time in LumarqAI under Settings › AI.

## Support

[LumarqAI](https://lumarqai.com) ·
[Privacy](https://lumarqai.com/privacy) · [Terms](https://lumarqai.com/terms)

This repository is generated from the LumarqAI source. Please open issues here.
