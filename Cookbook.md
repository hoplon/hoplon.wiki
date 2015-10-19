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