# Summary
This document lays out the steps necessary to work on both the **library** and the **documentation** of Firemore. The **library** is usable within clojurescript and is hosted on [clojars](https://clojars.org/org.clojars.samedhi/firemore). The documentation is an interactive guide hosted at [firemore.org](https://firemore.org/). 

# Givens
I am going to define the following terminal.
- `<build>` - build the firemore code in development mode
- `<js-server>` - simple local CORS HTTP server to host compiled firemore code
- `<cryogen>` - builds `guide.md` upon change to said document

In the following document, when I am referring to a particular terminal, I will prefix the terminal with it's name. So if I was asking you too type `foo bar` in the `<cryogen>` terminal it would look like the following.
```
<cryogen> foo bar
```

# Firemore Library Development

Type the following within your `<build>` terminal. 

```
<build> lein figwheel dev
```

This command is using [leiningen](https://leiningen.org/) to start up [figwheel](https://github.com/bhauman/lein-figwheel) with the `dev` profile. If you do not have [leiningen](https://leiningen.org/) installed, you will need to do so first.

[figwheel](https://github.com/bhauman/lein-figwheel) will compile our clojurescript code into javascript code. [figwheel](https://github.com/bhauman/lein-figwheel) will re-run compilation every time any clojurescript code within `/src` is modified.

[figwheel](https://github.com/bhauman/lein-figwheel) has also set up a server at [`localhost:3449`](http://localhost:3449/). Go to `localhost:3449/` to get an exciting... blank screen. Leave this blank screen open. Switch over to `<build>` and note that it has now dropped into a `cljs` REPL. Type the following in this CLJS REPL. 

```
dev:cljs.user=> (js/alert "This REPL is connected!") ;; within our <build> terminal
``` 

And get an alert popup at `localhost:3449`! Your REPL is now connected to your running application and can be used to iteratively develop upon firemore.

# Firemore Guide Development

The guide is a document outlining the principle features of firemore. It all exist within one file called `guide.md` at `/content/md/pages/guide.md`. Doing local development on `guide.md` requires that we have a few things running.

## Get the library compiled locally on your machine
Go through [Firemore Library Development](#firemore-library-development) in order to have a local compiled copy of the firemore code base.

## Host the locally compiled code
Now open your `<js-server>` terminal and type the following (make sure you are at the root of this project).

```
<js-server> python simple_http_server_cors.py
```
This spins up a CORS compatible server that will host the code created by the figwheel process run on `<build>`. 

## Build & Host the actual guide.md file

Almost there, now just run the following command in your `<cryogen>` terminal.
```
<cryogen> lein ring server
```

This builds guide.md and will open a browser to its compiled form at [localhost:3000](http://localhost:3000/). You can edit `guide.md` and then refresh the browser to observe changes.

Note: For some reason the css isn't applied to `guide.md` in the same way locally as it is in production. I have not chased down what is going on there.