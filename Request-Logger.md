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