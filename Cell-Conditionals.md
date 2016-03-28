they're still using static allocation, objects are cached

[10:09] 
but they are removed from and reinserted into the dom

[10:09] 
like for example:

[10:09] 
 ```(if-tpl pred?
  (div "hello")
  (div "world"))
```

[10:09] 
there will be only one div in the DOM

[10:10] 
depending on whether the `pred?` cell is true or false

[10:10] 
but the divs are constructed only once

[10:10] 
so

[10:10] 
 ```(if-tpl pred?
  (do (.log js/console "making div 1") (div "one"))
  (do (.log js/console "making div 2") (div "two")))
```

[10:11] 
if you then do

[10:11] 
 ```(with-interval 1000 (swap! pred? not))
```

[10:11] 
you will have in the DOM the two divs alternating every second

[10:11] 
but the console will only show two lines of output

[10:12] 
because the elements are constructed only once

[10:12] 
and lazily, so "making div 2" will not be logged until the `pred?` cell is false

[10:12] 
that's the static allocation part

[10:13] 
is that waht you were asking?