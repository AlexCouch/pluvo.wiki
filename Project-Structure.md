# Overview
With Pluvo, you can organize your files however you want, but I simply want to show an example of how a pluvo project can be structured.

```
|-app
  |- app.gleam
  |- routes
    |- index.gleam
    |- login.gleam
    |- register.gleam
    |- user
      |- view.gleam
      |- logout.gleam
      |- delete.gleam
      |- create_post.gleam
      |- follow.gleam
      |- home.gleam
    |- posts
      |- view.gleam
      |- like.gleam
      |- share.gleam
      |- delete.gleam
    |- search.gleam
  |- middleware
    |- jwt.gleam
    |- cors.gleam
    |- postgres.gleam
    |- redis.gleam
  |- scripts
    |- sql
      |- tables
        |- create_users.sql
        |- create_posts.sql
      |- users
        |- new_user.sql
        |- update_user.sql
        |- delete_user.sql
        |- follow_user.sql
      |- posts
        |- new_post.sql
        |- update_post.sql
        |- delete_post.sql
        |- share_post.sql
        |- like_post.sql
```
This example is a (obviously) a social media app. Here's a breakdown of it:

## app.gleam
This is your entry point file, which is named in the project's `gleam.toml`, is where you will do your initialization. Here you will initialize all your routes, setup your middleware, and anything else you need to do, and start the server. More details on this in other pages.

## routes/
This is where all your routes go. Any subdirectory here should be considered a "group". The `view.gleam` file allows for getting the information request to render a user or post. So each file is essentially its own endpoint.

## middleware/
This is where you can add extra functionality to automatically execute in the background whenever a route with middleware applied to it is requested. For example, the endpoints under `routes/user/` should be given an authentication middleware to automatically do user authentication. With the `middleware` directory, each middleware is given its own file which you can do lots of customization with. For example, if you want a user's auth to expire and simply redirect to the login page, you can provide an auth middleware that function to do so.

## scripts/
This is an extra thing that I would do to organize my SQL code. With an SQL middleware that provides this functionality. I can simply register my scripts and call upon them as I need to from endpoints that have the middleware applied to it.