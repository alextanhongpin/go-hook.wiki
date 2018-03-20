The API contains CRUD operations for the webhooks and also subscribers.

| Method | Endpoint | Description | 
|--      |--        |--           |
| GET    | `/webhooks` | Get a list of webhook subscriptions | 
| POST   | `/webhooks` | Create a webhook with the list of events to be subscribed, and the callback url | 
| DELETE | `/webhooks` | Clear all registered webhooks |
| GET    | `/webhooks/{webhookId}` | Get the info for a specific webhook |
| PUT    | `/webhooks/{webhookId}` | Update the info for a specific webhook |
| DELETE | `/webhooks/{webhookId}` | Delete a webhook by id |
| GET    | `/webhooks/{webhookId}/events` | Get the list of events for the webhook |
| GET    | `/webhooks/{webhookId}/events/{eventId}` | Get the subscribed urls to a particular events |
