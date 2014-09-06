***

**This is a preview, nothing final yet!**

***

This release is one step closer to the version 1.0 and adds some new and needed features. Addtionally some functions are deprecated now, so read closely to get what you need to use this and the future versions.

## Changes ##

* **Added new log-level to $LOGGER**: Now there is a new log-level in the $LOGGER, called debug. You can use it by calling `$LOGGER.debug('message');`. This level was introduced to help you debugging your code and not sacrificing the log-level "*log*".
* **$LOGGER logs more datatypes**: In previous versions the logger only accepted strings as messages. This is sometimes not the right data you want to log. Cause of that you can now log every datatype you like. It will get inspected and transformed into a string.
* **$LOGGER now has a minimum log-level**: Usually you debug, and then you push your application to productive, but you have to remove every `$LOGGER.debug('message');`. This sucks pretty hard, so now you can tell the $LOGGER what is his minimum log-level. The logger will now ignore everything below this minimum level, if configured. Default it's "*ALL*".
* **Made the options parameter for $APPLICATION.startHTTPS optinal**: You can pass thru some options to `$APPLICATION.startHTTPS` as fourth argument, but sometimes you just don't want to pass some options. So, why should you tell it the function, now you can simply leave the options parameter empty.
* **$LOGGER is configurable via JSON**: I just realized, the logger could not be configured by the JSON configuration file. Cause this is a pretty big point in my eyes (cause your whole application should be configurable with the JSON) so I added support for this.
* **Added default-static-file route-controller**: There is a new static-file route-controller for you out there, just to use it, and not reinvent the wheel every application again. You can use it via the application loader to get a factory, that will produce route-controller for static files and directorys.
* **Added terminal command for the nodgine**: Now, if you install the nodgine globally, you can use the command `nodgine server.json` to start a server, completly configured by the json file. This is just the first iteration of the huge step into the future, cause the json configuration is not finished yet. But, you can use it in production allready.

## Deprecated ##

Even though I don't like deprecating, I have to do this. The methods:

    $ROUTER.setEncoding
    $ROUTER.getEncoding

are deprecated right now. I will remove them in the future version. Together with this there is a breaking change, so you should read on.

## Breaking changes ##

Even thouth I hate this section most, I've changes the behaviour of `request.post`. `request.post` is now the post-Buffer, not a string anymore. The reason is, that by converting the data to a string, some information got lost, and writing it as upload in a pdf for example, resulted in a broken pdf. With the buffer you can now access the low level data, so you can work with them as you like.

To give you access to a direct string, you can now call `request.postString`. This will be removed by the time the deprecated functions are removed as well. This is just a fast replacement solution for you.

If you're using the preprocessor converting the post data to objects, this will work as intended. You'll get an object, if the content-type is *application/json*.