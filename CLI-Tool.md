Note: This is yet to be completed.

The CLI Tools allows you to perform CRUD on the Webhooks API and also register the callback urls.

## Creating a new webhook

```bash
$ go-hook create \
  --name "book" \
  --description "Book Webhook service serving additional events" \
  --events "book.create, book.update, book.delete"
```

## Delete webhook

```bash
$ go-hook delete --name "book"
```

## List webhook

```bash
$ go-hook list --name "book"
NAME    CREATED    EVENTS
book    1 day ago  book.create, book.update, book.delete
```

## List webhook subscribers

```bash
$ go-hook list \
  --name "book" \
  --events "book.create, book.update"
NAME    CREATED    EVENT         URL
book    1 day ago  book.create   http://localhost:4000, http://localhost:3000
book    1 day ago  book.update   N/A
```

## Subscribe to callback url

```bash
$ go-hook register \
  --event book.create \
  --url http://localhost:4000
```

## Unsubscribe to callback url

```bash
$ go-hook unregister \
  --event book.create \
  --url http://localhost:4000
```