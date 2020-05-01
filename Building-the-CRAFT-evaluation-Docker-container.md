This wiki page describes the steps required to build the CRAFT Shared Task Evaluation Docker container. **Note that building the Docker container should not be necessary as a pre-built container is available on [DockerHub](https://hub.docker.com/r/ucdenverccp/craft-eval).**

Please see the [README](https://github.com/UCDenver-ccp/craft-shared-tasks/blob/master/README.md) for information on which Docker image `[VERSION]` to use.

## System Requirements
* [Install Docker](https://www.docker.com/get-started)

## Build the container
To build the CRAFT evaluation Docker container:
1. Download a [stable release of this repository](https://github.com/UCDenver-ccp/craft-shared-tasks/releases) or clone this repository to get the most up-to-date version. If participating in the CRAFT Shared Tasks, please download the [v3.1.3_0.1.2 release](https://github.com/UCDenver-ccp/craft-shared-tasks/releases/tag/v3.1.3_0.1.2). Note the version number listed before the underscore for each release indicates the version of the CRAFT corpus that is included in the container.
2. Unpack the repository downloaded (if necessary), then execute the following commands to build the container:
> cd /path/to/repository/download/  &nbsp;&nbsp;&nbsp;  (_Note, this is the directory containing the Dockerfile file._) <br/>
> docker build -t ucdenverccp/craft-eval:[VERSION] .
3. Once the container has successfully built, follow instructions for evaluation using the Docker container [here](https://github.com/UCDenver-ccp/craft-shared-tasks/wiki/Evaluation-via-Docker-(Recommended-Method)). 
