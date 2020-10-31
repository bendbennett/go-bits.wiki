This example uses channels, waitgroup and timeouts to make concurrent, bounded http requests.

## [main.go](https://github.com/bendbennett/go-bits/blob/main/concurrency/http/main.go)

![](https://github.com/bendbennett/go-bits/blob/main/concurrency/http/img/main.png)
<img src="https://github.com/bendbennett/go-bits/blob/main/concurrency/http/img/main.png" width="693">

1. A context with a timeout is created for use in cancelling ongoing goroutines.
2. An http client is created with a timeout specifying the time limit for requests.
3. A new [request client](https://github.com/bendbennett/go-bits/blob/main/concurrency/http/request/client.go#L16) is created.  
4. Calling `client.GetResultChannel` returns a channel of [result](https://github.com/bendbennett/go-bits/blob/main/concurrency/http/request/client.go#L26).
5. We range over the channel of `result` and output either the status code from a successful request or the error from an unsuccessful request.

## [client.go](https://github.com/bendbennett/go-bits/blob/main/concurrency/http/request/client.go)

![](https://github.com/bendbennett/go-bits/blob/main/concurrency/http/img/client_1.png)

![](https://github.com/bendbennett/go-bits/blob/main/concurrency/http/img/client_2.png)

![](https://github.com/bendbennett/go-bits/blob/main/concurrency/http/img/client_3.png)