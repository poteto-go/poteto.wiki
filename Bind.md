# Body Paramter
You can Bind to the Model by body Parameter

## Bind
Request as below
```sh
{
  "name":"test"
  "mail":"test@example.com"
}
```
You can bind
```go
type User struct {
  Name string `json:"name"`
  Mail string `json:"mail"`
}

func BindUser(ctx poteto.Context) {
  user := User{}
  ctx.Bind(&user)
}

```