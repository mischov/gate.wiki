#### Gate:

1. Represents routes as data instead of as macros.
1. Decomplects handler creation from route creation.
1. Allows simple application of middleware to both groups of routes and individual routes.
1. Stays fast, even when routing over large sets of routes.

#### Gate represents routes as data instead of as macros.

Clojure is all about manipulating data, so when your routes are data you have a whole language of tools available to generate, nest, combine, inspect, and otherwise manipulate them.

#### Gate decomplects handler creation from route creation.

Request handlers aren't routes, so why link the creation of the two?

#### Gate allows simple application of middleware to both groups of routes and individual routes.

Sometimes you want to wrap your whole application in middleware, but it should be just as easy to only wrap a single route or group of routes. Gate lets you:

1. Wrap your whole application in middleware.

    ```clojure
    (defrouter app
      [... Your Routes ...]
      {:middleware [...]}
    ``` 

2. Wrap a single route in middleware.

    ```clojure
    (defrouter app
       [{:path "/hello"
         :get  (fn [_] "Hello, World!")
         :middleware [make-it-uppercase]}])
    ```

3. Wrap a family of routes in middleware - child routes inherit middleware from their parent.

    ```clojure
    (defrouter app
      [{:path "/admin"
        :middleware [admin-only]
        :children [
                   {:path "/delete-stuff"
                    :delete delete-stuff}
                   {:path "/launch-the-missiles"
                    :post launch-missiles}]}])
    ```

4. Wrap a single method of a route in middleware.

    ```clojure
    (defrouter app
      [{:path "/post/:slug"
        :get  view-post
        :post {:handler edit-post
               :middleware [admin-only]}}])
    ```

#### Gate stays fast, even when routing over large sets of routes.

Many url routers work by checking each request against a big list of all an application's routes and returning the first match. If the set of routes to check is large, many routes may be unnecessarily checked before finding a match and performance can slow.

Gate searches a trie of possible routes instead and so avoids much of the unnecessary work.