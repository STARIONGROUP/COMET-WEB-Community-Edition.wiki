The latest container image can be found on [Docker Hub](https://hub.docker.com/r/stariongroup/comet-web-community-edition).

To run the COMET Web Community Edition application, run the following command with [Podman](https://podman.io) (the Docker CLI accepts the same command; replace `podman` with `docker`):

```
podman run -p 8080:8080 --name comet-web docker.io/stariongroup/comet-web-community-edition:latest
```

The application is then available at http://localhost:8080.
