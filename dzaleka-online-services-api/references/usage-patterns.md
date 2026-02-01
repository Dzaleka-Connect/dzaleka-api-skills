# Usage Patterns & Agent Guidance

## Recommended Patterns

### Handle Response Wrappers
Every successful response is wrapped in a JSON object.
- **Lists & Search:** `{ "status": "success", "results": [...] }`
- **Docs:** `{ "status": "success", "data": { "docs": [...] } }`

**Always** check `status === 'success'` before attempting to access `results` or `data`.

### Fetch Once, Cache Often
- Collections change infrequently (daily or weekly).
- Cache results for at least 5-10 minutes to respect rate limits.

### Prefer Search Over Bulk Fetch
- Use `/api/search` when you need filtered data across multiple categories.
- Example: Finding "education" related items in "services" and "resources".
  `GET /api/search?q=education&collections=services,resources`

## Anti-Patterns

❌ **Assuming Flat Arrays:**  
Never assume `fetch('/api/services')` returns `[...]`. It returns `{ results: [...] }`.

❌ **Hard-Coding Schema Fields:**  
Fields like `contact` or `socialMedia` may be empty or missing. Handle `undefined` values gracefully.

❌ **Repeated Polling:**  
Do not poll endpoints in a tight loop. If you hit a 429, implement an exponential backoff.
