In this section you will learn, how to use services. A service is any piece of buissness logic in any form you like. 

A service itself is identified by an id and an type. The id is an unique name for the service in your application. The type is a name of a group, where the service belongs to. There are a lot of usecases, which should be covered with this API. If you feel like something is missing, let me know with a ticket in the issue tracking.

### Adding services ###

The first, and maybe one of the most important things about services, is adding one of them to the service list. You can do this by writing:

    $SERVICE.registerService('myId', 'myType', require('mySupercoolService.js));

The `require()` is just used to seperate the service controller away, so the code has a cleaner structure. You can choose the id and the type freely, but: The id has to be **unique** within all services. The type is for grouping the service with others. In example:

    $SERVICE.registerService('tempSensors', 'sensors', require('tempSensorService.js'));
    $SERVICE.registerService('vibrationSensors', 'sensors', require('vibrationSensorService.js'));
    $SERVICE.registerService('humiditySensors', 'sensors', require('humiditySensorService.js'));

Now there are three services registered, each of them belongs to another type of sensor-group. If another controller needs the temperature sensors, he'll request for the id "tempSensors", if the controller needs all sensors available in the system, he'll ask for all services with the type "sensors".

### Asking for services ###

So, normaly you want to access the registered services, too. There are two ways to do so, both are inspired by the usual DOM-API.

The first way is to get a single service by his id. If you want to get the "tempSensors" service, you'll call:

    $SERVICE.getServiceById('tempSensors');

In return you'll get the service registered with this name, in this case this would be like calling `require('tempSensorService.js')` directly, but independend from the current location of your file. If the id doesn't exist, you'll get an `undefined`.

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

- The type is **not** case sensetive. So if you use "SENSORS", "sensors", or "SenSorS", it's all the same.
- How ever, thats **not** the case with ids. An id is case sensetive. So "sensor" is something different than "Sensor".

### Emitted events ###

TODO: Write this