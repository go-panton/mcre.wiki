# Data Flow
Below illustrates how data flows in micro-services.

```sh
http-request -> [DECODE] -> [ENDPOINT (API)] -> [ENCODE] -> http-response
```                                