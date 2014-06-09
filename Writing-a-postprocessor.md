In this section you will learn, how to write a postprocessor. A postprocessor receives every request after it got finished. They can add or remove content, they can modify the content or even use the content to render templates, it's all up to you.

## Structure of a postprocessor ##
There is one simple way to structure your postprocessor: It is a function. Every postprocessor has to be a function, receiving four arguments, so the basic structure of every single postprocessor should look like this:

    function(request, response, args, callback) {
    
    }

So, there are four arguments, so let's see, what the heck these arguments are:

### request ###
The request argument is the first one. This is the request object of the current event with, preprocessed by preprocessor and route-controller. Usually you won't find a reason to modify this anymore, just using their contents.

### response ###
The response argument is the second one. This is the response object of the current request, with all functionality you need. The detailed API-documentation is on the response-documentation side.

### args ###
The args argument is the third one. This is an object with key-value pairs of the variables you defined in the route, which were passed to the route-controller.

### callback ###
The callback argument is the fourth and last one. This is the connection back to the routing system. If you are finished with all your work, simply call the callback without arguments, than the postprocessor will go on the next postprocessor, and executes it, if any of them are left. If no postprocessor is left, it will end the request.

## Finishing a request ##
In a postprocessor there is no way to finish a request by yourself. Currently this wouldn't make sense, cause all real calculations has been done, the data has been gathered, and the postprocessor is only there to make the beauty, but not to generate new data that could finish the request itself. If you've got a reason, why this is wrong, let me know in the [issues](https://github.com/sateffen/nodgine/issues).