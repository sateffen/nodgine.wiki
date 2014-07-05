There are a lot of cool web apps out there, but they're not only using HTTP/HTTPS, they use another cool technique as well: WebSockets.

WebSockets are a way to communicate between client and server in real time. In this section I'll explain, how you can use two really good libraries for this together with the nodgine. The following examples will simply echo the data send. The examples are examples of the librarys itself. But first let's start with the general theory behind this.

## The general theory ##

So, WebSockets in NodeJS are using the "upgrade" event from the HTTPServer, so we have to have access to the HTTPServer object. To get this, you can use:

    $APPLICATION.startHTTP(80);
    var HTTPServer = $APPLICATION.getHttpServer();

With this you should be able to use every library you want.

## Using *ws* for WebSockets ##

One of the most famous library for WebSockets is [ws](https://github.com/einaros/ws). You can pass a HTTPServer to *ws* and it will do the job of setting up a host. The following code will create an echo-server:

    $APPLICATION.startHTTP(80);

    var WebSocketServer = require('ws').Server,
        HTTPServer = $APPLICATION.getHttpServer(),
        wss = new WebSocketServer({server: HTTPServer});

    wss.on('connection', function(ws) {
        ws.on('message', function(message) {
            ws.send(message);
        });
    });

That's all. Now you can connect to your host at port 80 with a tool like *wscat* The server will echo everything you send to it.

Now you can do everything you want with the WebSockets.

## Using *socket.io* for WebSockets ##

Another famous library is [socket.io](http://socket.io/). With socket.io it's nearly the same. In version 1.0 of socket.io you can simply write:

    $APPLICATION.startHTTP(80);

    var HTTPServer = $APPLICATION.getHttpServer(),
        io = require('socket.io')(HTTPServer);

    io.on('connection', function(socket) {
        socket.on('message', function(message) {
            socket.emit('echo', message);
        });
    });

Aaaaaand it's done. Now you can connect to the socket.io service. That's all, no more magic.