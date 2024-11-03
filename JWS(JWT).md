# JWS(JWT)
Verifying Signed JWT token.
it required `>=0.13.0`

## Create JWT Claims & Sign
For exmaple, when login
```go
type user struct {
	name string `json:"name"`
}

func generateUserClaims(user user, time_duration time.Duration) *jwtUserClaims {
	return &jwtUserClaims{
		user.name,
		jwt.RegisteredClaims{
			ExpiresAt: jwt.NewNumericDate(time.Now().Add(time_duration)),
		},
	}
}

func Login(ctx poteto.Context) {
	claims := generateUserClaims(u, time.Hour*14*24)
	token := jwt.NewWithClaims(jwt.SigningMethodHS256, claims)
	tk, _ := token.SignedString([]byte("secret")) // Sign
	...
}
```

## Required JWT Token when request
```go
func main() {
	p := poteto.New()
	jwsConfig := NewPotetoJWSConfig(
		"user", []byte("secret"),
	)
	p.Register(JWSWithConfig(jwsConfig))
	...
}
```

## How it works
It verifies if token is valid.

If Bearer token not provided, returns BadRequestError.
If token is invalid returns UnauthorisedError.
Of course, you can handle the error what you want in controller( or handler).

