#Microservice
At the moment, we are using `go-kit` as the fundamental base of micro-service. Below are the discoveries, experiences and practices enlightened in the usage of `go-kit`. Hopefully it serves well to anyone who are beginners to micro-services, and of course `go-kit`.

The content of this article gets better and better overtime, the objective is to accumulate knowledges and wisdoms and pack under one compact file.

Some of them will be the sudden of enlightenment or understanding on a particular topic (micro-service). But I do for-see more of them will be first written on the issue ticket, and eventually when it gets matured, its essence shall be extracted and consolidated here. 

## Data Flow
Below illustrates an overview of how data flows in micro-services.

```sh
http-request -> [DECODE] -> [ENDPOINT (API)] -> [ENCODE] -> http-response
```                                

### service code(source file) organisation

Theoretically, one service = single folder(package) = single `.go` file. That means, in a single `.go` file, there will be:
- http-request decode function.
- http-response encode function.
- endpoint wrapper.
- service APIs.
- struct (data-model)

Although we could, but we don't have to, it's not hard to predict that each `x-service/am-the-only-file.go` has long lines of codes, and that could be bad for maintenance. 

So Instead, we could break them up into several files, and arranging them according to their cohesiveness.
- service.go : interface, implementation, apis.
- endpoint.go : request/response struct, endpoint wrapper.
- transport.go : encode/decode func, url-handlers setup.


## Error Handling

