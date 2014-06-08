In this version some major new features are introduced, that need some rework of your existing code. But I think every change is a good one, and should help you to work better with the nodgine in future.

## New features ##
* **Runtime memory optimazion option**: Now it's possible to tell the system an interval, in that the order of the routes should be optimized mentioned in [issue #12](https://github.com/sateffen/nodgine/issues/12). By using the `$ROUTER.setOptimizationInterval(time)` function you can set an intervall that waits the given time in milliseconds to optimize the order of your routes.
* **Introduced the preprocessor and the postprocessor**: Now it's possible to add preprocessors and postprocessors that will do their work at every incomming request and outgoing response. This enables you to do frequently done tasks at a central point, like checking if the session is valid or gzip the output.
* **Added some default preprocessors and postprocessors**: Additionally, there are some default preprocessors and postprocessors added with the nodgine, so you can simply use them, without reinventing them. This default processors are: A GZIP-compressor and the GPC parsers (if you want to setup your own, now you can).
* **Now the services interface is much more logical**: The interface won't give you fixed nummeric ids that are some kind of stupid, instead you can define your own ids, that you know, so you can use them to address your service directly.
* **Server configurable with JSON**: Now you can use a single JSON file to configure your nodgine-application. This is the first step on the road to use the nodgine as container-runner like Tomcat, just for javascript.

## Breaking parts ##
Usually there won't be breaking parts with releases, cause I realy hate them, but for now there is one, that you should know about: The services API. In more detail, the `$SERVICE.registerService()` function has changed it's interface. Now you can't write

    var serviceID = $SERVICE.registerService('myType', myService);

anymore, now you have to write:

    $SERVICE.registerService('myId', 'myType', myService);

and this won't return a new id, it'll return the `$SERVICE` object, so now it's chainable.

So, you see, now you need to add your own id to the service, instead of getting a nummeric one. By doing so, you have the full controll about your service-ids.