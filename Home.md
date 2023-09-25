Welcome to the wp-query-push wiki!

### Notes

1. https://github.com/zdmc23/wp-query-push/pull/6/files#r1336005392

### Schema

handle_post_connection

```json
{
  "name": "FB",
  "type": "http",
  "requestData": {
    "url": "https://wearing-lesser-isle-psychiatry.trycloudflare.com",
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