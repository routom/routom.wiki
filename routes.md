Routes are defined as a hash map where the keys are route identifiers and the values are the route descriptors which include the om class (i.e. `defui`) and any nested routes.

``` clojure
(defui Home ...)
(def routes {:home {:ui Home}}
```

Routes can have nested routes. Say you want to include a navigation bar for many components. Rather than render the navbar in every component's render function, make the navbar a parent route. A route defines sub-routes via the `:sub-routes` keyword

``` clojure
(defui NavBar ...)
(defui Page1 ...)
(defui Page2 ...)
(defui Page3 ...)

(def routes
  {:nav-bar 
    {:ui NavBar
     :sub-routes
      {:page1 {:ui Page1}
       :page2 {:ui Page2}
       :page3 {:ui Page3}}}})

```



``` clojure
(defui NavBar
  static om/IQuery
  (query [_] [:nav/title]
  Object
  (render [this]
    ; render the nav bar here
    (my-nav-bar-component)
    ; render the child route(s)
    (om/children this)
))
```