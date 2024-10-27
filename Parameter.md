# Parameter

## PathParameter
required `>=0.5.0`
```go
func XXX(ctx poteto.Context) error {
  param := ctx.PathParam("param")
  ...
}
```

## QueryParameter
required `>=0.8.0`

param num needs `<=32`

```go
func XXX(ctx poteto.Context) error {
  param := ctx.QueryParam("param")
  ...
}
```

## BodyParameter
You can see this
https://github.com/poteto0/poteto/wiki/Bind