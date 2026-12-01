# dockerhub-official-images — Apify Actor, MCP Server & n8n Template

Extract clean, structured JSON data from `https://hub.docker.com/v2/repositories/library/?page_size=25` in seconds — with **zero headless browser overhead** (`http-json` engine) and **Pay-Per-Event** pricing (`$0.004` per item).

- **Live Apify Store Page:** https://apify.com/furkan_orbeyi/dockerhub-official-images
- **Apify Actor ID:** `furkan_orbeyi/dockerhub-official-images`
- **Compatible with:** Claude Desktop, Cursor, n8n, Make, Zapier, LangGraph, CrewAI

---

## 1. Connect to Claude / Cursor (MCP)
Add this block to your `claude_desktop_config.json` or Cursor MCP config:

```json
{
  "mcpServers": {
    "apify-dockerhub-official-images": {
      "command": "npx",
      "args": [
        "-y",
        "@apify/actors-mcp-server",
        "--actors",
        "furkan_orbeyi/dockerhub-official-images"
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
  "name": "centos",
  "namespace": "library",
  "repository_type": "image",
  "status": 1,
  "status_description": "active",
  "description": "DEPRECATED; The official build of CentOS.",
  "is_private": false,
  "star_count": 7780,
  "pull_count": 1187532435,
  "last_updated": "2022-12-09T19:13:54.287062Z",
  "last_modified": "2024-10-16T13:48:34.145251Z",
  "date_registered": "2013-04-30T20:54:08Z",
  "affiliation": "",
  "media_types": [
    "application/vnd.docker.container.image.v1+json",
    "application/vnd.docker.distribution.manifest.list.v2+json"
  ],
  "content_types": [
    "image"
  ],
  "categories": [],
  "storage_size": 25907042872,
  "source": null,
  "_sourceUrl": "https://hub.docker.com/v2/repositories/library/?page_size=25",
  "_extractedAt": "2026-12-01T19:00:29.291Z"
}
```

## 4. Direct REST API Call
```bash
curl -X POST "https://api.apify.com/v2/acts/furkan_orbeyi~dockerhub-official-images/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"maxItems": 25}'
```
