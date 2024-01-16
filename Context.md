# Context
Context is an object which represents the context of the current request and its response. The handler is given the context to get data from the request and put data into the response. The `context` module provides functions for easily doing common operations on the context.

## Responses
There are various functions that one can use for creating responses, and all they require is the provided `ctx` variable.
```gleam
pub fn handler(ctx: Context) -> Response{
  ctx
  |> context.text("Hello, world!")
}
```
Other functions include `html` and `error` (more to come).