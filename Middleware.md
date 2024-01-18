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

# Builtin Middlewares
Below is a list of builtin middlewares which are freely available through `pluvo/middleware` package.

## Static
Static middleware allows the user to register a static route from which static files can be requested.

```gleam
import pluvo/middleware/static

pub fn main(){
  let static = static.new("/static")
  
  let pluv = pluv.new()
  |> pluvo.enable(static)

  let routes = 
    pluv
    |> pluvo.router
    |> router.get("/", index.handler)

  pluv
  |> pluvo.add_router(routes)
  |> pluvo.start(3000)
}
```

## CORS
CORS (Cross Origin Resource Sharing) can be enabled by using the CORS middleware with or without a config. The config requires some allowed headers, origins, (coming soon) methods.

### Without Config
Here is an example of cors being enabled without a custom config. This enables all origins and headers.
```gleam
import pluvo/middleware/cors

pub fn main(){
  let cors = cors.new()
  
  let pluv = pluv.new()
  |> pluvo.enable(cors)

  let routes = 
    pluv
    |> pluvo.router
    |> router.get("/", index.handler)

  pluv
  |> pluvo.add_router(routes)
  |> pluvo.start(3000)
}
```

### With Config
```gleam

import pluvo/middleware/cors.{type CORSConfig}

pub fn main(){
  let cors = 
  CORSConfig(
    allowed_headers: ["Your-Allowed-Header"],
    allowed_origins: ["your.domain.com"]
  )
  |> cors.with_config
  
  let pluv = pluv.new()
  |> pluvo.enable(cors)

  let routes = 
    pluv
    |> pluvo.router
    |> router.get("/", index.handler)

  pluv
  |> pluvo.add_router(routes)
  |> pluvo.start(3000)
}
```