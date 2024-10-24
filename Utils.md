# Utils

```sh
go get github.com/poteto0/poteto/utils@version
```

## Yaml Parser
Set Yaml file
```yaml
allow_origins:
  - "*"
allow_methods:
  - "GET"
  - "PUT"
  - "POST"
  - "DELETE"
```

& load
``` go
func main() {
  source, _ := os.ReadFile("cors.yaml")
  corsConfig := middleware.CORSConfig{}
  if err := utils.YamlParse(source, &corsConfig); err != nil {
    fmt.Println(err)
  }

  p.Register(middleware.CORSWithConfig(corsConfig))
  ...
}
```