### Prerequisites

To install JIM in a containerized way, some sort of container management tool is required. JIM has been tested with `docker` and `podman`.

The setup process is pretty straight forward. To launch JIM using docker, simply run

```sh
docker run --rm -d --init --cap-add=SYS_ADMIN --name=jim -e ROOM_NAME=<YourJitsiRoom> ghcr.io/p-fruck/jim/jim
```
or, if using podman,
```sh
podman run --rm -d --init --cap-add=SYS_ADMIN --name=jim -e ROOM_NAME=<YourJitsiRoom> ghcr.io/p-fruck/jim/jim
```

Using `-e KEY=<value>`, JIM can be configured with the options described in the README.

The `--cap-add=SYS_ADMIN` flag is required because of chromiums built-in sandboxing features. It can be technically circumvented by disabling chromiums sandbox, but this would cause other security issues, that predominate the usage of the `SYS_ADMIN` flag.

 