# API Endpoints

All endpoints are accessed via the base URL: `https://services.dzaleka.com/api`

## List Collections

These endpoints return a list of items.

**Method:** `GET`

| Path | Description | Result Wrapper | Key |
|------|-------------|----------------|-----|
| `/api/services` | List community services | `{ "status": "success", "results": [...] }` | `results` |
| `/api/events` | List upcoming events | `{ "status": "success", "results": [...] }` | `results` |
| `/api/resources` | List digital resources | `{ "status": "success", "results": [...] }` | `results` |
| `/api/news` | List news articles | `{ "status": "success", "results": [...] }` | `results` |
| `/api/photos` | List photo gallery items | `{ "status": "success", "results": [...] }` | `results` |
| `/api/jobs` | List job opportunities | `{ "status": "success", "results": [...] }` | `results` |
| `/api/docs` | List documentation pages | `{ "status": "success", "data": { "docs": [...] } }` | `data.docs` |

## Search

Search across one or all collections.

**Method:** `GET` \
**Path:** `/api/search`

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `q` | string | Yes | Search query (min 2 chars) |
| `collections` | string | No | Comma-separated list of collections to search (e.g., `events,news`) |
| `limit` | number | No | Max results per collection (default: varies) |

**Response Format:**
```json
{
  "status": "success",
  "results": {
    "events": [...],
    "news": [...]
  }
}
```
