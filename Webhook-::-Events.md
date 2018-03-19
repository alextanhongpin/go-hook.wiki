TODO: Add more details on how to name the events/best practices etc.


## Homogenous/Heteregenous Events

Homogenous events can be different events for the same resource, e.g. `books:get`, `books:create`.

Heteregenous events can be different events and different resources, e.g. `books:create`, `users:create`.

It is preferable to store each event and each resource in a new row to simplify query. Caching can be done through Redis too to reduce calls to the database, and each worker can just point to a redis cluster.

## Internal and External Webhook

If the webhook is open for public to consume (e.g. Slack, Github), then it will require certain authorization. The identity of the creator needs to be embedded during the creation of the webhook too.
