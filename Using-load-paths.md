So, in this section I want to show you, how to use the load-paths. The load-paths are a pretty nice feature in my opinion, cause it abstracts paths away, so you can go for an easy loading.

## Registering your load-path ##
So first of all you need to register one or more load-paths. For that you need a folder, that could look like

    /myLoadPath
    |---config.js
    |---/class
        |---myClass.js

Something like this, just a couple of js files in a folder. Then you can:

    var nodgine = require('nodgine'),
        path = require('path');
    var loadPath = path.resolve('./myLoadPath');
    nodgine.$APPLICATION.addLoadPath(loadpath);

And the nodgine will do the rest. You should use the `path.resolve` to get an absolute path from your relative ones, otherwise it's hard to resolve the path from within the nodgine.

After that you call the `nodgine.$APPLICATION.addLoadPath` and pass the path, so the function will do the rest.

By adding the load-path the nodgine will search for all *.js files in the directory, and create pseudo-paths for them by taking their relative path and replace the path separator with an _ . So in this example, there would be two files mapped:

* config (for the /myLoadPath/config.js)
* class_myClass (for the /myLoadPath/class/myClass.js)

This is important for the next step.

## Load your code ##
So, actually you not only want to map the files to other literals, you want to load them. In this case you can do that by calling:

    var nodgine = require('nodgine');
    var config = nodgine.$APPLICATION.load('config'); // requires the /myLoadPath/config.js
    var myClass = nodgine.$APPLICATION.load('class_myClass'); // requires the /myLoadPath/class/myClass.js

Internally there will ne just a require-call, so this is some default nodejs.

With this shorthand you can use your files by the exact same literal everywhere in your application, as long as it has access to the nodgine. There is no messing around with relative or absolute paths.