Attribute Providers extend Hoplon Elements with additional, reusable behaviours. Any element can make use of local attributes to customize behaviour, without needing to implement an attribute provider.

```clojure
(defelem intro [attr kids]
  (let [title (:title attr)          ;;Local :title attribute
        attr  (dissoc attr :title)]  ;;Remove :title from attribute map
    (div (h1 title)                  ;;Local use of :title
      (div attr kids))))             ;;Use remaining attributes from map
```

Attribute Providers operate on the DOM Element itself and are not part of the element definition. Hoplon makes use of default browser behaviour when invoking attributes either with the on! or do! multimethod. This default behaviour can be replaced by defining a new attribute or overriding the existing attributes.

```clojure
(defmethod hoplon.core/on! :myclick
  [elem key val]
  (let [e (js/jQuery elem)]
    (.on e "click" val)))
```

By default `boot-hoplon` will auto include the `hoplon.jquery` attribute provider unless another provider is given to the `:refers` option of the `(hoplon)` task. This is to maintain backwards compatibility.

Hoplon currently includes the following Attribute Providers:

|  Built-In Providers  |
|  :----------------:  |
|  hoplon.jquery       |
|  hoplon.goog         |
