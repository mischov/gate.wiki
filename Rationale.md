In an attempt to advance the state of Clojure url routing, Gate:

1. Represents routes as data structures instead of macros.
1. Allows simple application of middleware to both individual routes and groups of routes.
1. Routes via a trie router, providing faster routing for large route sets.
1. Focuses on promoting clear, maintainable code.

#### Gate represents routes as data structures instead of macros.

Clojure data structures just make better routes than Clojure macros.

Clojure is all about manipulating data structures so, when your routes are data, you have a whole language of tools available to generate, nest, combine, inspect, and otherwise manipulate those routes.

Macros are far more brittle and difficult to manipulate.

#### Gate allows simple application of middleware to both individual routes and groups of routes.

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
       [{:name :hello-world
         :path "/hello"
         :get  (fn [_] "Hello, World!")
         :middleware [make-it-uppercase]}])
    ```

3. Wrap a family of routes in middleware- child routes inherit middleware from their parents.

    ```clojure
    (defrouter app
      [{:name admin-routes
        :path "/admin"
        :middleware [admin-only]
        :children [{:name :delete-stuff
                    :path "/delete-stuff"
                    :delete delete-stuff}
                   {:name :launch-the-missiles
                    :path "/launch-the-missiles"
                    :post launch-missiles}]}])
    ```

4. Wrap a single method of a route in middleware.

    ```clojure
    (defrouter app
      [{:name :blog-post
        :path "/post/:slug"
        :get  view-post
        :post {:handler edit-post
               :middleware [admin-only]}}])
    ```

#### Gate routes via a trie router, providing faster routing for large route sets.

Many url routers work by checking each request against a big list of all an application's routes and returning the first match. This works, but for apps with large route-sets it means potentially checking a whole lot of routes.

Gate tries to avoid much of this work by searching a trie of possible routes instead.

#### Gate focuses on promoting clear, maintainable code.

There are other libraries out there that represent routes as data structures (Pedestal and Polaris, for example), but those libraries tend to favor the use of vectors to represent routes.

```clojure
;; Pedestal

[:hello
 ["/hello" {:get  hello-world
            :post no-go}
  [:greeter
   ["/:name" {:get hello-name}]]]]

;; Polaris

["/hello" :hello {:GET  hello-world
                  :POST no-go}
  ["/:name" :greeter hello-name]]
```

Gate chooses to represent routes with maps because the result, though more verbose, is clearer and easier to maintain.

```clojure
{:name :hello
 :path "/hello"
 :get  hello-world
 :post no-go
 :children [{:name :greeter
             :path "/:name"
             :get  hello-name}]}
```