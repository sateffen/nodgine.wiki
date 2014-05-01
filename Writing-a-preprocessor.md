In this section you will learn, how to write a preprocessor. A preprocessor receives every request and can do anything like a route-controller, but has some dos and donts, too.

## Structure of a preprocessor ##
There is one simple way to structure your preprocessor: It is a function. Every preprocessor has to be a function, receiving four arguments, so the basic structure of every single preprocessor should look like this:

    function(request, response, args, callback) {
    
    }

So, there are four arguments, so let's see, what the heck this arguments are:

### request ###
The request argument is the first one. This is the request object of the current event with raw data (if not allready preprocessed by other preprocessors). You can modify this, or check everything, whether it's correct or not.

### response ###
The response argument is the second one. This is the response object of the current request, with all functionality. You can write the first bytes to the response or even answer the request, without passing it to the route-controller.

### args ###
The args argument is the third one. This is an object with key-value pairs of the variables you defined in the route, which will get passed to the route-controller. You could pass your own arguments here to the 

### callback ###
The callback argument is the fourth and last one. This is the connection back to the routing system. If you are finished with all your work, simply call the callback without arguments. If you'll pass a trueish value back, this will stop the route from beeing executed. More information on this, in the next part.

## Finishing a request ##
So, there are actually two different ways to finish a request from within a preprocessor.

### Way 1 ###
The first way is the most recommended one: Simply call `request.end()` instead of the callback. If you do so, the request will end, no further preprocessor will be executed, but all postprocessors will. But you have NOT to call the callback, if you do so!

If you call `request.end()` and the callback, the request will get answered twice, but that is not possible and leads to a critical error.

Example:

    function(request, response, args, callback) {
        request.writeHead(404);
        request.end('no');
    }

### Way 2 ###
The second way is not so recommended, but possible. If you call the callback, and give as first argument a truish value, the request will be finished as well, but no postprocessor will be executed. The request will get ended directly after finishing the preprocessor, without further work done.

Example:

    function(request, response, args, callback) {
        request.writeHead(404);
        request.write('no');
        callback(true);
    }

### Warning ###
A second time the warning: DON'T CALL BOTH! If you call both this might lead to a critical error, cause the system will try to answer the request twice, which is not possible.