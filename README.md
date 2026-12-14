# Example Voting App

A simple distributed application running across multiple Docker containers.


# Vote Application Pull-Request Docker Smoke Test

## What This Check Verifies
This pull-request CI workflow (`.github/workflows/vote-smoke-test.yml`) verifies that proposed changes to the `vote` service build cleanly and run as a functional container:
1. Builds the production/final Docker image from `./vote/Dockerfile` using `./vote` as the build context.
2. Starts a detached container mapping container port `80` to host port `8080`.
3. Polls `http://localhost:8080/` with a bounded 30-second timeout (15 attempts every 2 seconds) and requires an **HTTP 200** response.
4. Automatically prints container status and `docker logs` if startup or the HTTP check fails, then removes the test container and image.

## How to Rerun
- **In GitHub Actions:** Open any Pull Request targeting the default branch of this fork (`Ferdinandjrs/example-voting-app`), push a new commit to the PR branch, or click **Re-run all jobs** in the **Actions** tab on an existing PR run.
- **Locally (with Docker installed):**
  ```bash
  docker build -f ./vote/Dockerfile -t vote-app:local ./vote
  docker run -d --name vote-smoke-local -p 8080:80 vote-app:local
  curl -i http://localhost:8080/
  docker logs vote-smoke-local
  docker rm -f vote-smoke-local  ```

# One Key Limitation
This smoke test only verifies that the vote web container starts up and serves HTTP 200 on its root path (/). It intentionally does not provision Redis or test end-to-end vote submission (POST /), so downstream integration failures (such as Redis connection errors when casting a vote) are outside the scope of this single-container check.

Tested Baseline & Environment Versions
Upstream Baseline Commit: 63e9150ca17af4ed05880d4245e486481f73fcb4

PR Workflow Commit: 017aa28 (tested on PR merge commit 6231e366a00ecb1bce98588b918ca7fa28d37a5a, followed by final README version update on assessment-ci)

Runner OS: ubuntu-24.04 (GitHub-hosted)

Docker Version: Docker version 28.0.4, build b8034c0

curl Version: curl 8.5.0




## Getting started

Download [Docker Desktop](https://www.docker.com/products/docker-desktop) for Mac or Windows. [Docker Compose](https://docs.docker.com/compose) will be automatically installed. On Linux, make sure you have the latest version of [Compose](https://docs.docker.com/compose/install/).

This solution uses Python, Node.js, .NET, with Redis for messaging and Postgres for storage.

Run in this directory to build and run the app:

```shell
docker compose up
```

The `vote` app will be running at [http://localhost:8080](http://localhost:8080), and the `results` will be at [http://localhost:8081](http://localhost:8081).

Alternately, if you want to run it on a [Docker Swarm](https://docs.docker.com/engine/swarm/), first make sure you have a swarm. If you don't, run:

```shell
docker swarm init
```

Once you have your swarm, in this directory run:

```shell
docker stack deploy --compose-file docker-stack.yml vote
```

## Run the app in Kubernetes

The folder k8s-specifications contains the YAML specifications of the Voting App's services.

Run the following command to create the deployments and services. Note it will create these resources in your current namespace (`default` if you haven't changed it.)

```shell
kubectl create -f k8s-specifications/
```

The `vote` web app is then available on port 31000 on each host of the cluster, the `result` web app is available on port 31001.

To remove them, run:

```shell
kubectl delete -f k8s-specifications/
```

## Architecture

![Architecture diagram](architecture.excalidraw.png)

* A front-end web app in [Python](/vote) which lets you vote between two options
* A [Redis](https://hub.docker.com/_/redis/) which collects new votes
* A [.NET](/worker/) worker which consumes votes and stores them in…
* A [Postgres](https://hub.docker.com/_/postgres/) database backed by a Docker volume
* A [Node.js](/result) web app which shows the results of the voting in real time

## Notes

The voting application only accepts one vote per client browser. It does not register additional votes if a vote has already been submitted from a client.

This isn't an example of a properly architected perfectly designed distributed app... it's just a simple
example of the various types of pieces and languages you might see (queues, persistent data, etc), and how to
deal with them in Docker at a basic level.
