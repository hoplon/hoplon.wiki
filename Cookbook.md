* [Cell Printing](#cell-printing)
* [Namespaces](#namespaces)
* [Attribute Inheritance](#attribute-namespaces)
* [Dragging](#dragging)
* [Lenses with Javelin RPCs](#lenses-with-javelin-rpcs)

# Cell Printing

If you want to see how the `thingy-cell` cell changes
you can always do `(cell= (pr :thingy thingy-cell))`

# Namespaces

Splitting your work into multiple namespaces is good practice, and keeps your code manageable and clean. For some, it might not be immediately obvious how to do this in hoplon, given the `.cljs.hl` extension.  Treat it like any clojure/script namespace by creating a new file, and declaring your namespace. This file should have the `.cljs.hl` extension.

```clojure
;; reusable_components.cljs.hl
(ns my-project.reusable-components
  (:require [clojure.string :as string]))

(defelem my-namespaced-component
  [{:keys [first-attr second-attr]} children]
  (div :class "reduce-reuse-recycle" 
    children))
```

Then in your `index.cljs.hl` file:

```clojure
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

```clojure
(defelem gift-wrapper
  [_ [child]]
  (child :class "gift"))

(gift-wrapper (div :class "give this child a"))

;; renders:
;; <div class="give this child a gift"></div>
```

For a more useful example, we borrow from hoplon's twitter boot strap code found here: https://github.com/hoplon/twitter-bootstrap/blob/master/src/hoplon/twitter/bootstrap.cljs.hl

```clojure
(defelem active
  [{:keys [state]} [kid]]
  (kid :class (cell= {:active state})))
```

This allows us to keep `kid`'s classes presentational.

This neat trick extends to other attributes like the click event.

```clojure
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

# Dragging

The `on` multimethod is useful here.
(TODO: Flesh this out)

```clojure
(defmethod on! :drag
  [elem event callback]
  (let [mousedown? (atom false)]
    (when-dom elem
      (fn []
        (.mousedown (js/jQuery elem)
                    (fn [ev]
                      (reset! mousedown? true)))
        (.mouseup (js/jQuery elem)
                  (fn [ev]
                    (reset! mousedown? false)))
        (.mousemove (js/jQuery elem)
                    (fn [ev]
                      (if @mousedown?
                        (callback ev))))))))
```

# Lenses with Javelin RPCs

Lenses can be used with rpc calls to update parts of a cell. In this case, we create a lens that simply concatenates new posts to the existing list of posts. We specify a timestamp and quantity so the server can know which and how many posts to send.

```clj
(defc posts [])

(defn get-posts-older-than [timestamp qty]
  (let [new-posts (cell= posts
                         (partial swap! posts concat))]
    ;; It doesn't actually matter what new-posts returns. The important bit is swap!
    ((mkremote 'app.api/get-posts-older-than new-posts error loading)
     timestamp qty)))
```

The programmer might then have the app call `get-posts-older-than` when the user scrolls to the bottom of the screen, sending the timestamp of the bottom-most post.
