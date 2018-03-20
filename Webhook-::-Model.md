`Webhook` model:

```js
{
  "id": "",
  "name": "book",
  "description": "Publishes CUD events",
  "version": "1.0.0",
  "created_at": "",
  "updated_at": "",
  "events": [Event],
  "is_enabled": false
}
```

`Event` model:

```js
{
  "id": "",
  "parent": "book",
  "name": "book.create",
  "created_at": "",
  "updated_at": "",
  "count": 0,
  "version": "0.0.1",
  "batch_size": 10,
  "retry_policy": {},
  "callback_urls": [],
  "url": "http://webhooks/{id}/events/{id}" 
}
```