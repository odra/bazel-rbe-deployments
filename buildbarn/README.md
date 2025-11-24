# Builbarn - Basic Deployment

Deployment based on: https://github.com/buildbarn/bb-deployments

## Description

### Architecture

Behold, my amazing diagram skills:

```
bazel-client(cli) -> bb_storage (rpc) -> | bb_storage (cdn) |    |                        |
                                         |                  | -> | bb_worker -> bb_runner |
web_browser       -> bb_browser       -> | bb_scheduler     |    |                        |
```
### Description

This folder contains scripts to run Buildbarn with podman:

* Each Builbarn component is stored in a directory: `components/$component_name`;
* Component folders contain three files:
  * `Containerfile`: used to build a container, most are just used to retag/pull existing container images
  * `build`: builds a container image using the `Containerfile`, the resulting image name is `localhost/$compnent_name:latest`
  * `run`: a shell script that runs the container
* a `scripts` folder to rin the whole stack:
  * `scripts/bootstrap`: create basic folders and file to run the containers (some need an external volume to be mounted)
  * `scripts/build`: build all components into linux containers (each component in its own container image)
  * `scripts/run`: run all containersin the correct order
  * `scripts/kill`: kill all running containers
* A `config` folder with several jsonnet config files to be used/mounted into each container
