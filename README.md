# Lumarq AI plugin

Run Facebook and Instagram ads and social posts from your AI agent with
[Lumarq AI](https://lumarqai.com).

The plugin connects your agent to Lumarq's MCP server (`https://lumarqai.com/mcp`) and
adds thirteen workflows as skills:

| Skill | What it does |
| --- | --- |
| `lumarq-launch-campaign` | Plans a campaign from a goal and budget, reviews it with you, creates it paused |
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

Then run `/mcp` and choose Lumarq. Lumarq opens in your browser: sign in and choose what
the agent may do (read, drafts, publishing, ad spend) and which workspaces it may use.

## Other apps

Claude, ChatGPT, Cursor, Codex, Gemini CLI and other MCP apps can connect to
`https://lumarqai.com/mcp` directly. Step-by-step setup:
[lumarqai.com/connect-ai](https://lumarqai.com/connect-ai).

For Cursor, you can also copy the folders in `plugins/lumarq/skills/` into
`.cursor/skills/`.

## Safety

- Changes that publish or spend money go through Lumarq Approvals and Spend Guard, as your
  workspace requires.
- New campaigns are always created paused.
- You can disconnect the agent at any time in Lumarq under Settings › AI.

## Support

[Lumarq AI](https://lumarqai.com) ·
[Privacy](https://lumarqai.com/privacy) · [Terms](https://lumarqai.com/terms)

This repository is generated from the Lumarq AI source. Please open issues here.
