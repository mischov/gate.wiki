Currently Gate middleware is just standard ring middleware, but Gate does a few things which makes it even nicer to use.

```clojure

;; A lot of the time you'll find ring middleware used like this:

(defn standard-middleware-wrapper
  [handler]
  (-> handler
      add-authorization-middleware ; requires session middleware
      add-session-middleware))
      
;; This works, but it could be improved upon.

;; Firstly, when you wrap a handler that way, it's in reverse order.
;; Authorization-middleware requires session-middleware, but
;; authorization-middleware is listed first. In Gate, dependence is
;; top to bottom or left to right, so it reads more logically.

(def gate-middleware
   [add-session-middleware add-authorization-middleware])

;; Next, because each route map in gate has its own list of
;; middleware, it's easy to apply middleware to only the routes
;; you want it applied to.

;; In this example, accessing "/gate-rocks" is open to anybody,
;; while accessing "/gate-rocks/edit" invokes the middleware
;; require-admin.
(def post-routes
  {:name :view-post
   :path "/:post-id"
   :get  view-post
   :children [{:name :edit-post
               :path "/edit"
               :middleware [require-admin]
               :get  view-edit-post
               :post edit-post}]})

;; Child routes also inherit middleware from their parents.
;; In the example above, if :view-post had the middleware
;; [log-view], :edit-post would have the middleware
;; [log-view require-admin]

;; gate.middleware also includes a convinience macro, defcomp,
;; that combines middleware often used together to a single
;; middleware.

;; This defcomp, also part of gate.middleware, is the equivalent
;; of Compojure's compojure.handler/api.
(defcomp api
  wrap-params
  wrap-nested-params
  wrap-keyword-params)

;; Finally, if you want to apply middleware to all routes in
;; a router, the seq of that middleware can be defined as
;; :middleware in the settings map of create-router or defrouter. 
  
```