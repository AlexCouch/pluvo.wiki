# Middleware
Middleware is generally easy to apply in Pluvo. The `enable` functions in the `pluvo` and `router` modules apply a middleware in some way.

```gleam
let jwt_mw = jwt.new("secret")

let api =
pluv
|> pluvo.router
|> router.prefix("api/v1")
|> router.post("/post", create_post.handler)
|> router.enable(jwt_mw)
```
Middlewares are simply functions that wrap the routes it's being applied to. So in this example, it's wrapping the `create_post.handler` function and replacing it in the router. The more middleware you enable, the more it wraps. At the end of the day, the middleware function's final signature is the same as a typical route.

For more information, [this](https://github.com/AlexCouch/pluvo/blob/master/src/pluvo/router.gleam#L91-L124) should help explain in more detail.