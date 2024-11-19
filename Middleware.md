# RequestLogger
## Version
It requirs `>=0.15.1`.

## How to Use
Example for logrus https://github.com/sirupsen/logrus.

```go
func main() {
  p := poteto.New()
  log := logrus.New()
  logConfig := middleware.DefaultRequestLoggerConfig
  logConfig.LogHandleFunc = func(ctx poteto.Context, rlv middleware.RequestLoggerValues) error {
    if rlv.Error == nil {
      log.WithFields(logrus.Fields{
        "method":    rlv.Method,
        "routePath": rlv.RoutePath,
        "status":    rlv.Status,
      }).Info("request")
    } else {
      log.WithFields(logrus.Fields{
        "method":    rlv.Method,
        "routePath": rlv.RoutePath,
        "status":    rlv.Status,
      }).Error("request")
    }
    return nil
  }
  
  p.Register(middleware.RequestLoggerWithConfig(logConfig))
}
```

# Camara
Camara is a middleware; It provides security header.
You can use so easily.
It will never be perfect, but be better. Camara is highly recommended.
Inspired by Helmet.

## Version
It requires >= 0.6.0

## Header & DefaultValue
|Header|Default|
|------|-------|
|Content-Security-Policy|default-src 'self';base-uri 'self';block-all-mixed-content;font-src 'self' https: data:;frame-ancestors 'self';img-src 'self' data:;object-src 'none';script-src 'self';script-src-attr 'none';style-src 'self' https: 'unsafe-inline';upgrade-insecure-requests|
|X-Frame-Options|SAMEORIGIN|
|Strict-Transport-Security|max-age=15552000; includeSubDomains|
|X-Download-Options|noopen|
|X-Content-Type-Options|nosniff|
|Referrer-Policy|no-referrer|

## How to Use
```go:main.go
package main

import (
	"net/http"

	"github.com/poteto0/poteto"
        "github.com/poteto0/poteto/middleware"
)

func main() {
	p := poteto.New()

	p.Register(middleware.CamaraWithConfig(middleware.DefaultCamaraConfig))

	...
}
```

# Timeout

## Version
It requires `>=0.17.0`.

## How to use
```go
type MyTimeoutResponse struct {
  Message string `json:"message"`
}

func main() {
  p := poteto.New()
  p.Register(
    middleware.TimeoutWithConfig(
      middleware.TimeoutConfig{
        Limit: time.Second * 30,
        TimeoutResponse: MyTimeoutResponse{
          Message: "gateway time out",
        },
      },
    ),
  )
}
```

It returns JSONResponse with StatusGatewayTimeout