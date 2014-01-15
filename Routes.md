A Gate route is a Clojure map consisting of two required fields (`:name` and `:path`), a variable number of optional request-method fields (ie `:get`, `:post`, etc) and two other optional fields (`:middleware` and `children`).

```
Route

  :name
    (Required, Keyword)
    The name of the route, used to reverse engineer urls.

  :path
    (Required, String)
    A string representing the path of the route. Must begin with
    "/". Follows convention that "/:..." matches a sub-path, and
    "/*..." is a catch-all.

  :get|:post|:head|:put|:delete|:trace|:connect|:options|:any
    (Optional, Fn|{:handler Fn :middleware [Fn]})
    A keyword representing an HTTP method is paired with either
    an uncalled function representing a handler, or a map with
    the keys :handler and :middleware. :handler is an uncalled
    handler function, :middleware is a sequence of uncalled ring
    middleware functions.

    More than one of http-method key can be included in a
    route.
  
  :middleware
    (Optional, [Fn])
    A sequence of uncalled ring middleware functions. 

  :children
    (Optional, [Route])
    A seq of other routes. Children share path and middleware with
    their parents.
```