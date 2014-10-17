Here you'll see a complete configuration json, that is commented, so you know all options and what it does. If you have any questions left, leave me a [ticket](https://github.com/sateffen/nodgine/issues).

### Example JSON ###

	{
	// the basepath describes, where your project is. This field should be an
	// absolute path to your project, and should be configured EVERY time.
	// all other files pointed to will be resolved from the basepath.
	// if it's not provided, your current location will be the basepath
	    "basepath": "/path/to/your/project",
	// This is a call of the require('nodgine').globalize() function, if a
	// truish value is passed.
	    "globalize": true,
	// this array contains a number of loadpaths. All loadpaths are resolved
	// from the basepath. This option is equal to
	// $APPLICATION.addLoadPath('arrayentry')
	    "loadpaths": [
			"my/lib/"
		],
	// here all routes are configured. Every entry in this array is one object,
	// representing a complete route with it's controller.
	// This is just like $ROUTER.addRoute(route, controller)
	// the controller is resolved from the basepath
	    "routes": [
	        {
	            "route": "/my/route/*",
	            "controller": "RouteController.js",
			// Optional, default is false
				"caseSensetive": false
	        }
	    ],
	// this is a list of all services used by your project. Every object is
	// one service. It's just like a call to
	// $SERVICE.registerService(id, type, controller)
	// the controller is resolved from the basepath
	    "services": [
	        {
	            "id": "serviceId",
	            "type": "serviceType",
	            "controller": "serviceFile.js"
	        }
	    ],
	// A list of files, that are preprocessors. All files are resolved from the
	// basepath. This is like a call to $ROUTER.addPreprocessor(preprocessor)
	    "preprocessors": [
	        "PreProcessor.js"
	    ],
	// A list of files, that are postprocessors. All files are resolved from the
	// basepath. This is like a call to $ROUTER.addPostprocessor(postprocessor)
	    "postprocessors": [
	        "PostProcessor.js"
	    ],
	// here you can configure your http connection. Currently just the port can
	// be configured. Maybe there are more options in the future
	    "http": {
	        "port": 80
	    },
	// in the https section you can configure (watch out, captain obvious incomming!)
	// your https configuration. You can pass through a port, a cert file and a key
	// file. The cert and the key file are resolved from the basepath.
		https: {
			port: 443,
			cert: 'myCert.cert',
			key: 'myKey.key'
		}
	// here you can configure the logger from this configuration file. The
	// configurations are all just like their function equvalents.
	    "logger": {
		// Optional, default is false
	        "writeToFile": false,
		// Optional, default is true
	        "writeToConsole": true,
		// Optional, default is "ALL"
	        "minimumLogLevel": "WARNING"
	    }
	}

### Setting up your JSON from code ###

When you have a setup file, and you want to set up your nodgine project with a json file, you can do it with this little snippet:

	var nodgine = require('nodgine');
	nodgine.loadFromFile('./myNodgineConfiguration.json');

Then your configuration file will get parsed and all things get set up, without doing all the complicated stuff.

### Using the commandline tool ###

If your complete project gets set up by this JSON file, and you don't need an own setup file, you can use the nodgine commandline tool. If you installed the nodgine globaly (`npm install nodgine -g`), you can use the commandline tool like:

	nodgine myNodgineConfigration.json

Then the file will get loaded, and everything will get set up, like you defined in the configuration.