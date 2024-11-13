# Timeout

## Version
It requires `>=0.17.0`.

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