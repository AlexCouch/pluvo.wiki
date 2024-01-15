# Basic Setup and Starting the Server
In your main function, you must create a new `Pluvo` object, which gives you everything you need to setup your app.

To start the server with a port, you can simply pipe the `Pluvo` object into `pluvo.start(3000)`.
```gleam
pub fn main(){
  let pluv = pluvo.new()

  pluv
  |> pluvo.start(3000)
}
```

# Routes
The `Pluvo` type has a constructor `Pluvo` which holds a `Router` object. This object is used with the `router` module to register each endpoint with their paths and their handlers. A route is simply a function which is called when a request comes in for a specific path. We use `router.get` for GET handlers, and `router.post` for POST handlers.

To do this, piping your `Pluvo` object (or just calling it normally) into `pluvo.router` will yield you a router object, which you can then pipe into `router` module functions.
```gleam
let base = pluv
|> pluvo.router
|> router.get("/", index.handler)
```

Doing this essentially allows you to group routes together so you can apply certain properties to them, such as middleware. But they won't be just registered automatically, you have to pass it into `pluvo.add_router` for it to take effect.
```gleam
pub fn main(){
  let pluv = pluvo.new()

  let base = pluv
  |> pluvo.router
  |> router.get("/", index.handler)

  pluv
  |> pluvo.add_router(base)
  |> pluvo.start(3000)
}
```
Now in your project src directory, create a directory called `routes`. In here you will put all your routes into their own functions.
```
|- src
  |- routes
    |- index.gleam
  |- app.gleam
```
This is where you will do everything you need to write your endpoint's logic. Continue on to the `Routes and Routers` page to learn more. However, for this we will write a very simply handler. But I encourage you to go to the `Routes and Routers` page to learn more.
```gleam
pub fn handle(ctx: Context) -> Response{
  ctx
  |> context.text("Hello, world!")
}
```
This is the simplest route you can make with pluvo. Let's break it down:

1. `handle` is the typical name for a route handler function. Each of these go into their own files and registered accordingly.
2. `ctx: Context` is the context of the request, this includes things such as the response handle and a new response object, as well as path parameters.
3. `Response` is the return type and is used to respond to the client. You don't need to worry about making it yourself, as the `context` module and any middleware you have applied to the route will handle all of that for you.
4. `ctx |> context.text("Hello, world!")` is the response created as text to say "Hello, world!" to the client. This is mostly how responses will be done. Libraries can be used to handle other scenarios not provided by the `context` module.

# Middleware
Middleware is a bit more involved but we will pretend that there is a CORS middleware available.

Middleware can either be setup on a router or on your entire app.
```gleam
let pluv = pluvo.new()
|> pluvo.enable(cors.middleware)
```
The middleware is a captured function which allows pluvo to have just pass in the route and the request context when the underlying route handler is called. Applying the `CORS` midddleware like this means that we have CORS applied to every route.
```gleam
let base = pluv |> pluvo.router
|> router.get("/", index.handler)
|> router.enable(CORS.middleware)
```
When doing it like this, on a router specifically, it only applies to those routes in the same router.