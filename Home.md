Welcome to the wp-query-push wiki!

### Notes

1. https://github.com/zdmc23/wp-query-push/pull/6/files#r1336005392
2. When using alongside https://github.com/DiscipleTools/disciple-tools-theme, you must allowlist the URL path (`/wp-json/wp-query-push/v1/query`) via `Settings (D.T)` -> `Security` -> `API Whitelist` (at the bottom)

### Schema

handle_post_connection

```json
{
  "name": "Test",
  "type": "http",
  "requestData": {
    "url": "https://example.com",
    "headers": [
      {
        "key": "Content-Type",
        "value": "application/json"
      },
      {
        "key": "Authorization",
        "value": "Bearer 123xyz"
      }
    ]
  }
}
```

handle_post_scheduled_task

```json
{
  "query": "SELECT * FROM wp_options;",
  "start_dt": "2023-03-04T20:28",
  "interval": "daily",
  "connection": "2"
}
```

### Developer API

```bash
curl -X POST -H "Content-Type: application/json" -H "X-API-Key: 123xyz" -d @query.json "https://example.com/wp-json/wp-query-push/v1/query"
```

where `query.json`:

```json
{"statement":"SELECT * FROM wp_options LIMIT 10;"}
```