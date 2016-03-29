# Cell Conditionals

Statically allocated dom conditionals around javelin cells.

DOM objects are conditionally inserted/removed based on the cell values. When objects are removed they are cached for future cell changes.

> A small demo...

```clj
    (def pred? (cell= true))

    (if-tpl pred?
      (div "hello")
      (div "world"))

    //in dom
    <div "hello">
```

> A caching demo...

```clj
    (if-tpl pred?
      (do (.log js/console "making div 1") (div "one"))
      (do (.log js/console "making div 2") (div "two")))
```

Thanks to caching the div is only constructed once! Alternating `pred?` every second will swap div's...

```clj
    (with-interval 1000 (swap! pred? not))
```

However the console will only show two lines of output. Additionally construction is lazy, so div's will only be created once they are designated by `pred?`.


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