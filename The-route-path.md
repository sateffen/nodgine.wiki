The concept of defining a route-path is not reinvented in this project. Actually, it's the same algorithm express uses, so if you're familiar with defining routes in express, you can use this knowledge.

## What is a route ##
There is only one method, where you have to define a route: The _$ROUTER.addRoute(routepath, controller)_ method. In this method the _routepath_ argument is a string defining, which called URI shall be routed to the given route-controller.

## What does a route look like ##
A route-path looks exactly like the URI, the user shell use in his browser, with some extra features: You can define variable elements in the route. But, let's start from the beginning: Imagine, we want to define route, to an FAQ page. The URI should look like 

> /faq

So, how is the route for this? It's pretty simple: It's static like the URI, the route looks like:

> /faq

So, you can use it like this:

`$ROUTER.addRoute('/faq', require('faqController.js');`

The FAQ itself contains a lot of links to sub-pages. The URI for this links look like:

* /faq/1
* /faq/2
* /faq/3

But, defining a route for every single link is not the ideal way. The changing part should be recognized by the system, and the system can recognize it, you simply have to tell him. The /faq is a static part, like before, but the next part is a variable, so you can define it like this:

> /faq/:id

The colon before id tells the parser, that id is variable, and can contain any string. So every request above will be routed to your sub-page. But that's not all: The data of the variable will get stored and passed to the controller member of an object, that is passed as third argument to your controller. Here's an example:

`
$ROUTER.addRoute('/faq/:id', function(request, response, args) {
    // work with args.id
});
`

With this, the most important features are settled, but there are some more points you could use, to make routing easier. So let's see:

Wouldn't it be nice to have the same controller for the FAQ and the FAQ sub pages? At some points this would be great, but an empty variable is not a variable, so calling the URI _/faq_ is not matching _/faq/:id_. So making a variable optional would be great, and this is the way you do it: Instead of _/faq/:id_ you write _/faq/:id?_. The questionmark marks the variable as optional. Now even a request to _/faq_ would get routed to the _/faq/:id?_ router, but this time, the id-variable is undefined.

The next interesting thing is the wildcard. Sometimes you simply want to send static files, so you want to wildcard everything in a folder. You can achieve this by using an _*_. BUTTTTTTT: Watch out!!! Using it like this:

`
$ROUTER.addRoute('/folder/*', require('controller1.js'));
$ROUTER.addRoute('/folder/test', require('controller2.js'));
`

Will lead in EVERY case to controller1. You can add the second controller first, so it will get parsed first, but there is no guarantee for that. So route with wise choice!

## Variables and slashes ##
A variable ends at the next slash. So _/faq/:id_ will not serve the call with the URI _/faq/1/view_! Keep that in mind defining your routes. There might be an option for that in future, but currently there is not.

## Important note ##
Adding new routes is currently adding them to the end of a list, so you can define the order of checking the routes, but do not rely on this. With the $ROUTER.optimizeRoutes(time) function, there is an option to change the order automatically.