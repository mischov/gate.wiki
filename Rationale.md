Clojure already has a number of strong libraries for url routing, so why should you consider using Gate?

1. Data makes better routes than macros.
1. Code needs to be clear and maintainable.
1. Granular application of middleware is awesome.
1. Grouping different methods of the same route together makes sense and reduces duplication.
1. Reverse-routing can help reduce errors.


### Data makes better routes than macros.

Compojure is a great library that has served the Clojure community wonderfully, but Clojure data structures make better routes than Clojure macros.

Clojure is all about manipulating data structures so, when your routes are data, you have a whole language of tools available to generate, nest, combine, and otherwise manipulate those routes.

Macros are far more brittle and difficult to manipulate.

### Code needs to be clear and maintainable.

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

### Granular application of middleware is awesome.

Sometimes you want to wrap your whole application in middleware, but it should also be easy to only wrap a single route or group of routes as well. Gate lets you:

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

### Grouping different methods of the same route together makes sense and reduces duplication.

```clojure
; Gate

{:name :post
 :path "post/:id"
 :get  render-post
 :post edit-post
 :delete delete-post}

; Compojure

(GET "post/:id" req
  (render-post req))
(POST "post/:id" req
  (edit-post req))
(DELETE "post/:id" req
  (delete-post req))
```
