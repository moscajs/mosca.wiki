Welcome to the mosca wiki!

## What is Mosca:
Mosca is a MQTT broker. 
That means that mosca implements the [mqtt](mqtt.org) protocol, so that you can run your own mqtt server on node.js.



[![MOSCA](http://cloud.dynamatik.com/image/3I3I0q1M1x0E/mosca_small.png)](https://github.com/mcollina/mosca)


## Features

* MQTT 3.1 and 3.1.1 compliant.
* QoS 0 and QoS 1.
* Various storage options for QoS 1 offline packets, and subscriptions.
* As fast as it is possible.
* Usable inside ANY other node.js app.
* Supports Node.js v0.10 and v0.12.
* Supports io.js v1.x and v2.x and v3.x (please do not use v3.1.0)

<a name="standalone"></a>


## Does it scale? 
Eventhough Mosca is a MQTT broker, if you need to scale it out, you need to use another broker as it does not have any clustering support in itself.
Some of the brokers it supports are the following:

* [Redis](http://redis.io/), a key/value store created by [@antirez](https://github.com/antirez).
* [MongoDB](http://www.mongodb.org/), a scalable, high-performance, document-oriented database.
* [Mosquitto](http://mosquitto.org/) and all implementations of the [MQTT](http://mqtt.org/) protocol.
* [RabbitMQ](http://www.rabbitmq.com/) and all implementations of the [AMQP](http://www.amqp.org/) protocol.
* [ZeroMQ](http://www.zeromq.org/) to use Mosca in a P2P fashion.



Mosca can operate BOTH as a standalone version or as a node.js modules.

## Get started
To get started head right to the [basic usage page](https://github.com/mcollina/mosca/wiki/Mosca-basic-usage).

