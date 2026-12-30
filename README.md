# Docker Best Practice

<div align="center">

![Docker workflow](assets/docker-workflow.svg)

**Containerization learning workspace · Docker · Linux · NextOps Dashboard**

</div>

## Overview

This repository is a workspace associated with the NextOps Dashboard and Docker learning. The intended learning path is to understand how application source is packaged into a Docker image and run as an isolated container.

**Repository status:** The current GitHub tree contains a `nextops-dashboard` submodule entry, but no `.gitmodules` file or Dockerfile is present at the repository root. Therefore, this README documents the workflow and current limitation; it does not claim that a working image can already be built from this repository.

## Docker workflow

```mermaid
flowchart LR
    A[Application source] --> B[Dockerfile]
    B --> C[docker build]
    C --> D[Docker image]
    D --> E[docker run]
    E --> F[Running container]
    F --> G[Browser / API]
```

## Concepts covered

| Concept | What it means |
|---|---|
| Image | A packaged, read-only template used to create containers |
| Container | A running or stopped instance of an image |
| Dockerfile | Instructions used to build an image |
| Port mapping | Connects a host port to a container port |
| Volume | Persists or shares data outside the container's writable layer |
| Registry | Stores and distributes images, for example Docker Hub |

## Useful Docker commands

Check Docker installation and daemon status:

```bash
docker --version
docker info
```

List local images and containers:

```bash
docker image ls
docker ps
docker ps -a
```

Build and run after a valid Dockerfile has been added to the application directory:

```bash
docker build -t nextops-dashboard:local .
docker run -d --name nextops-dashboard -p 8080:80 nextops-dashboard:local
```

Check logs and stop/remove the test container:

```bash
docker logs nextops-dashboard
docker stop nextops-dashboard
docker rm nextops-dashboard
```

> The build and run commands above are examples for a web container that listens on port 80. Confirm the actual Dockerfile and exposed port before running them.

## Recommended project checklist

- [ ] Add or correctly configure the `nextops-dashboard` Git submodule (including a valid `.gitmodules` entry), or replace it with tracked application source.
- [ ] Add a Dockerfile that matches the dashboard's actual build process.
- [ ] Add a `.dockerignore` file to exclude dependencies, build output, local environment files, and Git metadata as appropriate.
- [ ] Build the image and verify the container starts.
- [ ] Test the mapped HTTP port.
- [ ] Keep secrets outside the image and source repository.
- [ ] Tag and push the verified image to a container registry only when ready.

## Related project

The main dashboard repository is [ANIL8602/NextOps-dashboard](https://github.com/ANIL8602/NextOps-dashboard). Its current README documents building the frontend and serving the generated static files with Nginx on an Azure VM. The Docker workflow in this repository should be aligned with that application's actual source and build configuration.

## Author

**Anil Kumar Kushwaha** · [GitHub](https://github.com/ANIL8602) · [Portfolio](https://anil8602.github.io/anil-devops-portfolio/)
