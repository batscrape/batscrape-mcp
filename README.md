# BatScrape scrapers for MCP clients

Use BatScrape's Threads, Reddit, TikTok Shop, TikTok, Douyin, Realtor.com and
FollowScores scrapers from Claude, Cursor, VS Code or any other MCP client.

**This repository holds configuration only.** The MCP server is
[Apify's hosted MCP server](https://github.com/apify/apify-mcp-server), run by
Apify at `mcp.apify.com`. BatScrape builds the scrapers, which are published as
Actors on Apify Store. You sign in with your own Apify account, and each run is
billed to that account at the Actor's price.

## Server URL

All seven scrapers:

```text
https://mcp.apify.com/?tools=batscrape/threads-scraper,batscrape/reddit-scraper,batscrape/tiktok-shop-scraper,batscrape/tiktok-scraper,batscrape/Douyin-scraper,batscrape/realtor-scraper,batscrape/followscores-scraper
```

One scraper only, for example Threads:

```text
https://mcp.apify.com/?tools=batscrape/threads-scraper
```

Each scraper becomes a tool, such as `batscrape--threads-scraper`. Apify adds
its own helper tools for reading run results.

## Set it up

Clients that support OAuth open an Apify sign-in page the first time. Other
clients need an Apify API token, sent as `Authorization: Bearer <token>`. You
can find your token in
[Apify Console → Settings → API & Integrations](https://console.apify.com/settings/integrations).

**Claude Code**

```bash
claude mcp add --transport http batscrape "https://mcp.apify.com/?tools=batscrape/threads-scraper,batscrape/reddit-scraper"
```

**Claude (desktop and web):** open Settings → Connectors → Add custom
connector, and paste the server URL.

**Cursor:** add this to `.cursor/mcp.json` (the same file is in this repo as
[`.mcp.json`](.mcp.json)):

```json
{
  "mcpServers": {
    "batscrape-scrapers": {
      "url": "https://mcp.apify.com/?tools=batscrape/threads-scraper,batscrape/reddit-scraper,batscrape/tiktok-shop-scraper,batscrape/tiktok-scraper,batscrape/Douyin-scraper,batscrape/realtor-scraper,batscrape/followscores-scraper"
    }
  }
}
```

**VS Code:** add this to `.vscode/mcp.json`:

```json
{
  "servers": {
    "batscrape-scrapers": {
      "type": "http",
      "url": "https://mcp.apify.com/?tools=batscrape/threads-scraper,batscrape/reddit-scraper"
    }
  }
}
```

## The scrapers

| Scraper                                                                             | What it returns                                                                    |
| ----------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| [Threads Scraper](https://apify.com/batscrape/threads-scraper?fpr=2qb5eg)           | Public Threads posts by keyword (with a date range) or by account                  |
| [Reddit Scraper](https://apify.com/batscrape/reddit-scraper?fpr=2qb5eg)             | Reddit posts or comments by keyword, with sort order and time filter               |
| [TikTok Shop Scraper](https://apify.com/batscrape/tiktok-shop-scraper?fpr=2qb5eg)   | TikTok Shop products by keyword or store, with prices, variants, stock and reviews |
| [TikTok Scraper](https://apify.com/batscrape/tiktok-scraper?fpr=2qb5eg)             | TikTok videos by keyword, with creator profiles, engagement stats and music        |
| [Douyin Search Scraper](https://apify.com/batscrape/Douyin-scraper?fpr=2qb5eg)      | Douyin (抖音) posts by keyword, with creator profiles and engagement stats         |
| [Realtor.com Scraper](https://apify.com/batscrape/realtor-scraper?fpr=2qb5eg)       | Realtor.com for-sale, rental and sold listings by city, ZIP code or URL            |
| [FollowScores Scraper](https://apify.com/batscrape/followscores-scraper?fpr=2qb5eg) | Football fixtures, results and team profiles from FollowScores                     |

Each Actor's page lists its inputs, output fields and current price. Most
charge per result, plus a small fee per run.

## Things to ask your assistant

- "Find Threads posts from people looking for a wedding photographer this week."
- "Search Reddit comments about standing desks and summarise the complaints."
- "Collect the top Threads posts about home workouts and list the most-liked ones."

Ready-made inputs for Threads are on its
[example tasks](https://apify.com/batscrape/threads-scraper?fpr=2qb5eg), for
example finding people who ask for a local service or want to hire a
freelancer.

## MCP Registry

This configuration is listed in the official MCP Registry as
`io.github.batscrape/scrapers`. [`server.json`](server.json) is published by
[a GitHub Actions workflow](.github/workflows/publish-mcp.yml).

## Links

- Website: [batscrape.com](https://batscrape.com)
- Apify profile: [apify.com/batscrape](https://apify.com/batscrape?fpr=2qb5eg)
- Apify MCP server docs: [docs.apify.com/platform/integrations/mcp](https://docs.apify.com/platform/integrations/mcp)

Links to Apify that contain `fpr=2qb5eg` carry our Apify affiliate referral.

## License

MIT, for the configuration files in this repository.
