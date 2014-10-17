<a name="module_Nodgine"></a>
#Nodgine
This is the bootstrap for the nodgine module

**Members**

* [Nodgine](#module_Nodgine)
  * [Nodgine.$APPLICATION](#module_Nodgine.$APPLICATION)
  * [Nodgine.$ROUTER](#module_Nodgine.$ROUTER)
  * [Nodgine.$LOGGER](#module_Nodgine.$LOGGER)
  * [Nodgine.$SERVICE](#module_Nodgine.$SERVICE)
  * [Nodgine.globalize()](#module_Nodgine.globalize)
  * [Nodgine.loadFromFile(aFile)](#module_Nodgine.loadFromFile)

<a name="module_Nodgine.$APPLICATION"></a>
##Nodgine.$APPLICATION
An instance of [$APPLICATION](https://github.com/sateffen/nodgine/wiki/%24APPLICATION)

**Type**: `$APPLICATION`  
<a name="module_Nodgine.$ROUTER"></a>
##Nodgine.$ROUTER
An instance of [$ROUTER](https://github.com/sateffen/nodgine/wiki/%24ROUTER)

**Type**: `$ROUTER`  
<a name="module_Nodgine.$LOGGER"></a>
##Nodgine.$LOGGER
An instance of [$LOGGER](https://github.com/sateffen/nodgine/wiki/%24LOGGER)

**Type**: `$LOGGER`  
<a name="module_Nodgine.$SERVICE"></a>
##Nodgine.$SERVICE
An instance of [$SERVICE](https://github.com/sateffen/nodgine/wiki/%24SERVICE)

**Type**: `$SERVICE`  
<a name="module_Nodgine.globalize"></a>
##Nodgine.globalize()
This function makes the APIs of this framework global, so you can use $APPLICATION, $SERVICE, $LOGGER and $ROUTER
just like this in your code

**Returns**: `undefined` - Nothing  
<a name="module_Nodgine.loadFromFile"></a>
##Nodgine.loadFromFile(aFile)
This function loads given json-file, parses and evaluates it

**Params**

- aFile `string` - Path to file that should be evaluated  

**Returns**: `undefined` - Nothing  
