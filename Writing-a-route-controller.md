In this section you should learn, how to write a route-controller. A route-controller receives a request, a response and the URI arguments, and generates an answer for the client from this.

There are two different structures of a route-controller. The reason for this is pretty simple: YOU should choose, which is the better one. I'm not the guy telling you how to style your code, so I'll give you the choice. Let's call the first structure the traditional one, the second is the servlet one.

## The traditional structure ##
The tradional structure is the default way you would write a route-controller for nodejs: It's a simple function, getting three arguments: The request, the response, and an arguments object. Here's an example:

    function (request, response, args) {
        // generate the content
    }

The request and response objects are described a little later at this page, simply scroll down. The _args_ argument comes from the URI variables.

## The servlet structure ##
The servlet structure gets his name from his big brother: The java-servlet. I'm not a great java-developer, but I like the way a servlet is structured, and I think this is a great structure for javascript, too.

So, let's see: What is a servlet for the nodgine? The servlet is an object, where the request get routed to a certain method, depending on the request-method. By default the nodgine will prepend a do, so an example servlet might look like this:

    {
        doGet: function(request, response, args) {
            // answer the get
        },
        doPost: function(request, response, args) {
            // answer the post
        }
    }

You might use EVERY method you want. The routing is adaptive to the request, so if the user uses the request-method _foobar_ it will get routed to the doFoobar method of the servlet. This gives you as developer the possibility to extend the default HTTP-Methods for a better REST-handling.

But there is one more method, that should be mentioned: If your servlet has a _service_-method, this will be called, instead of the correct request-method function. The service function is a point, where you can define your own routing to different functions or even other sub-controllers. And cause a lot of text isn't the only way to show it, here's some code:

    {
        service: function (request, response, args) {
            // route the request to something else
            switch(request.method.toLowerCase()) {
                case 'get':
                    new GETResponse(request, response, args);
                    break;
                case 'post':
                    new POSTResponse(request, response, args);
                    break;
                default:
                    new NotFound(request, response, args);
            }
        }
    }

The last thing you have to know about such servlets: If there is no method that fits the give request, in example you defined a doGet and doPost method, but a PUT-request is incoming, this request will get served by the default route-controller, provided in the $ROUTER object. 