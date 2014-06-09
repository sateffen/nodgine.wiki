In this section you will learn, how to use services. A service is any piece of business logic in any form you like. 

A service itself is identified by an id and a type. The id is a unique name for the service in your application. The type is a name of a group, where the service belongs to. There are a lot of use cases, which should be covered with this API. If you feel like something is missing, let me know with a [ticket in the issue tracking](https://github.com/sateffen/nodgine/issues).

### Adding services ###

The first, and maybe one of the most important things about services, is adding one of them to the service list. You can do this by writing:

    $SERVICE.registerService('myId', 'myType', require('mySupercoolService.js));

The `require()` is just used to separate the service controller away, so the code has a cleaner structure. You can choose the id and the type freely, but: The id has to be **unique** within all services. The type is for grouping the service with others. In example:

    $SERVICE.registerService('tempSensors', 'sensors', require('tempSensorService.js'));
    $SERVICE.registerService('vibrationSensors', 'sensors', require('vibrationSensorService.js'));
    $SERVICE.registerService('humiditySensors', 'sensors', require('humiditySensorService.js'));

Now there are three services registered, each of them belongs to another type of sensor-group. If another controller needs the temperature sensors, he'll request for the id "tempSensors", if the controller needs all sensors available in the system, he'll ask for all services with the type "sensors".

### Asking for services ###

So, normally you want to access the registered services, too. There are two ways to do so, both are inspired by the usual DOM-API.

The first way is to get a single service by his id. If you want to get the "tempSensors" service, you'll call:

    $SERVICE.getServiceById('tempSensors');

In return you'll get the service registered with this name, in this case this would be like calling `require('tempSensorService.js')` directly, but independent from the current location of your file. If the id doesn't exist, you'll get an `undefined`.

The second way is to request a list of services with given type. To do so, you have to call:

    $SERVICE.getServicesByType('sensors');

In return you'll get an array containing objects, that look like:

    {
        id: 'tempSensors',
        type: 'sensors',
        controller: <your service> // = require('tempSensorService.js')
    }

### Important to know ###

There are some important things you should know:

- The type is **not** case sensitive. So if you use "SENSORS", "sensors", or "SenSorS", it's all the same.
- However, that's **not** the case with ids. An id is case sensetive. So "sensor" is something different from "Sensor".

### Emitted events ###

So, sometimes you want to register and unregister services at runtime, dynamically. Maybe you added a new sensor in your web interface, a distance sensor, and it's now added as new service into your system. Or, the other way around, you remove the vibration sensors. How should all the controllers using this service recognize?

So, to recognize new services or removal of old ones, there is a nice way: Every time such a thing happens, it's an event. So, the `$SERVICE` object emits events every time a service registers or unregisters. The events are called

* serviceRegistered
* serviceUnregistered

Both events send out two params with them:

1. The type of the added/removed service
2. The ID of the added/removed service

By those you can decide, whether you want to use the controller, or remove it, cause the system removed it. In example:

    $SERVICE.on('serviceRegistered', function (type, id) {
        if (type === 'sensor') {
            var service = $SERVICE.getServiceById(id);
            serviceControllerArray.push(service);
        }
    });

    $SERVICE.on('serviceUnregistered', function (type, id) {
        if (type === 'sensor') {
            var service = $SERVICE.getServiceById(id);
            serviceControllerArray.filter(function(a) {
                return a != service;
            });
        }
    });
