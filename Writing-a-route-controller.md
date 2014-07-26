In this section you will learn, how to write a route-controller. A route-controller receives a request, a response and the URI arguments, and generates an answer for the client from this.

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

## Describing your URI ##
So, it's cool to have your route-controller, but, what should you do with it? You need to add it as route with `$ROUTER.addRoute(uri, controller,caseSensitive)` to the nodgine. But, you just have got the route-controller, how the fudge do you describe the URI?

First of all, you need to eat the fudge and enjoy it. Then, after this great taste, you need to think about, what your URI should look like. For creating it, there are four features included. For those of you knowing ExpressJS, you can use the exact same structure. You dont know the ExpressJS structure? Just go on:

First of all: The third argument for `$ROUTER.addRoute` is the case-sensitivity. Default is true. So if your URI is "*/test*", and the user calles "*/TEST*" it will be treeted the same. If you don't want this, pass a `false` as third argument.

### The static part ###
So, first of all there is a static part in the uri. You can write URIs like "*/test*" or "*/i/am/an/uri*". This static uri will only match their exact same counter-parts.

### A variable ###
So, as third argument for your route-controller I've described something called "args". I wrote this contains the arguments passed by the URI. But for having arguments passed with the URI, you have to define a variable.

In the nodgine, you write it with a colon, just like "*/static/:variable*". If the user now calles the URI "*/static/easy*", you'll get as *args* an object, just looking like `{variable: "easy"}`. You can write as many variables as you want, but: variables are mandatory!!! If the user just calles "*/static*" this won't match up, cause the variable is missing. And a variable just can go to the next slash. So if the user calles "*/static/easy/andmore*", this will not match. Then you have to define your pattern like "*/static/:variable1/:variable2*". But for this there is an easier way, just go on.

### An optional variable ###
Sometimes you do not want a mandatory variable in your URI, so there is an option to make a variable optional, just put a questionmark after the variablename: "*/static/:variable/:optional?*".

If the user now calles "*/static/easy*" your *args* object will look like `{variable: "easy", optional: undefined}`. If the user calles "*/static/easy/andmore*" you'll get `{variable: "easy", optional: "andmore"}`. But, if the user calles "*/static/easy/anymore/moremore*", this will not match as well.

Now you could think, that you have to write like 10 optional variables to get even the craziest call, but there is another option, coming now:

### The wildcard ###
The wildcard is just like you know it in every other system: It's a \* and it captures everything. If you write your pattern like "*/static/\**" every request, from "*/static*" to "*/static/it/s/wildcard*" will be routed to this route-controller. And, there is something else pretty cool: If you use this pattern and the user calles "*/static/it/s/wildcard*" your *args* argument will look like: `{"*": "it/s/wildcard"}`. So, you can not only catch all strange requests, you can actually work with them as well.

### Warning! ###
You can use URI-pattern like "*/\**", but this will catch EVERY request. The patterns are tried one after the other, from top to bottom. If you use the automatic optimizing of the routes, the routes may get resorted every configured interval. It's up to you to write URI-pattern, that do not block each other. Be aware of the danger and the unwanted side effects, if you write them.