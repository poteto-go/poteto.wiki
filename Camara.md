# Camara
Camara is a middleware; It provides security header.
You can use so easily.
It will never be perfect, but be better. Camara is highly recommended.
Inspired by Helmet.

It required >= 0.6.0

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

	e.Register(middleware.CamaraWithConfig(middleware.DefaultCamaraConfig))

	...
}
```