Both the NuGet packages and the web application container are released by GitHub Actions; nothing needs to be built or pushed from a developer machine.

# NuGet packages

`CDP4.WEB.Common` and `CDP4.WEB.Common.Test` are released together, with the same version, by the [Nuget-Release](https://github.com/STARIONGROUP/COMET-WEB-Community-Edition/actions/workflows/nuget-release.yml) workflow:

1. In a pull request, set `<Version>` and `<PackageReleaseNotes>` in `COMET.Web.Common/COMET.Web.Common.csproj` and `COMET.Web.Common.Test/COMET.Web.Common.Test.csproj`, and merge it into `development`.
2. Run the workflow from **Actions → Nuget-Release → Run workflow**, with that version as input. It:
   - checks that the version is SemVer, equals `<Version>` in both csproj files and has no `common-x.y.z` tag yet
   - builds and tests the solution, and packs both packages with their symbol packages
   - pushes them to nuget.org with [trusted publishing](https://learn.microsoft.com/nuget/nuget-org/trusted-publishing): the GitHub OIDC token is exchanged for a short-lived API key, so no API key is stored
   - tags the commit `common-x.y.z` and creates a draft GitHub release whose notes are built from `PackageReleaseNotes`
3. Review the draft release and publish it.

The workflow needs the `PACKAGE_TOKEN` and `DEVEXPRESS_NUGET_KEY` secrets (the private feeds), the `NUGET_USER` secret (the nuget.org profile name, not the email address), and a trusted publishing policy on nuget.org for `STARIONGROUP/COMET-WEB-Community-Edition` and the workflow file `nuget-release.yml`.

# Web application

The CDP4-COMET-WEB SPA is built as an OCI container image. The Dockerfile is located in the COMETwebapp project folder.

## Automatic Deployment

The CDP4-COMET-WEB SPA is automatically deployed to https://comet-web.cdp4.org/ using a [Github action](https://github.com/STARIONGROUP/COMET-WEB-Community-Edition/actions/workflows/publish-docker-container.yml):
  - set `<Version>` in `COMETwebapp/COMETwebapp.csproj` in a pull request and merge it into `development`
  - push a tag that follows the pattern `web-x.y.z` to trigger the action:

    ```
    git tag -a web-x.y.z -m "Release web-x.y.z"
    git push origin web-x.y.z
    ```
  - the container image is built and pushed to https://hub.docker.com/r/stariongroup/comet-web-community-edition (tagged as `latest` and `web-x.y.z`)
  - a [webhook](https://github.com/adnanh/webhook) on the target server redeploys the container using the latest image from [Docker Hub](https://hub.docker.com/r/stariongroup/comet-web-community-edition)

A detailed description can be found [[here|auto-deploy]]

## Manual Build

The examples below use [Podman](https://podman.io); the Docker CLI accepts the same commands (replace `podman` with `docker`).

> The commands need to be executed from the commandline in the **solution** folder. The Dockerfile is a multi-stage file: in the first stage the application is built using the private DevExpress NuGet feed and the STARIONGROUP GitHub Packages feed. To access these feeds, export the DevExpress API key and a GitHub token with `read:packages` scope to environment variables; they are passed to the build as secrets and do not end up in the image.

```
$ ./solutionfolder# export DEVEXPRESS_NUGET_KEY=<YOUR-API-KEY>
$ ./solutionfolder# export PACKAGE_TOKEN=<YOUR-GITHUB-TOKEN>
$ ./solutionfolder# podman build --secret id=DEVEXPRESS_NUGET_KEY,env=DEVEXPRESS_NUGET_KEY --secret id=PACKAGE_TOKEN,env=PACKAGE_TOKEN -f COMETwebapp/Dockerfile -t docker.io/stariongroup/comet-web-community-edition:latest -t docker.io/stariongroup/comet-web-community-edition:<specific-version> .
$ ./solutionfolder# podman run -p 8080:8080 --name comet-web docker.io/stariongroup/comet-web-community-edition:latest
```

> Podman stores an image tagged without a registry under `localhost/`, so tag it with the full `docker.io/` name in order to push it to Docker Hub.

Push to Docker Hub

```
$ ./solutionfolder# podman login docker.io
$ ./solutionfolder# podman push docker.io/stariongroup/comet-web-community-edition:latest
$ ./solutionfolder# podman push docker.io/stariongroup/comet-web-community-edition:<specific-version>
```
