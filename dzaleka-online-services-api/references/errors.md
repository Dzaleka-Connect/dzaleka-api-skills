# Error Handling

The API returns standard HTTP status codes. When an error occurs, the response body contains a JSON object with a `status` of `"error"` and a descriptive `message`.

## Error Response Format

```json
{
  "status": "error",
  "message": "Search query must be at least 2 characters long"
}
```

## Common Status Codes

| Code | Meaning | Description |
|------|---------|-------------|
| **400** | Bad Request | The request was invalid (e.g., missing parameters, validation failed). |
| **404** | Not Found | The requested resource or endpoint does not exist. |
| **429** | Too Many Requests | Rate limit exceeded (approx. 60 req/min). Back off and retry. |
| **500** | Server Error | An internal error occurred. Log this and try again later. |

## Handling Errors

Agents should always check the `status` field in the response.

```javascript
if (data.status === 'error') {
  console.error("API Error:", data.message);
}
```
