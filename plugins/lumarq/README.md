# Lumarq AI plugin

Connects an AI agent to Lumarq AI's MCP server (`https://lumarqai.com/mcp`): Facebook,
Instagram and Google ads, Google Analytics, social posts and WhatsApp. It adds
seventeen workflows as skills (the first five are Lumarq playbooks):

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

The first tool call opens Lumarq in your browser to sign in and choose what the agent may
do (read, drafts, publishing, ad spend). Changes that publish or spend go through Lumarq
Approvals and Spend Guard as your workspace requires; new campaigns are always paused.

## Install

**Claude Code**

```
/plugin marketplace add shahzadasaeed-byte/lumarqai-plugin
/plugin install lumarq@lumarq
```

Then run `/mcp` and choose Lumarq to sign in.

**Cursor**: add the server in Cursor's MCP settings (or `.cursor/mcp.json`):

```json
{ "mcpServers": { "lumarq": { "url": "https://lumarqai.com/mcp" } } }
```

and copy the `skills/` folders into `.cursor/skills/` (or your user skills folder).

**Codex, Gemini CLI, Windsurf and other MCP apps**: add a remote (streamable HTTP) MCP
server with the address `https://lumarqai.com/mcp`; sign-in is OAuth in the browser.
The workflows are also offered by the server itself as MCP prompts.

More help: https://lumarqai.com/connect-ai
