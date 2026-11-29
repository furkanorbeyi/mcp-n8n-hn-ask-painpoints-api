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
      "value": "yusukez"
    },
    "story_text": {
      "matchLevel": "none",
      "matchedWords": [],
      "value": "I'm a second-time entrepreneur in Japan. My first startup wasn't a huge success, but I managed to get bought by a public company.<p>In my next startup, I want to build products for US market. There are almost no software product which truly succeeded globally from Japan. Most are copy-cats from somewhere else and dominates Japanese market only. That is enough for most founders and VCs because the economy is still large enough to go public.<p>Now that I've got some capital from the exit, I don't like to just copy something which succeeded in the US. I want to build something original. However, it is getting more and more difficult to sell a product because LLMs are so powerful.<p>Starting from Japan also makes it difficult to enter US market because the requirements from domestic customers makes the product less competitive globally. Japanese enterprises are willing to adapt US products while they expect domestic products are fully customized for them.<p>I'm relatively good at English language compared to most Japanese people because I've worked for all-native-english-speakers startup previously. I think I can communicate but I know my English is awkward. I didn't use AI to write this post in order to express my thoughts directly.<p>Do you think I have a chance to succeed globally by building a software product for US market? Is it too late because AIs are too strong? If you have any advice to me, that would be deeply appreciated."
    },
    "title": {
      "matchLevel": "none",
      "matchedWords": [],
      "value": "Ask HN: Do Japanese entrepreneurs have a chance to succeed in US market?"
    }
  },
  "_tags": [
    "story",
    "author_yusukez",
    "story_50687875",
    "ask_hn"
  ],
  "author": "yusukez",
  "children": [
    50688074
  ],
  "created_at": "2026-11-29T13:49:40Z",
  "created_at_i": 1795960180,
  "num_comments": 0,
  "objectID": "50687875",
  "points": 2,
  "story_id": 50687875,
  "story_text": "I&#x27;m a second-time entrepreneur in Japan. My first startup wasn&#x27;t a huge success, but I managed to get bought by a public company.<p>In my next startup, I want to build products for US market. There are almost no software product which truly succeeded globally from Japan. Most are copy-cats from somewhere else and dominates Japanese market only. That is enough for most founders and VCs because the economy is still large enough to go public.<p>Now that I&#x27;ve got some capital from the exit, I don&#x27;t like to just copy something which succeeded in the US. I want to build something original. However, it is getting more and more difficult to sell a product because LLMs are so powerful.<p>Starting from Japan also makes it difficult to enter US market because the requirements from domestic customers makes the product less competitive globally. Japanese enterprises are willing to adapt US products while they expect domestic products are fully customized for them.<p>I&#x27;m relatively good at English language compared to most Japanese people because I&#x27;ve worked for all-native-english-speakers startup previously. I think I can communicate but I know my English is awkward. I didn&#x27;t use AI to write this post in order to express my thoughts directly.<p>Do you think I have a chance to succeed globally by building a software product for US market? Is it too late because AIs are too strong? If you have any advice to me, that would be deeply appreciated.",
  "title": "Ask HN: Do Japanese entrepreneurs have a chance to succeed in US market?",
  "updated_at": "2026-11-29T14:20:10Z",
  "_sourceUrl": "https://hn.algolia.com/api/v1/search_by_date?tags=ask_hn&hitsPerPage=25",
  "_extractedAt": "2026-11-29T14:32:28.881Z"
}
```

## 4. Direct REST API Call
```bash
curl -X POST "https://api.apify.com/v2/acts/furkan_orbeyi~hn-ask-painpoints-api/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"maxItems": 25}'
```
