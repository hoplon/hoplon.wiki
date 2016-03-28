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


micha [10:38 AM] 
https://www.cs.cmu.edu/Groups/AI/html/cltl/clm/node162.html <-- alan found that
17.5. Fill Pointers
Fill Pointers

[10:38] 
seems like a similar concept in some ways

[10:39] 
the idea of having a pool of things, some of which are cached and not "visible" at the moment

[10:39] 
with a pointer pointing to the end of the visible things

[10:39] 
that's sort of like what loop-tpl does

[10:40] 
except for the part that each item in the pool updates according to the mad hatter tea party "everyone move down one" type of thing

[10:41] 
like the table is set with the same dishes, but the people move one space to the left or whatever

[10:41] 
the dishes being the allocated dom elements, and the people being the data

flyboarder [10:41 AM] 
right sorta like array pop push

[10:42] 
where the data just cycles through the positions

micha [10:42 AM] 
right, and the positions update their state accordingly

flyboarder [10:42 AM] 
gotchya (edited)

micha [10:43 AM] 
like same place setting, different diner sitting at that place at the table

[10:43] 
> It is important to note that vector elements not in the active region are still considered part of the vector.

[10:43] 
from that common lisp page

[10:44] 
> An implication of this rule is that vector elements outside the active region may not be garbage-collected.

[10:44] 
there is a similarity there

[10:45] 
i think an animated gif is called for

[10:45] 
that would be the best way to explain it probably

[10:45] 
with a little animation