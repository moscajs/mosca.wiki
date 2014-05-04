
In order to use the prebuilt [Docker](http://docker.io) container
published on the Docker Index, just run:

```
$ docker run -p 1883:1883 -p 80:80 -v /var/db/mosca:/db matteocollina/mosca
````

The command line above will persist your data in the `/var/db/mosca`
directory of the host. You should create that folder.
