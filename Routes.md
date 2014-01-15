A route in Gate is a Clojure map that requires the keys `:name` and `:path`, and can optionally contain any combination of request-method keys (ie `get`, `post`, etc) as well as the optional keys `:middleware` and `children`.

```clojure
{:name :hello-world
 :path "/hello"
 :get  (fn [req] "Hello, World!")
 :middleware [gate.middleware/api]}
```

-----------------
### Required Keys

The only required keys for a gate are `:name` and `:path`.

```clojure
{:name :valid-route
 :path "/"}
```

#### `:name`

A route name is a Clojure keyword that is used to identify a route. 

Route names are used primarily for reverse-routing (ie. generating a url from a route name).

#### `:path`

A route path is a string representing and abstracted url. It must start with a `/`, and can contain any of the following elements, separated by `/`.

- ##### Literal

   A literal segment of a path is a literal representation of that portion of the path.

   For example, in the the path `/hello/world`, `hello` and `world` are literal segments.

- ##### Variable

   A variable segment of a path begins with a `:` and matches anything before the next `/`.

   The path `/hello/:name` would match the url `/hello/world` or `/hello/github`, and the value of :name would be associated with that keyword in the `:params` and `:path-params` keys of a request.

- ##### Catch-all

   A catch-all segment of a path begins with a `*` and matches everything from there until the end of the path string.

   `/hello/*name` would match `/hello/world`, but it would also match `/hello/world/here/is/a/cuppa`. Like variable segments, catch-alls associate the string they match with a keyword of their name (ie *name would be :name) in the `:params` and `:path-params` of a request.

-------------------
### Request-Methods

Route maps can also contain one or more keys indicating how they would react if a request is made to a route they match. A keyword representing a particular type of HTTP method is paired with a handler function that will be called if that method is used to make a request matching the route path. In the following example, the route indicates that if a GET request is made to "/hello/github", the route will return the text "Hello, github! It's been a while!".

```clojure
{:name :greeter
 :path "/hello/:name"
 :get  (fn [req] 
         (let [{:keys [name]} (get req :params)]
           (str "Hello, " name "! It's been a while!")))}
```

#### Available Methods

The keywords following keywords are available to use in route maps as possible methods:

```clojure
:get :post :head :put :delete :trace :connect :options :any
```

The only keyword not representing an actual HTTP method is `:any`, which will match any method of request.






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