This document describes the process of building OpenWayback from source and running, all in the Docker environment.
This can be very handy for development and testing in different environments.
Generated Docker image is kept minimal which makes it suitable for running in production as well.

## Requirements

[Docker](https://docs.docker.com/engine/installation/) (version `17.05` or later is required for building the image).

## Building

Acquire the source code.

```
$ git clone https://github.com/iipc/openwayback.git
$ cd openwayback
```

Make any changes to the source code if needed.
Then build the docker image.

```
$ docker image build -t openwayback .
```

This will download dependencies, compile the code, run tests, package, and place necessary components in appropriate places to build a minimal Docker image with the name `openwayback`.
This process may take some time (depending on the network bandwidth and processor speed).
