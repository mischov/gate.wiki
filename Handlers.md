


### What is a handler?

Gate handlers are functions that accepts a request and returns something.

```clojure
(defn a-handler
  [request]
  (let [name (get-in request [:params :name])]
    (str "Hello, " name ". I am a handler.")))
```

----------------
### `defhandler`

Manually retrieving params from the request like in the example above means writing the same boilerplate over and over, and that's no fun. Luckily, there's a macro for that: gate.handler/defhandler. The following example creates exactly the same handler as in the previous example.

```clojure
(defhandler
  [name]
  (str "Hello, " name ". I am a handler."))
```

Another problem commonly encountered when writing handlers to is that all params are strings, even when a param represents data that isn't a string, so you often need to transform a param into the appropriate type of data before your app can use it.

In the following example, the function `get-user` requires a user-id as a number. Usually you would have to call `Integer/parseInt` or some similar function on your user-id param before you could pass it to `get-user`, but `defhandler` can make that conversion for you.

```clojure
(defhandler get-user-profile
  [[user-id :int]]
  (let [user (get-user user-id)]
    (render-profile user))
```

There are four methods of conversion currently.


```
  :num
    Attempts to read a parameter as a number of any kind.

    Warning: If your number starts with zero but doesn't
    contain a decimal point, :num will think it is an
    octal. If it wasn't supposed to be an octal, bad
    things will start happening.

  :int
    Attempts to read a parameter into a long, which is the
    standard Clojure representation of an integer.

  :decimal
    Attempts to read a parameter into a double, which is
    the standard Clojure representation of a decimal.

  :keyword
    Attempts to read a parameter into a lowercase keyword.
```