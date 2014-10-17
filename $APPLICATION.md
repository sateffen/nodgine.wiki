<a name="module_$APPLICATION"></a>
#$APPLICATION
This is the Application API for the nodgine module

**Members**

* [$APPLICATION](#module_$APPLICATION)
  * [$APPLICATION.startHTTP(aInterface)](#module_$APPLICATION.startHTTP)
  * [$APPLICATION.startHTTPS(aKey, aCert, aInterface, [aOptions])](#module_$APPLICATION.startHTTPS)
  * [$APPLICATION.stopHTTP()](#module_$APPLICATION.stopHTTP)
  * [$APPLICATION.stopHTTPS()](#module_$APPLICATION.stopHTTPS)
  * [$APPLICATION.runApplication()](#module_$APPLICATION.runApplication)
  * [$APPLICATION.stopApplication()](#module_$APPLICATION.stopApplication)
  * [$APPLICATION.addLoadPath(aPath)](#module_$APPLICATION.addLoadPath)
  * [$APPLICATION.load(aClassName)](#module_$APPLICATION.load)
  * [$APPLICATION.getHttpServer()](#module_$APPLICATION.getHttpServer)
  * [$APPLICATION.getHttpsServer()](#module_$APPLICATION.getHttpsServer)

<a name="module_$APPLICATION.startHTTP"></a>
##$APPLICATION.startHTTP(aInterface)
Starts an HTTP server at given interface

**Params**

- aInterface `number` | `string` - Port or hostname:port for HTTP-Server  

**Returns**: `$APPLICATION` - The instance itself  
**Example**  
$APPLICATION.startHTTP(8888); // starts http-server at 0.0.0.0:8888
$APPLICATION.startHTTP('127.0.0.1:7777'); // starts http-server reachable from 127.0.0.1:7777

<a name="module_$APPLICATION.startHTTPS"></a>
##$APPLICATION.startHTTPS(aKey, aCert, aInterface, [aOptions])
Starts an HTTPS server at given port with given options

**Params**

- aKey `string` - Path to a key-file (Hint: Best is an absolute path)  
- aCert `string` - Path to a cert-file (Hint: Best is an absolute path)  
- aInterface `number` | `string` - Port or hostname:port for HTTP-Server  
- \[aOptions\] `object` - Additional options for the HTTPS-Server  

**Returns**: `$APPLICATION` - The instance itself  
<a name="module_$APPLICATION.stopHTTP"></a>
##$APPLICATION.stopHTTP()
Stops the HTTP-Server, if any is started

**Returns**: `$APPLICATION` - The instance itself  
<a name="module_$APPLICATION.stopHTTPS"></a>
##$APPLICATION.stopHTTPS()
Stops the HTTPS-Server, if any is started

**Returns**: `$APPLICATION` - The instance itself  
<a name="module_$APPLICATION.runApplication"></a>
##$APPLICATION.runApplication()
Emit a start event to the application

**Returns**: `$APPLICATION` - The instance itself  
<a name="module_$APPLICATION.stopApplication"></a>
##$APPLICATION.stopApplication()
Emit a stop event to the application

**Returns**: `$APPLICATION` - The instance itself  
<a name="module_$APPLICATION.addLoadPath"></a>
##$APPLICATION.addLoadPath(aPath)
Adds a loadpath for the load method, where to search for new classes

**Params**

- aPath `string` - Path, where to search for new javascript classes (Hint: Best is an absolute path)  

**Returns**: `$APPLICATION` - The instance itself  
<a name="module_$APPLICATION.load"></a>
##$APPLICATION.load(aClassName)
Searches in all known paths for specified class file and returns it

**Params**

- aClassName `string` - The class-name, for which the function should search  

**Returns**: `function` | `object` | `null` - The result of the require()  
<a name="module_$APPLICATION.getHttpServer"></a>
##$APPLICATION.getHttpServer()
Returns the http server object for direct interaction, for example if you want to pass it through to a websocket library

**Returns**: `httpServer` | `null`  
<a name="module_$APPLICATION.getHttpsServer"></a>
##$APPLICATION.getHttpsServer()
Returns the https server object for direct interaction, for example if you want to pass it through to a websocket library

**Returns**: `httpsServer` | `null`  
