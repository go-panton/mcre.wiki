This section accumulates cool/common design techniques used in Golang.

## The Golden-Contract

```go
type contract interface{} // which contains job requirements/specifications
```

## The Genius
```go
type genius struct{} // which gets pretty powerful by composition technique.
```

#### wants to outsource. 
```go
type genius struct{
   c contract
} // which gets pretty powerful by composition technique.
```

#### wants a job. 
```go
type genius struct{
} 

func (*genius) Job() { }
```

#### has unique characteristics 
```go
type genius struct{
  charm int
  iq    int
} 
---

## Options


```go
// ServerOption sets an optional parameter for servers.
type ServerOption func(*Server)
```

```go
// Server wraps an endpoint and implements http.Handler.
type Server struct {
	ctx          context.Context
	e            endpoint.Endpoint
	dec          DecodeRequestFunc
	enc          EncodeResponseFunc
	before       []RequestFunc
	after        []ResponseFunc
	errorEncoder func(w http.ResponseWriter, err error)
	logger       log.Logger
}
```

```go
// NewServer constructs a new server, which implements http.Server and wraps
// the provided endpoint.
func NewServer(
	ctx context.Context,
	e endpoint.Endpoint,
	dec DecodeRequestFunc,
	enc EncodeResponseFunc,
	options ...ServerOption,
) *Server {
	s := &Server{
		ctx:          ctx,
		e:            e,
		dec:          dec,
		enc:          enc,
		errorEncoder: defaultErrorEncoder,
		logger:       log.NewNopLogger(),
	}
	for _, option := range options {
		option(s)
	}
	return s
}
```

Even though it allows configurations, but still, you can't access to Server's private attributes, to do that, you need a wrapper that is provided by Server itself, as shown below:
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
