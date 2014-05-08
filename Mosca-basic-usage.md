##Get me started
Mosca can be used into any Node.js app. 
*As mentioned before you can use any broker that ascoltatore offers.*

###Ok first things first.. Lets configure the server:

==============================
##### A) Get mosca.
```javascript
var mosca = require('mosca')
```


##### B) Configure the pub/sub settings with any one of the following. (If you ask yourself, why do we need this, read Q1 on [FAQ](https://github.com/mcollina/mosca/wiki/FAQ-%28Frequently-asked-questions%29) )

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

* **Mosquitto** (! this uses an existing mqtt broker called mosquitto and not mosca as our mqtt server)
```javascript
var pubsubsettings = {
  type: 'mqtt',
  json: false,
  mqtt: require('mqtt'),
  host: '127.0.0.1',
  port: 1883
};
```
* **AMQP (RabbitMQ)** (! this uses an AQMP server, and not mosca as our mqtt server)
```javascript
var pubsubsettings = {
  type: 'amqp',
  json: false,
  amqp: require('amqp'),
  exchange: 'ascolatore5672'
};
```
* **QlobberFSQ** (! this uses an AQMP server, and not mosca as our mqtt server)
You can use any of the QlobberFSQ [constructor options](https://github.com/davedoesdev/qlobber-fsq#qlobberfsqoptions), for example:
```javascript
var pubsubsettings = {
  type: 'zmq',
  json: false,
  zmq: require("zmq"),
  port: "tcp://127.0.0.1:33333",
  controlPort: "tcp://127.0.0.1:33334",
  delay: 10
};
```
* **Nothing** or just use no settings at all to store everything in memory and not in a pub/sub broker


##### C) Then we just pass the pub/sub settings object (the one we created above) on our server (into our moscaSettings), through the 'backend' key.
(! of course if you choose nothing from the above pub/sub brokers, theres no need to configure the 'backend' var, so you only configure the port.)
```javascript
var moscaSettings = {
  port: 1883,			//mosca (mqtt) port
  backend: pubsubsettings	//pubsubsettings is the object we created above 

};

var server = new mosca.Server(moscaSettings);	//here we start mosca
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




## Taratataaaa. And now, its time for a simple fully working example!
###In this example we will be using **redis**.
```javascript
var mosca = require('mosca')

var ascoltatore = {
  type: 'redis',
  redis: require('redis'),
  db: 12,
  port: 6379,
  return_buffers: true, // to handle binary payloads
  host: "localhost"
};

var moscaSettings = {
  port: 1883,
  backend: ascoltatore
};


server.on('clientConnected', function(client) {
	console.log('client connected', client.id);		
});

// fired when a message is received
server.on('published', function(packet, client) {
  console.log('Published', packet.payload);
});

//in case of an error
process.on("uncaughtException", function(error) {
  return console.log(error.stack);
});


var server = new mosca.Server(moscaSettings);
server.on('ready', setup);

// fired when the mqtt server is ready
function setup() {
  console.log('Mosca server is up and running')
}

```

###Same example, only this time we will be using **MongoDb**
```javascript
var mosca = require('mosca')

var ascoltatore = {
  //using ascoltatore
  type: 'mongo',		
  url: 'mongodb://localhost:27017/mqtt',
  pubsubCollection: 'ascoltatori',
  mongo: {}
};

var moscaSettings = {
  port: 1883,
  backend: ascoltatore
};


server.on('clientConnected', function(client) {
	console.log('client connected', client.id);		
});

// fired when a message is received
server.on('published', function(packet, client) {
  console.log('Published', packet.payload);
});

//in case of an error
process.on("uncaughtException", function(error) {
  return console.log(error.stack);
});


var server = new mosca.Server(moscaSettings);
server.on('ready', setup);

// fired when the mqtt server is ready
function setup() {
  console.log('Mosca server is up and running')
}

```


##Further Configuration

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


###Other options of mosca (the ones we inserted in our moscaSettings var)
  Options:
 - `port`, the port where to create the server.
 - `host`, the IP address of the server (see http://nodejs.org/api/net.html#net_server_listen_port_host_backlog_callback).
 - `backend`, all the options for creating the Ascoltatore (we pass the pubsubsettings var on this one)
 that will power this server.
 - `ascoltatore`, By default mosca creates an ascoltatore instance under the hood. With this setting you can pass your own ascoltatore instance. (If you set that theres no need to set the `backend`)
 - `maxInflightMessages`, the maximum number of inflight messages per client.
 - `logger`, the options for Bunyan. (Example: {level: 'debug'} )
 - `logger.childOf`, the parent Bunyan logger. 
 - `persistence`, the options for the persistence. A sub-key `factory` is used to specify what persistence
 to use.
 - `secure`, an object that includes three properties:
 - `port`, the port that will be used to open the secure server
 - `keyPath`, the path to the key
 - `certPath`, the path to the certificate
 - `allowNonSecure`, starts both the secure and the unsecure sevrver.
 - `http`, an object that includes the properties:
 - `port`, the port that will be used to open the http server
 - `bundle`, serve the bundled mqtt client
 - `static`, serve a directory
 - `stats`, publish the stats every 10s (default false).

