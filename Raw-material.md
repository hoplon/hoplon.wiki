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