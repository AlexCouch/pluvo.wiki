# Creating Middleware
To create middleware is rather simple. But first we must define what middleware is.

In Pluvo, `middleware` is simply a function that is called before a route handler is called. More specifically, it wraps a route and produces a new route that calls on that route. This means that middleware can wrap other middleware, but it's arbitrarily applied.

## Basic Example
A basic example of middleware is simply creating a cookie that says "Hello, world!" which expires after 5 minutes. To do this, a function which takes a `Route` and a `Context`. Internally, the middleware function is captured so it takes the `Route` object and returns a new route handler.
```gleam
import pluvo/route.{type Route}
import pluvo/context.{type Context}

pub fn my_middleware(route: Route, ctx: Context){
  let cookie = ctx
  |> context.new_cookie
  |> context.set("test", "hello, world!")
  |> context.expire(60*5)

  ctx
  |> context.set_cookie(cookie)
  |> route.method.handler
}
```
In this example, we are simply creating a new cookie with our "Hello, world!" in it and we set it to expire 5 minutes from now. Then we set it in the context, which adds the cookie to the response, and the pass the context to the route.

In a scenario where there's multiple middleware being applied, the first one in the list will call the given route's handler, which is also a middleware, and that will call it's given route, and so on. Until finally the original route is called.

# Libraries
A library can be provided with middleware to give more functionality to the user. This means that a configuration function can be used to generate a new middleware function.
```gleam
import pluvo/middleware.{type Middleware}

pub type MyConfig{
  MyConfig(message: String)
}

pub fn with_config(config: MyConfig) -> Middleware{
  my_middleware(config, _, _)
}

pub fn my_middleware(config: MyConfig, route: Route, ctx: Context) -> Response{
  let cookie = ctx
  |> context.new_cookie
  |> context.set("message", config.message)
  |> context.expire(60*5)

  ctx
  |> context.set_cookie(cookie)
  |> route.method.handler
}
```
This is a simple example of how a configuration could be created for a middleware.
```gleam
let mw = 
MyConfig("Sup")
|> my_middleware.with_config

pluv
|> add_router(router)
|> pluvo.enable(mw)
|> pluvo.start(3000)
```
This example allows a user to configure the middleware so that the cookie says what they want instead of just "Hello, world!".

Furthermore, libraries can be provided to allow easily working with the underlying data structures within routes. For example, a database middleware could provide functions for easily registering and executing sql files and routes can simply call them.
```gleam
let user_sql =
sql.new
|> sql.prefix("scripts/sql")
|> sql.file(from: "create_user.sql", called: "create_user")
|> sql.file(from: "delete_user.sql", called: "get_user")
//And so forth
```
And call upon them from within route handlers
```gleam
use user <- sql.exec("get_user")
```
This is of course an example, no middleware has yet been made but some will come soon. When middleware is created, these examples will be updated.