A .cljs.hl file is almost the same as a .cljs file. There are two differences:

1. The .cljs.hl file includes the hoplon and [javelin](https://github.com/hoplon/javelin) namespaces. And
1. It can optionally begin with a page form rather than a ns form.

The hoplon compiler uses the page form to know how to make the html files and such. When the hoplon compiler compiles a .hl file into an html file and a cljs file, it only reads the first form (the `page` declaration). The rest of the file is left as-is, hoplon doesn't even look in there.

The conversion from .hl -> .cljs just involves adding `(:require [javelin.core :refer [cell ...]])` and `(:require-macros [javelin.core :refer [cell= ...]])` to the ns declaration, because cljs itself doesn't support `(:require [javalien.core :refer :all])`.
