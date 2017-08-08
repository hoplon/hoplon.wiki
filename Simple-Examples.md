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

#
I will continue working on this tutorial as I better understand the language.