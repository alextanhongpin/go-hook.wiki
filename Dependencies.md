The package has the following dependencies, but not limited to:

- Nats as the messaging queue
- Consul as the key-value store
- uuid for unique key generation

## Installing dependencies

```bash
# Queue
go get github.com/nats-io/go-nats

# Server
go get github.com/nats-io/gnatsd

# UUID
go get github.com/satori/go.uuid

# Consul
go get github.com/hashicorp/consul/api
```
