In this section you should learn, how to write a route-controller. A route-controller receives a request, a response and the URI arguments, and generates an answer for the client from this.

There are two different structures of a route-controller. The reason for this is pretty simple: YOU should choose, which is the better one. I'm not the guy telling you how to style your code, so I'll give you the choice. Let's call the first structure the traditional one, the second is the servlet one.

## The traditional structure ##
The tradional structure is the default way you would write a route-controller for nodejs: It's a simple function, getting three arguments: The request, the response, and an arguments object. Here's an example:
`
function (request, response, args) {
    // generate the content
}
`

The request and response objects are described a little later at this page, simply scroll down. The _args_ argument comes from [HERE](https://github.com/sateffen/nodgine/wiki/The-route-path).

## The servlet structure ##
TBD