#Microservice
At the moment, we are using `go-kit` as the fundamental base of micro-service. Below are the discoveries, experiences and practices enlightened in the usage of `go-kit`. Hopefully it serves well to anyone who are beginners to micro-services, and of course `go-kit`.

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


## Error Handling


