# Logger
- `Poteto` has SetLogger
- You can call ctx.Logger().XXX() from context

## Version
It requires `>=0.18.0`

## How to use
- your logger interface
```go
type logger struct {
  log *logrus.Logger
}

type Logger interface {
  Info(args ...any)
}

func NewLogger() Logger {
  log := logrus.New()
  log.Out = os.Stdout
  return &logger{
    log: log,
  }
}

func(l *logger) Info(args ...any) {
  ...
}
```

- SetLogger
```go
p := poteto.New()
logger := NewLogger()
p.SetLogger(logger)
```

- And you can call from context
```go
func handler(ctx poteto.Context) error {
  ctx.Logger().(Logger).Info("logged")
}
```