# Debugging

## Print from formula cells

If you want to see how the `thingy-cell` cell changes
you can always do `(cell= (pr :thingy thingy-cell))`

# Cells within cells

> Can formula cells have dynamic set of inputs?
>
> Can the propagation graph structure be influenced by the contents of cells?
> Or is it fixed at the point when the 'lifted' functions returned by `formula` are invoked?

See more here: https://gist.github.com/ds300/e999180e504c81bae0f3

# Known Issues and Workarounds

## SVG `viewBox` and Other Case Sensitive Attributes

Due to the way jQuery deals with adding and removing classes to DOM Elements, class names are converted to lower case. In the event of attributes that are case sensitive like `viewBox` in SVGs, you must override the `do!` multimethod.

e.g.
```
(defmethod do! :viewBox
	[elem _ value]
	(if (= false value)
		(.removeAttribute elem "viewBox")
		(.setAttribute elem "viewBox" value)))
```

## `loop-tpl` cannot be a child of a custom component

`loop-tpl` is the way by which hoplon manages a dynamic list of children in a DOM node, adding and removing children from the node as the cell changes. If the parent is a custom element, which will not "exist" on the dom, it cannot be added to or removed from.

```
(defelem custom-component
  [_ children]
  (div children))

;; Below will not work
(custom-element
  (loop-tpl :bindings [item items]
    (div item)))
```

Instead, for the time being, you will have to wrap the loop-tpl in a containing div (or any other html element that can sensibly contain another element)

```
(custom-element
  (div
    (loop-tpl :bindings [item items]
      (div item))))
```

