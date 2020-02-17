# Summary
This document lays out the steps necessary to work on both the library and the documentation of Firemore.

# Givens
I am going to define the following terminal windows.
- `<build>` - build the firemore code in development mode
- `<js-server>` - simple local CORS HTTP server to host compiled firemore code
- `<cryogen>` - builds `guide.md` upon change to said document

## Firemore Library Development
Type the following within your `<build>` terminal. 

```
<build> lein figwheel dev
```

This command is using [leiningen](https://leiningen.org/) to start up [figwheel](https://github.com/bhauman/lein-figwheel) with the `dev` profile. If you do not have [leiningen](https://leiningen.org/) installed, you will need to do so first.

[figwheel](https://github.com/bhauman/lein-figwheel) has compiled our clojurescript code into javascript code. [figwheel](https://github.com/bhauman/lein-figwheel) will re-run compilation every time any clojurescript code within `/src` is modified.

[figwheel](https://github.com/bhauman/lein-figwheel) has also set up a server at [`localhost:3449`](http://localhost:3449/). Go to `localhost:3449/` to get an exciting... blank screen. Leave this blank screen open. Switch over to `<build>` and note that it has now dropped into a `cljs` repl. Type the following in the REPL. 

```
dev:cljs.user=> (js/alert "This REPL is connected!")
``` 

An alert popup message at `localhost:3449`! Your REPL is now connected to your running application and can be used to iteratively develop on firemore.

on the interactive guide example (`guide.md`) that is hosted at [firemore.org](https://firemore.org/). 
- `guide.md` -> `/content/md/pages/guide.md`