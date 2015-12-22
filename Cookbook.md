# Namespaces

Splitting your work into multiple namespaces is good practice, and keeps your code manageable and clean. For some, it might not be immediately obvious how to do this in hoplon, given the `.cljs.hl` extension.  Treat it like any clojure/script namespace by creating a new file, and declaring your namespace. This file should have the `.cljs.hl` extension.

```
;; reusable_components.cljs.hl
(ns my-project.reusable-components
  (:require [clojure.string :as string]))

(defelem my-namespaced-component
  [{:keys [first-attr second-attr]} children]
  (div :class "reduce-reuse-recycle" 
    children))
```

Then in your `index.cljs.hl` file:

```
;; index.cljs.hl
(page "index.html"
  (:require [my-project.reusable-components :as c])
  
  (html
    (body
      (c/my-namespaced-component
         :first-attr "herp" 
         :second-attr "derp"
         (div "Hello World!")))))
```

For your other `.cljs.hl` files that don't use `page`, such as other namespaced components, the behavior is no different from any clojure or clojurescript file.

# Attribute inheritance

Custom elements can wrap around other elements, modifying the attributes of the latter.
A simple example:

```
(defelem gift-wrapper
  [_ [child]]
  (child :class "gift"))

(gift-wrapper (div :class "give this child a"))

;; renders:
;; <div class="give this child a gift"></div>
```

For a more useful example, we borrow from hoplon's twitter boot strap code found here: https://github.com/hoplon/twitter-bootstrap/blob/master/src/hoplon/twitter/bootstrap.cljs.hl

```
(defelem active
  [{:keys [state]} [kid]]
  (kid :class (cell= {:active state})))
```

This allows us to keep `kid`'s classes presentational.

This neat trick extends to other attributes like the click event.

```
(defelem wrapper
  [{:keys [click]} [child]]
  (child :click click))

(wrapper 
  :click #(println "test1")
  (div 
    :click #(println "test2")
    "test1 and test2 will show in console."))
```

Of course, use in moderation.