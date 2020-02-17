# Summary
This document lays out the steps necessary to work on both the **library** and the **documentation** of Firemore. The **library** is usable within clojurescript and is hosted on [clojars](https://clojars.org/org.clojars.samedhi/firemore). The documentation is an interactive guide hosted at [firemore.org](https://firemore.org/). 

# Givens
I am going to define the following terminal windows.
- `<build>` - build the firemore code in development mode
- `<js-server>` - simple local CORS HTTP server to host compiled firemore code
- `<cryogen>` - builds `guide.md` upon change to said document

# Firemore Library Development

Type the following within your `<build>` terminal. 

```
<build> lein figwheel dev
```

This command is using [leiningen](https://leiningen.org/) to start up [figwheel](https://github.com/bhauman/lein-figwheel) with the `dev` profile. If you do not have [leiningen](https://leiningen.org/) installed, you will need to do so first.

[figwheel](https://github.com/bhauman/lein-figwheel) has compiled our clojurescript code into javascript code. [figwheel](https://github.com/bhauman/lein-figwheel) will re-run compilation every time any clojurescript code within `/src` is modified.

[figwheel](https://github.com/bhauman/lein-figwheel) has also set up a server at [`localhost:3449`](http://localhost:3449/). Go to `localhost:3449/` to get an exciting... blank screen. Leave this blank screen open. Switch over to `<build>` and note that it has now dropped into a `cljs` REPL. Type the following in the REPL. 

```
dev:cljs.user=> (js/alert "This REPL is connected!")
``` 

And get an alert popup at `localhost:3449`! Your REPL is now connected to your running application and can be used to iteratively develop upon firemore.

# Firemore Guide Development

The guide is a document outlining the principle features of firemore. It all exist within one file called `guide.md`. Doing local development on `guide.md` requires that we have a few things running.

## Get the library compiled locally on your machine
Go through [Firemore Library Development](#firemore-library-development) in order to have a local compiled copy of the firemore code base.

Now 

- `guide.md` -> `/content/md/pages/guide.md`