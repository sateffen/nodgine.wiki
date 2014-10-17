<a name="module_$SERVICE"></a>
#$SERVICE
This is the Service API for the nodgine module

**Members**

* [$SERVICE](#module_$SERVICE)
  * [$SERVICE.clearServices()](#module_$SERVICE.clearServices)
  * [$SERVICE.getServicesByType(aType)](#module_$SERVICE.getServicesByType)
  * [$SERVICE.getServiceById(aId)](#module_$SERVICE.getServiceById)
  * [$SERVICE.registerService(aId, aType, aController)](#module_$SERVICE.registerService)
  * [$SERVICE.unregisterService(aId)](#module_$SERVICE.unregisterService)
  * [event: "servicesCleared"](#event_servicesCleared)
  * [event: "serviceRegistered"](#event_serviceRegistered)
  * [event: "serviceUnregistered"](#event_serviceUnregistered)

<a name="module_$SERVICE.clearServices"></a>
##$SERVICE.clearServices()
deletes all registered services

**Returns**: `$SERVICE` - The instance itself  
<a name="module_$SERVICE.getServicesByType"></a>
##$SERVICE.getServicesByType(aType)
Returns all services with the given type in an array

**Params**

- aType `string` - Name of the searched type  

**Returns**: `Array` - An array containing all matched services as object. The object looks like:
     {type: string, controller: function|object, id: number}  
<a name="module_$SERVICE.getServiceById"></a>
##$SERVICE.getServiceById(aId)
Returns the service-controller connected to given id

**Params**

- aId `number`  

**Returns**: `function` | `object` | `undefined`  
<a name="module_$SERVICE.registerService"></a>
##$SERVICE.registerService(aId, aType, aController)
Registers given controller as new service from given type, returns the generated id

**Params**

- aId `string`  
- aType `string`  
- aController `function`  

**Returns**: `$SERVICE` - The instance itself  
<a name="module_$SERVICE.unregisterService"></a>
##$SERVICE.unregisterService(aId)
Unregisters the service with given id

**Params**

- aId `number` - ID of service, that should be unregistered  

**Returns**: `$SERVICE` - This instance itself  
<a name="event_servicesCleared"></a>
##event: "servicesCleared"
**Scope**: inner event of [$SERVICE](#module_$SERVICE)  
<a name="event_serviceRegistered"></a>
##event: "serviceRegistered"
**Params**

- serviceType `string` - the type of the new serice  
- serviceId `string` - the id of the new serice  

**Scope**: inner event of [$SERVICE](#module_$SERVICE)  
<a name="event_serviceUnregistered"></a>
##event: "serviceUnregistered"
**Params**

- serviceType `string` - the type of the new serice  
- serviceId `number` - the id of the new serice  

**Scope**: inner event of [$SERVICE](#module_$SERVICE)  
