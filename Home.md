JibbrJabbr - a javascript programming environment for web programming

the underlying server is built on top of webbit, rhino, jsoup, jquery, and picocontainer (amongst others)

the API attempts to bring control over the client to the server end with a straightforward programming model.  instead of node-like continuation passing, the server manages the continuations and you can write simple synchronous code that just does the right thing.  instead of

`someService.someOperation({param:'params!'}, function(result) { ... });`

you do

`var result = someService.someOperation({param:'params!'});`

more documentation is needed.