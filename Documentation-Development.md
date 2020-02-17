The documentation is written using [Cryogen](https://github.com/cryogen-project/cryogen). I picked this library for two reasons. 
1. Because I was familiar with it. 
1. Because it has the ability to create [Klipse](https://github.com/viebel/klipse) snippets that let me write interactive code.

With that said, there are clearly a few issues with the code layout I have done here.
1. The actual source (`/src`) and the documentation (`/content`) are all mixed in this one project. I think this is OK in general, but Cryogen has so many other dependent directories that it makes the core of the project look a little muddled. I would like to reduce it down to some small number of components like `/api`, `/doc`, `/src/`, `/test`. 
1. The development of the documentation has a rather laborious setup. It would be good to figure out a better way to deal with this