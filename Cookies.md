# Cookies
Cookies can easily be created using the `cookie` module.

First, a new cookie has to be created with `context.new_cookie`. Then, the `cookie` module can be used to set its properties. Finally, calling `context.set_cookie(cookie)` will set the cookie into the response headers.
```gleam
pub fn handler(ctx: Context) -> Response{
  let cookie =
  ctx
  |> context.new_cookie
  |> cookie.set("test", "sup")
  |> cookie.expire(60*5) //5 minutes

  ctx
  |> context.set_cookie(cookie)
  |> context.text("Hello, here's a cookie!")
}
```
To read the cookie later on, say in a middleware, `context.get_cookie` is called. 
Middleware example:
```gleam
pub fn auth(route: Route, ctx: Context) -> Response{
  case ctx |> context.get_cookie("token"){
    Some(auth) -> {
      //Validate auth token
      ctx
      |> route.method.handler
    }
    None -> {
      ctx
      |> context.set_status(401)
      |> context.error("No authentication token found!")
    }
  }
}
```