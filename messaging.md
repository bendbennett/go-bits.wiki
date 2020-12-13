This is a simple implementation of message publishing using [RabbitMQ](https://www.rabbitmq.com/) and a [Go RabbitMQ Client Library](https://github.com/streadway/amqp).

```
cd go-bits/messaging
docker-compose up
go run -race main.go
```

## [main.go](https://github.com/bendbennett/go-bits/blob/main/messaging/main.go)
<img src="https://github.com/bendbennett/go-bits/blob/main/messaging/img/main.png" width="688">

1. A connection manager is created and handles:
    * Initial connection to RabbitMQ and automated re-connection if the connection is closed.
    * Obtaining a server channel (not to be confused with a _go channel_).
2. Connection to RabbitMQ is initiated.
3. A queue is configured.
4. A message publisher is created.
5. Loop is used to publish messages.

## [connection.go](https://github.com/bendbennett/go-bits/blob/main/messaging/message/connection.go)
### Create Connection Manager
<img src="https://github.com/bendbennett/go-bits/blob/main/messaging/img/connection_1.png" width="476">

Configuration for the connection manager is passed to `NewConnManager` and used to set:
* The address for RabbitMQ.
* The retry interval. 
* The maximum number of retry attempts.

### Initiate Connection
<img src="https://github.com/bendbennett/go-bits/blob/main/messaging/img/connection_2.png" width="589">

1. A new connection is created on the connection manager struct by calling `dial()`.
2. `NotifyClose` registers a listener (a channel of `*amqp.Error`) and assigns it to `notifyConnClose` on the connection manager struct.
    * If the connection is closed normally, the channel will be closed.
    * If there is a connection error, the channel will receive a pointer to an `Error`. 
3. A _go routine_ is started to handle reconnecting to RabbitMQ if the connection is closed.

#### Handle Reconnection
<img src="https://github.com/bendbennett/go-bits/blob/main/messaging/img/connection_3.png" width="946">

1. The `reconnect` func blocks waiting for context cancellation or
2. for a connection error, or for the connection to be closed. 
3. The number of retries relative to the maximum permitted number of retries is checked.
4. The `dial` func is called to attempt to establish a connection.
5. If `dial` returns an error then the process blocks until context is cancelled or 
6. the retry interval has passed.
7. If the connection is successful then `NotifyClose` is called (see above)
8. and `reconnect` calls itself.

## [queue.go](https://github.com/bendbennett/go-bits/blob/main/messaging/message/queue.go)
<img src="https://github.com/bendbennett/go-bits/blob/main/messaging/img/queue.png" width="596">

1. A channel is obtained from the connection.
2. An exchange is declared.
3. A queue is declared.
4. The queue is then bound to the exchange.

## [publisher.go](https://github.com/bendbennett/go-bits/blob/main/messaging/message/publisher.go)
### Create Publisher
<img src="https://github.com/bendbennett/go-bits/blob/main/messaging/img/publisher_1.png" width="852">

* `NewPublisher` returns a pointer to a populated struct.

### Publish Message
<img src="https://github.com/bendbennett/go-bits/blob/main/messaging/img/publisher_2.png" width="755">

1. A channel is obtained from the connection.
2. `Confirm` puts the channel in _confirm mode_ in order to verify that all messages have been successfully received by the server.
3. A message is published on the channel.
4. The `select` blocks until either the publishing is confirmed and acknowledged or a timeout has been triggered waiting for the notification and confirmation.

