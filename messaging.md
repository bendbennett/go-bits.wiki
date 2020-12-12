This is a simple implementation of message publishing using [RabbitMQ](https://www.rabbitmq.com/) and a [Go RabbitMQ Client Library](https://github.com/streadway/amqp).

```
cd go-bits/messaging
docker-compose up
go run -race main.go
```
## [main.go](https://github.com/bendbennett/go-bits/blob/main/messaging/main.go)
<img src="https://github.com/bendbennett/go-bits/blob/main/messaging/img/main.png" width="688">

1. A connection manager is created and handles:
    1. 