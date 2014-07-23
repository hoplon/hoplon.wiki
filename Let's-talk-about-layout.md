This is a space to gather ideas for new layout engine concepts we can implement in Hoplon applications.

## Functionality

There's probably a load of prior art out there, but just going off the top of my head for a moment, here's the kind of things I'd like to be able to do. Mainly inspired by the layout tools in, um, Powerpoint.

#### Alignment

* Alignment of element (top/left/bottom/centre/anchor point) within page
* Alignment of element within viewport
* Alignment of element with other elements (this could involve circular references)

#### Distribution

* 1-dimensional distribution of multiple elements
* 2-dimensional distribution of multiple elements (e.g. decent grids with auto/proportional rows/columns)

#### Management

* Layout and content are orthogonal
* Layout can be switched depending on screen resolution/device.


## TodoMVC for Layout Engines

This is where we can establish specifications for a reference application in the style of [TodoMVC][2].

## References

* [Discussion on the Hoplon discourse site][3]
* [Solved by FlexBox][1]

[1]: http://philipwalton.github.io/solved-by-flexbox/
[2]: http://todomvc.com
[3]: http://hoplon.discoursehosting.net/t/lets-talk-about-layout/223