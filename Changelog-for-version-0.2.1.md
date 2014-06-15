***

_This is a preview_

***

This version is a minor update, mostly fixing bugs for the previous version. It's recommended to update, nothing will break, it's the opposite: More will work.

I'll give some more power over the http server in this version, so you can add your own eventlistener for events like "updgrade" oder "checkContinue". This allows you to use websocket frameworks along with the nodgine.

## New features ##
* **Support for websocket-frameworks**: Even thou this sounds big, it's nothing realy big. Now there are 2 new methods called `$APPLICATION.getHttpServer()` and `$APPLICATION.getHttpsServer()`. They do what you think they do, with them you can access the server objects. First you need to init the servers by starting them, otherwise this methods will return `null`.
* **response.writeContinue() now works**: In version 0.2.0 I've hijacked the request and response objects. Especially the response object was changed a lot to work with postprocessors. By this I wasn't able to test `writeContinue` and switched the fix for this to version 0.2.1 . Now I've done a lot of tests, and everything worked as intended, so I think this will do it. If you find some unplaned features, report it as [issue](https://github.com/sateffen/nodgine/issues).
* **Added * to arguments of route-controller**: A feature I wished long, but forgot it over and over again, was to add the star to the arguments of a route controller. Finally I've created a ticket that reminded me of implementing this, and now it's there. If your request-path is like `/test/*` you now can use the third argument of the route-controller, in my examples often `args`, to gain everything covered by the star, simply by calling: `args['*']`.
* **Some other improvements**: Beside this I've done some undocumented changes to improve the behaviour on some points. `response.end()` won't throw an error if you don't pass an argument to it for example, such little things.

If you find any regressions or unplanned features, let me know as a [ticket](https://github.com/sateffen/nodgine/issues).
