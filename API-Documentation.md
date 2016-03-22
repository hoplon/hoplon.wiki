Complete API documentation is still TODO.

## defelem
```clojure
(defelem name [attr-map children] body)
```
`defelem` is mostly syntactic sugar for `defn` to help cleanly separate the two arguments for "attributes" and "children". `attr-map` is a mapping from attr to attr-value, and `children` is a list of child elements.

Defining an element via `defelem` (as opposed to `defn`) can be useful if you want to use the special hoplon syntax for elements, as in:
```clojure
(defelem custom-element
  [{:keys [attr1 attr2 attr3] children}]
  ...)

(custom-element 
  :attr1 val1
  :attr2 val2
  :attr3 val3
  (div :attr11 val11
    "foo")
  (div :attr12 val12
    "bar"))
```

The custom element defined by `defelem` also supports a simpler syntax without the "unwrapping" of the `attr-map`.

```clojure
(custom-element
  {:attr1 val1
   :attr2 val2
   :attr3 val3}
  (div {:attr11 val11}
    "foo")
  (div :attr12 val12
    "bar"))
```

This is useful if you wish to dynamically assign attributes. As you can see in the above example, the div containing "foo" uses this form.

If the element to be defined is one that doesn't require many parameters, `defn` will suffice.

```clojure
(defn custom-element-2 []
  (div :class "predefined-class"
    "foobar"))

(custom-element-2)
```

---
In the meantime,
please have a look at the auto-generated
[crossclj documentation](https://crossclj.info/ns/hoplon/latest/hoplon.core.cljs.html)
to explore the Hoplon API.