# Ask HN Startup Pain Points & Market Research API — Apify Actor, MCP Server & n8n Template

Extract clean, structured JSON data from `https://hn.algolia.com/api/v1/search_by_date?tags=ask_hn&hitsPerPage=25` in seconds — with **zero headless browser overhead** (`http-json` engine) and **Pay-Per-Event** pricing (`$0.004` per item).

- **Live Apify Store Page:** https://apify.com/furkan_orbeyi/hn-ask-painpoints-api
- **Apify Actor ID:** `furkan_orbeyi/hn-ask-painpoints-api`
- **Compatible with:** Claude Desktop, Cursor, n8n, Make, Zapier, LangGraph, CrewAI

---

## 1. Connect to Claude / Cursor (MCP)
Add this block to your `claude_desktop_config.json` or Cursor MCP config:

```json
{
  "mcpServers": {
    "apify-hn-ask-painpoints-api": {
      "command": "npx",
      "args": [
        "-y",
        "@apify/actors-mcp-server",
        "--actors",
        "furkan_orbeyi/hn-ask-painpoints-api"
      ],
      "env": {
        "APIFY_TOKEN": "<YOUR_APIFY_API_TOKEN>"
      }
    }
  }
}
```

## 2. Import into n8n (1-Click)
Download `n8n-workflow.json` from this repository and import it directly into n8n (**Workflows → Import from File**). Set your `APIFY_TOKEN` environment variable and run.

## 3. Sample Live JSON Output
```json
{
  "_highlightResult": {
    "author": {
      "matchLevel": "none",
      "matchedWords": [],
      "value": "blueicecream"
    },
    "story_text": {
      "matchLevel": "none",
      "matchedWords": [],
      "value": "How did you guys crack distribution and found your initial users apart from family and friends, it feels impossible to me.\nWould love to hear your stories"
    },
    "title": {
      "matchLevel": "none",
      "matchedWords": [],
      "value": "Ask HN: Distribution Is the Hardest Part"
    }
  },
  "_tags": [
    "story",
    "author_blueicecream",
    "story_50676498",
    "ask_hn"
  ],
  "author": "blueicecream",
  "created_at": "2026-11-28T11:00:15Z",
  "created_at_i": 1795863615,
  "num_comments": 0,
  "objectID": "50676498",
  "points": 1,
  "story_id": 50676498,
  "story_text": "How did you guys crack distribution and found your initial users apart from family and friends, it feels impossible to me.\nWould love to hear your stories",
  "title": "Ask HN: Distribution Is the Hardest Part",
  "updated_at": "2026-11-28T11:13:25Z",
  "_sourceUrl": "https://hn.algolia.com/api/v1/search_by_date?tags=ask_hn&hitsPerPage=25",
  "_extractedAt": "2026-11-28T11:31:58.899Z"
}
```

## 4. Direct REST API Call
```bash
curl -X POST "https://api.apify.com/v2/acts/furkan_orbeyi~hn-ask-painpoints-api/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"maxItems": 25}'
```
