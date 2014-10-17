<a name="module_$ROUTER"></a>
#$ROUTER
This is the Router API for the nodgine module

**Members**

* [$ROUTER](#module_$ROUTER)
  * [$ROUTER.clearRoutes()](#module_$ROUTER.clearRoutes)
  * [$ROUTER.setDefaultRoute(aController)](#module_$ROUTER.setDefaultRoute)
  * [$ROUTER.getDefaultRoute()](#module_$ROUTER.getDefaultRoute)
  * [$ROUTER.addRoute(aPath, aCallback, [aCaseSensitive])](#module_$ROUTER.addRoute)
  * [$ROUTER.addPreProcessor(aPreProcessor)](#module_$ROUTER.addPreProcessor)
  * [$ROUTER.addPostProcessor(aPostProcessor)](#module_$ROUTER.addPostProcessor)
  * [$ROUTER.getRoute(aPath)](#module_$ROUTER.getRoute)
  * [~~$ROUTER.setEncoding(aEncoding, [aCheckEncoding])~~](#module_$ROUTER.setEncoding)
  * [~~$ROUTER.getEncoding()~~](#module_$ROUTER.getEncoding)
  * [$ROUTER~route(aRequest, aResponse)](#module_$ROUTER..route)
  * [$ROUTER.setOptimizeInterval(aIntervalTime)](#module_$ROUTER.setOptimizeInterval)

<a name="module_$ROUTER.clearRoutes"></a>
##$ROUTER.clearRoutes()
Deletes all routes

**Returns**: `$ROUTER` - The instance itself  
<a name="module_$ROUTER.setDefaultRoute"></a>
##$ROUTER.setDefaultRoute(aController)
Sets the default route controller for all not routeable requests

**Params**

- aController `function` | `object`  

**Returns**: `$ROUTER` - The instance itself  
<a name="module_$ROUTER.getDefaultRoute"></a>
##$ROUTER.getDefaultRoute()
Returns the default route controller

**Returns**: `function` | `null`  
<a name="module_$ROUTER.addRoute"></a>
##$ROUTER.addRoute(aPath, aCallback, [aCaseSensitive])
Adds a route to the router with controller as first url param, action as second url param and callback as handle
for the request

**Params**

- aPath `string`  
- aCallback `function` | `object`  
- \[aCaseSensitive=false\] `boolean` - Optional, false by default  

**Returns**: `$ROUTER` - The instance itself  
<a name="module_$ROUTER.addPreProcessor"></a>
##$ROUTER.addPreProcessor(aPreProcessor)
Adds a preprocessor to each request

**Params**

- aPreProcessor `function`  

**Returns**: `$ROUTER` - The instance itself  
<a name="module_$ROUTER.addPostProcessor"></a>
##$ROUTER.addPostProcessor(aPostProcessor)
Adds a postprocessor to each request

**Params**

- aPostProcessor `function`  

**Returns**: `$ROUTER` - The instance itself  
<a name="module_$ROUTER.getRoute"></a>
##$ROUTER.getRoute(aPath)
Returns the controller connected to a certain route. If the route wasn't defined it returns 'undefined'

**Params**

- aPath `string`  

**Returns**: `object` | `null`  
<a name="module_$ROUTER.setEncoding"></a>
##~~$ROUTER.setEncoding(aEncoding, [aCheckEncoding])~~
Set the encoding for the request. If aCheckEncoding is set, the encoding gets validated. Valid encodings are
utf8, ascii, binary, hex, base64, utf16le and ucs2

**Params**

- aEncoding `string` - The encoding string  
- \[aCheckEncoding=true\] `boolean` - Whether to check, if encoding is ok or not  

***Deprecated***  
**Returns**: `undefined` - Nothing  
<a name="module_$ROUTER.getEncoding"></a>
##~~$ROUTER.getEncoding()~~
Returns the current encoding for requests

***Deprecated***  
**Returns**: `string`  
<a name="module_$ROUTER..route"></a>
##$ROUTER~route(aRequest, aResponse)
This function is the routers core function. It gets the request from http or https server, and routes it to the
controller

**Params**

- aRequest `request` - An nodejs request  
- aResponse `response` - An nodejs response  

**Scope**: inner function of [$ROUTER](#module_$ROUTER)  
<a name="module_$ROUTER.setOptimizeInterval"></a>
##$ROUTER.setOptimizeInterval(aIntervalTime)
Sets or unsets an optimization interval (0 = unset, larger than 0 the time in milliseconds between the executions)

**Params**

- aIntervalTime `Number` - Time between optimizing in milliseconds  

**Returns**: `$ROUTER` - The instance itself  
