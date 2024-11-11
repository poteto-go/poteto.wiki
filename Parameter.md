# Parameter

## PathParameter
- `>=0.16.1`
return (string, bool).
```go
func XXX(ctx poteto.Context) error {
  if param, ok := ctx.PathParam("param"); !ok {
    ...
  }
  ...
}
```

- `>=0.5.0` && `<0.16.1`
```go
func XXX(ctx poteto.Context) error {
  param := ctx.PathParam("param")
  ...
}
```

## QueryParameter
param num needs `<=32`

- `>=0.16.1`
return (string, bool).
Array case: []string{"hello", "world"} -> "hello,world", true
```go
func XXX(ctx poteto.Context) error {
  if param, ok := ctx.QueryParam("param"); !ok {
    ...
  }
  ...
}
```

- `>=0.8.0` && `<0.16.1`
```go
func XXX(ctx poteto.Context) error {
  param := ctx.QueryParam("param")
  ...
}
```

## BodyParameter
You can see this
https://github.com/poteto0/poteto/wiki/Bind