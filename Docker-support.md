### Using docker
In order to use the prebuilt [Docker](http://docker.io) container
published on the Docker Index, just run:

```
$ docker run -p 1883:1883 -p 80:80 -v /var/db/mosca:/db matteocollina/mosca
````

The command line above will persist your data in the `/var/db/mosca`
directory of the host. You should create that folder.

### Autostart on boot

You can put the following upstart script in `/etc/init/mosca.conf`
to automatically start mosca at boot:

```
description "Mosca container"
author "Matteo Collina"
start on filesystem and started docker
stop on runlevel [!2345]
respawn
script
  # Wait for docker to finish starting up first.
  FILE=/var/run/docker.sock
  while [ ! -e $FILE ] ; do
    inotifywait -t 2 -e create $(dirname $FILE)
  done
  /usr/bin/docker run -d -p 80:80 -p 1883:1883 -v /var/db/mosca/:/db matteocollina/mosca
end script
```

### Build

If you want to build your Mosca container, just clone this repository
and run `$ docker build .`. This will create a container that run Mosca
with a levelup-based database.

In order to build the container, you should:

```
$ git clone https://github.com/mcollina/mosca.git
$ cd mosca
$ docker build -t mosca:dev .
```

In order to run the Mosca container you should:

```
$ docker run -p 1883:1883 -p 80:80 -v /var/db/mosca:/db mosca:dev
```

The command line above will persist your data in the `/var/db/mosca`
directory of the host.