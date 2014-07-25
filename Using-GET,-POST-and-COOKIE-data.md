So, in this section I want to show, how you can access the GET and POST data. The nodgine extracts the raw data and gives it to you.

## Accessing the raw-data ##
So, accessing the raw data is pretty simple, here's an example for a function as route-controller accessing it:

    function (request, response, args) {
        var rawGetData = request.get;
        var rawPostData = request.post;
    }

So you can see, all important raw data are in the request object, just as intuitive as possible.

## Parsing the GET and POST ##
So, usually you don't want to work with the plain data all the time. Most of the time it's useful to *preprocess* the data. And how do we preprocess data with the nodgine? Right! With a preprocessor!

Some example preprocessors are packaged with the nodgine here:

* [GET parser](https://github.com/sateffen/nodgine/blob/master/Lib/Nodgine/Preprocessor/Parser/Get.js)
* [POST parser](https://github.com/sateffen/nodgine/blob/master/Lib/Nodgine/Preprocessor/Parser/Post.js)

## A cookie example ##
For preprocessing cookies you can use the header for that:

    function (request, response, args) {
        var cookieData = request.headers.cookie;
    }

An example parser can be found [here](https://github.com/sateffen/nodgine/blob/master/Lib/Nodgine/Preprocessor/Parser/Cookie.js).