# Pluvo Compared to Wisp
Pluvo is not the first web framework in gleam, however, it is the first to be as feature rich, high level, and productive as it is. Wisp is too simple and requires a lot of boilerplate to get started. Handlers have to apply their own middleware, and users can only register one handler and do the routing themselves. Take a look [here](https://github.com/gleam-wisp/wisp/tree/main/examples/0-hello-world).

Pluvo doesn't do that. Pluvo instead removes the boilerplate so you can get to the point and just focus on the business logic yourself. **Pluvo is designed with productivity in mind**.

## Setup Comparison
In Wisp, the user must register a single handler to mist and no more than that.
```gleam
let assert Ok(_) =
    wisp.mist_handler(router.handle_request, secret_key_base)
    |> mist.new
    |> mist.port(8000)
    |> mist.start_http
```
In Pluvo, the user just registers paths and their assigned routing handlers. No need to write the router themselves.
```gleam
pub fn main(){
  let pluv = pluvo.new()
  
  let router = 
  pluv
  |> pluvo.router
  |> router.get("/", index.handler)

  pluv
  |> pluvo.add_router(router)
  |> pluvo.start(3000)
}
```
As you can see, with pluvo, there's a lot more happening in much less code when you account for both the main function and the handler function. Not only am I able to handle the routing, route paths, (and as you'll see shortly, path parameters) all in just one line of code, I can do a bit more with my routes.

## Routing
In Wisp, the user handles the routing, with pattern matching on the route, which isn't the best way to handle bigger API's where there are groups of routes with similar properties. This puts more boilerplate demand on the user and also requires the user to do the routing logic themselves.
```gleam
pub fn handle_request(req: Request) -> Response {
  use _req <- web.middleware(req)

  // Wisp doesn't have a special router abstraction, instead we recommend using
  // regular old pattern matching. This is faster than a router, is type safe,
  // and means you don't have to learn or be limited by a special DSL.
  //
  case wisp.path_segments(req) {
    // This matches `/`.
    [] -> home_page(req)

    // This matches `/comments`.
    ["comments"] -> comments(req)

    // This matches `/comments/:id`.
    // The `id` segment is bound to a variable and passed to the handler.
    ["comments", id] -> show_comment(req, id)

    // This matches all other paths.
    _ -> wisp.not_found()
  }
}
```
However, in Pluvo, the user simply describes the route's request path and what function handles it, and it just works. In our pluvo example, we have a separate file called `routes/index` with a function called `handler`.
```gleam
import routes/index

pub fn main(){
  let pluv = pluvo.new()
  
  let router = 
  pluv
  |> pluvo.router
  |> router.get("/", index.handler)

  pluv
  |> pluvo.add_router(router)
  |> pluvo.start(3000)
}
```
Just with the same exact example in Pluvo, we are able to essentially do the same thing as two separates pieces of code. The route handler we have called `index.handler` is provided a `Context` object which holds references to the Request and Response. the `pluvo/context` module provides multiple functions to easily create the response with as little code as possible.
```gleam
pub fn handler(ctx: Context) -> Response(ResponseData) {
  ctx
  |> context.text("Hello, world!")
}
```
A simple hello world example is much smaller and simpler.

### Path Parameters
Route paths can also have parameters in them, with which the route handlers can use via the `context` module.
```gleam
//app.gleam
import routes/index

pub fn main(){
  let pluv = pluvo.new()
  
  let router = 
  pluv
  |> pluvo.router
  |> router.get("/user/:id", user.handler)

  pluv
  |> pluvo.add_router(router)
  |> pluvo.start(3000)
}

//routes/user.gleam
pub fn handle(ctx: Context) -> Response{
  let user_id = 
  ctx
  |> context.get_param("id")

  ctx
  |> context.text("Hello, user " <> user_id)
}
```
I don't need to do the pattern matching myself, Pluvo takes care of that for me.

### Route Groups
Routers can be created multiple times to create multiple routers, which essentially act as groups. They can apply a route prefix automatically when provided one and apply middleware just to that router.
```gleam
pub fn main(){
  let pluv = pluvo.new()

  let log_mw = 
  logger.default_config
  |> logger.with_config

  let router = 
  pluv
  |> pluvo.router
  |> router.get("/user/:id", user.handler)

  let api =
  pluv
  |> pluvo.router
  |> router.post("/post", create_post.handler)
  |> router.enable(jwt_mw)

  pluv
  |> pluvo.enable(log_mw)
  |> pluvo.add_router(router)
  |> pluvo.add_router(api)
  |> pluvo.start(3000)
}
```

## Middleware
Middleware in Wisp is manually applied in the boilerplate, as seen in the above example, however, in Pluvo, middleware is simply enabled during setup and it just works.
```gleam
import routes/index
import middlewares/logger

pub fn main(){
  let pluv = pluvo.new()

  let log_mw = 
  logger.default_config
  |> logger.with_config

  let router = 
  pluv
  |> pluvo.router
  |> router.get("/user/:id", user.handler)

  pluv
  |> pluvo.enable(log_mw)
  |> pluvo.add_router(router)
  |> pluvo.start(3000)
}
```
This allows middleware to be quite customizable, not having to apply it myself. It acts as a stack and is applied in order as it's enabled. Also, middlewares can be applied to various router's according to what I want, which means that I can easily add a JWT authentication middleware for an api.
```gleam
import routes/index
import middlewares/logger

pub fn main(){
  let pluv = pluvo.new()

  let log_mw = 
  logger.default_config
  |> logger.with_config

  let jwt_mw =
  jwt.new("secret")
  |> jwt.on_error(on_error) //on_error would be a handle to a function that can act as a fallback route
  |> jwt.with_config

  let router = 
  pluv
  |> pluvo.router
  |> router.get("/user/:id", user.handler)

  let api =
  pluv
  |> pluvo.router
  |> router.post("/post", create_post.handler)
  |> router.enable(jwt_mw)

  pluv
  |> pluvo.enable(log_mw)
  |> pluvo.add_router(router)
  |> pluvo.add_router(api)
  |> pluvo.start(3000)
}
```
With Pluvo, I'm able to achieve a lot of configuration with a lot less code. I can configure as many middlewares as I want, create however many routes as I want, grouped however I want, in a simple and elegant way.