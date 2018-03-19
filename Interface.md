The webhook interface exposes the following methods:

```go
type Webhook interface {
	Register(events ...Event) error
	Unregister(name string) error
	Publish(name string, payload interface{}) error
	Subscribe(name string, fn Func) error
	Post(url string, payload []byte) error
	Disco(name string) error
	Fetch(event string) ([]string, error)
	Enable(resource, event, callbackURL string) error
	Disable(resource, event, callbackURL string) error
}
```

## Details

| Method | Description |
|--      |--           |
| register | Register a new webhook and events that users can subscribe to. If the service already exists, it will be updated. |
| deregister | Remove an existing webhook. |
| publish | Publish the payload to a queue topic. |
| subscribe | Subscribes to the queue topic and a function that handles the payload. |
| post | Make a http `POST` requests to the client |
| disco | Perform a discovery on the given webhook and get the details if it already exists. |
| fetch | Fetch all callback urls for a given event topic. |
| enable | Add a callback url for a given topic. |
| disable | Remove a callback url for a given topic. |
