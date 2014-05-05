Mosca can be used into any Node.js app. 
*As mentioned above you can use any broker that ascoltatore offers.*

###Ok first things first.. Lets configure the server:

Get mosca.
```javascript
var mosca = require('mosca')
```

Then configure the pub/sub settings with any one of the following. (If you ask yourself, why do we need this, read Q1 on [FAQ](https://github.com/mcollina/mosca/wiki/FAQ-%28Frequently-asked-questions%29) )

Example of pub/sub settings using:
* **MongoDB**
```javascript
var pubsubsettings = {
  //using ascoltatore
  type: 'mongo',		
  url: 'mongodb://localhost:27017/mqtt',
  pubsubCollection: 'ascoltatori',
  mongo: {}
};
```

* **Redis**
```javascript
var pubsubsettings = {
  type: 'redis',
  redis: require('redis'),
  db: 12,
  port: 6379,
  return_buffers: true, // to handle binary payloads
  host: "localhost"
};
```



Then we just configure our server settings: 
```javascript
var settings = {
  port: 1883,			//mosca (mqtt) port
  backend: pubsubsettings	//pubsubsettings is the object we created above (in our example mongo)
};

var server = new mosca.Server(settings);	//here we start mosca
server.on('ready', setup);	//on init it fires up setup()

// fired when the mqtt server is ready
function setup() {
  console.log('Mosca server is up and running')
}

```


### Sending data from mosca to clients:

The `publish()` function allows to programatically publish a value to
MQTT clients with full support of all distinctive MQTT features:
offline, quality of server, and retained messages.

```javascript
var message = {
  topic: '/hello/world',
  payload: 'abcde', // or a Buffer
  qos: 0, // 0, 1, or 2
  retain: false // or true
};

server.publish(message, function() {
  console.log('done!');
});
```

### Receiving data from clients:
The `on()` function allows to programatically listen for messages received from the client side.

```javascript
// fired when a message is published
server.on('published', function(packet, client) {
console.log('Published', packet);
console.log('Client', client);
});
// fired when a client connects
server.on('clientConnected', function(client) {
console.log('Client Connected:', client.id);
});

// fired when a client disconnects
server.on('clientDisconnected', function(client) {
console.log('Client Disconnected:', client.id);
});
```




###A few known events to listen for:
* clientConnected : when a client is connected;
the client is passed as a parameter.
* clientDisconnecting : when a client is being disconnected;
the client is passed as a parameter.
* clientDisconnected : when a client is disconnected;
the client is passed as a parameter.
* published : when a new message is published;
the packet and the client are passed as parameters.
* subscribed : when a client is subscribed to a topic;
the topic and the client are passed as parameters.
* unsubscribed : when a client is unsubscribed to a topic;
the topic and the client are passed as parameters.