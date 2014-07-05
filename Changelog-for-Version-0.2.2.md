This version is a minor update, mostly fixing bugs for the previous version. It's recommended to update, nothing will break, it's the opposite: More will work.

In this update I corrected some bugs in the JSON configuration, and allowed you to set the hostname of a http-Server, which it should listen to. All in all just small but necessary improvements.

## Changes ##

* **Added setting up hostname for HTTP and HTTPS server**: Now you can not only pass the port to the functions startHTTP and startHTTPS, now you can pass in strings like "127.0.0.1:8080" or "5.6.7.8:80" as well. The system will interpret it and setup the server the right way.
* **Corrected usage of the basepath of a JSON-configuration**: In the last version I've got a pretty stupid bug. If you set the basepath configuration in your JSON-file relative, this was relative to the nodgine module. Cause this is pretty much nonsense, I've fixed this bug. Now the relative path is relative to the JSON-file, just like intended.
* **Updated dependencies**: I changed the dependencies a little. If you've installed the current ones, you'll notice nothing, but in the future you'll download a newer version of the "grunt-contrib-nodeunit". Nothing special.

If there are any unplanned features or regressions, just leave me a [ticket](https://github.com/sateffen/nodgine/issues).