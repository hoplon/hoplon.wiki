# Simple Examples to Get Started

## Getting Use to the Language

### Setting Up the Project
First you need to run the command in bash after installing boot:
```bash
boot -d boot/new new -t hoplon -n calculator
```

### First Things

Go into the project folder, "calculator" and in the file "build.boot" change the "(speak)" to "(notify)" so that no sound is admitted. Then in a terminal when in the main directory run "boot dev"

### Start Template

The main file that comes in handy is found in the src/ folder and is called "index.cljs.h1". Make sure to use you're favorite editor, obviously it is EMACS. The start of the project looks as follows:

```clojure
(page "index.html")

(html
  (head
    (link :href "app.css" :rel "stylesheet" :type "text/css"))
  (body
    (h1 "Hello, Hoplon!")))
```

### Variables
If you wish to store something, then variables come in handy. Let's change the message for the h1 tag. Add

```clojure
(def top-message "Calculator")
```

Next change the h1 tag to:

```clojure
(h1 top-message)
```

Now the program is as follows:
```
(page "index.html")

(def top-message "Calculator")

(html
  (head
    (link :href "app.css" :rel "stylesheet" :type "text/css"))
  (body
    (h1 top-message)))
```

###
Now comes the more technical part. We will first show the code then explain how it works.

```clojure
(page "index.html")

(def top-message "Calculator")

(html
  (head
    (link :href "app.css" :rel "stylesheet" :type "text/css"))
  (body
   (let [num1 (cell 0)
         num2 (cell 0)]
     (div
      (h1 top-message)
      (p "Add")
      (input :change #(reset! num1  @%))
      (p "Plus")
      (input :change #(reset! num2  @%))
      (p "Answer")
      (h3 (cell= (+ (int num1) (int num2))))))))
```

#### Explanation

The let statement is used for local variables, we create two cells (which are meant for holding data) called num1, and num2.

Next we add an (input which on change (ie. :change) resets (stores) the value of the input box into num1.

Finally we have the ending where it uses a cell= to update the answer to the correct result. The (int num1) means cast it to int. This last (h3 line displays the result.

# Bootstrap
To get Bootstrap working in a project all you need to do is like to the Bootstrap Style sheet.

```clojure
(page "index.html")

(html
  (head
   (link :href "https://maxcdn.bootstrapcdn.com/bootstrap/3.3.7/css/bootstrap.min.css" :rel "stylesheet" :type "text/css"))
   (link :href "app.css" :rel "stylesheet" :type "text/css")
(body
 (div :class "container"
      (div :class "row"
           (div :class "col-sm-4 col-sm-offset-4"
                (h1 "Hello, Hoplon!"))))))
```

I setup a sample index page so that it shows Bootstrap working.