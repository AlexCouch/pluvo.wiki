# Routes
A route is simply a request path mapped to a callback function (called a handler) to handle that request. However, Pluvo will do some extra stuff behind the scenes to provide each handler with a context of the current request. See [context](https://github.com/AlexCouch/pluvo/wiki/Context) for more.

A route can be put into its own file under `routes`.
```gleam
//routes/index.gleam
pub fn handler(ctx: Context) -> Response{
  ctx
  |> context.text("Hello, world!")
}
```
A simple route uses the context object to return a response.

# Routers
A `router` is an object that allows for grouping related routes together to apply common properties to them. This means that [middleware](https://github.com/AlexCouch/pluvo/wiki/Middleware) can be applied to the routes in that router but not in other routes.
```gleam
let api =
pluv
|> pluvo.router
|> router.post("/post", login.handler)
|> router.enable(jwt_mw)
```
In this example, the `jwt_mw` will only be applied to the `api` router.

Router's can also have a prefix.
```gleam
let api =
pluv
|> pluvo.router
|> router.prefix("api/v1")
|> router.post("/post", login.handler)
|> router.enable(jwt_mw)
```
This will put the prefix "api/v1" before all route paths so that "/post" becomes "/api/v1/post". A prefix can also be carried on from another router with `with_prefix".
```gleam
let api =
pluv
|> pluvo.router
|> router.prefix("api/v1")
|> router.post("/post", login.handler)
|> router.enable(jwt_mw)

let users =
pluv
|> pluvo.router
|> router.with_prefix(api, "users")
...
```
This will apply the prefix "api/v1" to the new prefix "users" to make "api/v1/users".