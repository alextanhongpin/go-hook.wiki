There are several solutions that can be implemented to design a working WebHook:

- **Inline HTTP Request**: Whenever an event is triggered, loop through all the subscribers and send a `POST` request. This is not recommended, as it becomes the sender's responsibility to deal with failures/retries etc. Besides, it doesn't scale well when the number of subscribers increase.
- **Create a DB Queue**: For each notification to be send out, create a new database record. This requires a separate process to query new notifications and send them. This solution does not require additional dependencies, although it is a little hard to scale.
- **Use a proper Queue**: There are several queue systems that can be considered when designing your webhook - Kinesis, Kafka, RabbitMQ, ActiveMQ, Redis, Nats etc. Whenever a new event is triggered, the payload will then be sent through the queue to a worker that will process (optional) and send then notifications.
- **Batch**: If the API is going to send a large number of hooks at the same time, it is probably better to bundle them together into a single hook. For example, Facebook aggregates changes and sends them in batch at most once every 5 seconds, or when the number of unsent changes exceeds 1000.

## Reference

- [WebHooks vs WebSub: Which is better for real-time event streaming?](https://nordicapis.com/webhooks-vs-websub-which-one-is-better-to-stream-your-events-in-real-time/)