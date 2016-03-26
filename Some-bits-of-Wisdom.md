#Microservice
At the moment, we are using `go-kit` as the fundamental base for micro-services contruction. Below are the discoveries, experiences and practices enlightened in the usage of `go-kit`. Hopefully it serves well to anyone who are beginners to micro-services, and of course `go-kit`.

##Notes
The content of this article gets better and better overtime, the objective is to accumulate knowledges and wisdoms and pack under one compact file.

Some of them came from the sudden of enlightenment or understanding on a particular topic in micro-services. But most of them firstly written as an issue ticket, and eventually when it gets matured, its essence will be extracted and consolidated here. 

## Data Flow
Below illustrates an overview of how data flows in micro-services.

```sh
http-request -> [DECODE] -> [ENDPOINT (API)] -> [ENCODE] -> http-response
```                       

`go-kit` was created to abstract away the repetitive patterns, the follow code-snippet demonstrates the core in `go-kit`:

```go
// ServeHTTP implements http.Handler.
func (s Server) ServeHTTP(w http.ResponseWriter, r *http.Request) {
	ctx, cancel := context.WithCancel(s.ctx)
	defer cancel()

	for _, f := range s.before {
		ctx = f(ctx, r)
	}

	request, err := s.dec(r)
	if err != nil {
		s.logger.Log("err", err)
		s.errorEncoder(w, BadRequestError{err})
		return
	}

	response, err := s.e(ctx, request)
	if err != nil {
		s.logger.Log("err", err)
		s.errorEncoder(w, err)
		return
	}

	for _, f := range s.after {
		f(ctx, w)
	}

	if err := s.enc(w, response); err != nil {
		s.logger.Log("err", err)
		s.errorEncoder(w, err)
		return
	}
}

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

1. In the case of error, immediately (or add context) return back to caller (microservice-client).
2. In http context, error is returned in a form of 2 important attributes: `{status-code, message}`. 
3. Errors could possibly arises from these stages (decode, api, encode), and each stage has their respective error status-code to return.


If we assumed the above as the golden rules to proper error handing, How did `go-kit` score?

- [x] In the case of error, immediately (or add context) return back to caller (microservice-client).
- [x] In http context, error is returned in a form of 2 important attributes: `{status-code, message}`. 
- [x] Errors could possibly arises from these stages (decode, api, encode), and each stage has their respective error status-code to return.



Here's how error being handled and returned to client in `go-kit` (by default):

```go
func defaultErrorEncoder(w http.ResponseWriter, err error) {
	switch err.(type) {
	case BadRequestError:
		http.Error(w, err.Error(), http.StatusBadRequest)
	default:
		http.Error(w, err.Error(), http.StatusInternalServerError)
	}
}
```

As you may have observed, the default error handling offers by `go-kit` pretty general and limited:
- `BadRequestError` are fired upon error returns by DECODER. (which is correct & should be enforced)
-  Any possible errors return by API/ENCODER will be regarded as `StatusInternalServerError`. (no good, you want to be able to specify the error code)
- There is no way to specify status-code, error returns from each stage supplies only the error message. (how to fix this??)

To solve the item#2, use `errorEncoder`.

```go
// ServerErrorEncoder is used to encode errors to the http.ResponseWriter
// whenever they're encountered in the processing of a request. Clients can
// use this to provide custom error formatting and response codes. By default,
// errors will be written as plain text with an appropriate, if generic,
// status code.
func ServerErrorEncoder(f func(w http.ResponseWriter, err error)) ServerOption {
	return func(s *Server) { s.errorEncoder = f }
}
```

### Error Handling: Decoding
- [x] **400 Bad Request:** The request could not be fulfilled due to the incorrect syntax of the request.

Often occurs when the arguments are missing from json.body, much unlikely cases would be from: header, url, query-params, because it can be enforced with `mux-router`.  


