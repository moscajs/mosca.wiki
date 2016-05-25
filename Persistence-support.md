The persistence is automatically configured when using the
`mosca.Server` constructor, but it needs to be explicitly wired up.
Here is the list of all the supported databases:

* [Redis](http://mcollina.github.com/mosca/docs/lib/persistence/redis.js.html)
* [MongoDB](http://mcollina.github.com/mosca/docs/lib/persistence/mongo.js.html)
* [LevelUp](http://mcollina.github.com/mosca/docs/lib/persistence/levelup.js.html)
* [Memory](http://mcollina.github.com/mosca/docs/lib/persistence/memory.js.html)

If you would like to implement another database, feel free to submit a
pull-request.

The wiring is easy:
```javascript

var mosca = require("mosca");
var server = new mosca.Server();
var db = new mosca.persistence.LevelUp({ path: "/path/to/the/db" });
db.wire(server);
```

