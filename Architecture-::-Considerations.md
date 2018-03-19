
## Security and Performance Optimization

Some thoughts and scenarios that could happen:

- can I register any URL?
- do I need to confirm the URL I am posting at?
- can I post to other user's URL (DDOS)?
- how can I verify once-only delivery?
- what if the server to be posted is down?
- can I subscribe multiple urls for the same topic?
- are there any retry policy?
- batching requests?
- how do I deal with changes to the event name
- if the callback url is not valid, after posting n amount of errors, it should be unsubscribed automatically, the logs however will persist in a storage so that user can replay the events
- is InfluxDB the best choice to store the logs data?
- can we replace nats with Kinesis for persistence?

