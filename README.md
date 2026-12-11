### OwlStat

Instagram and TikTok analytics for creators, brands and agencies: [owlstat.io](https://owlstat.io)

**Open source**

- [owlstat-skills](https://github.com/owlstat/owlstat-skills): six Claude skills that run an Instagram account on its real numbers. Audit against the account's own median, a week plan from its own posting history, competitor outliers, reels, carousels and a profile score. MIT.

**Connect your AI assistant**

The [OwlStat MCP server](https://owlstat.io/instagram-mcp) gives Claude, ChatGPT, Cursor and Codex live Instagram and TikTok data. The free plan covers 2 accounts, the last 30 days and 50 calls a month.

```bash
claude mcp add owlstat --transport http \
  --header "Authorization: Bearer YOUR_API_KEY" \
  https://mcp.owlstat.io/mcp
```

[Instagram](https://www.instagram.com/owlstat/) · [Website](https://owlstat.io)
