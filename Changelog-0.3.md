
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