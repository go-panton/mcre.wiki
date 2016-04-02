This section accumulates cool/common design techniques used in Golang.

## The Golden-Contract

```go
type contract interface{} // which contains job requirements/specifications
```

## The Guy

```go
// which gets pretty powerful by composition technique (learning).
type guy struct{} 
```

**1. are distinguished by unique attributes**
```go
type genius struct{
  charm int
  iq    int
} 
```

**2. know some skills to get a job deal offers by other people/company.**
```go
type worker struct{
} 

func (*worker) Job() { }
```

**3. wears different identity.** 
```go
type jony struct {
    s supervisor // struct
    f father     // struct
    h husband    // struct
} 
```

**4. then, form a company and looking to hire with contract.**
```go
type entrepreneur struct{
   c contract
} 
```

### Powerful Effects

In addition to what's described above: the primitive of power, plus enabling of function pointer, this is what you get:

1. middleware-effect (fn pointer)
2. long-term-relationship-effect (interface, struct)
3. option-effect (fn pointer)
4. indiscriminate-effect (embrace diversity instead of inheritance: men, women, black, white, short, tall, stupid. As long you has skill for job)
5. mocking-effect (interface, struct)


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