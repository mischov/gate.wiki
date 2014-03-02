Clojure already has a number of strong libraries for url routing, so why should you consider using Gate?

1. Data makes better routes than macros.
1. Code needs to be clear and maintainable.
1. Granular application of middleware is awesome.


### Data makes better routes than macros.

Compojure is a great library that has served the Clojure community wonderfully, but Clojure data structures make better routes than Clojure macros.

Using data structures for routes makes it easier to generate, nest, combine and otherwise manipulate them (Clojure is all about manipulating data structures). Macros are far less flexible.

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