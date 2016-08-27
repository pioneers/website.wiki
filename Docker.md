# Dockumentation

## What is Docker

Docker is a platform used to run and develop software. Docker is advantageous because it allows developers to run their software in the same environment would be run on a server or elsewhere.

### Installation

[Get Started with Docker] (https://docs.docker.com/) will walk you through installation.

### Important Vocabulary

- Dockerfile: a list of commands to build a Docker image
- Container: an isolated work environment on a Linux system
- Image: Software that is loaded into a container that creates a specific state

If making an analogy to programming, an image could be thought of as a class, while a container could be thought of as an instance.

## Docker and Web Development

PiE runs the website through a Docker container on the web server.

To try running a website as it would be run on the server:

1. Start Docker through the **Docker app** or **Docker Quick Start Terminal**
2. Navigate to the website folder containing website info, but specifically **docker-dev.sh**
3. Make sure that you started Docker and then run the following command to rebuild and run the website

        bash docker-dev.sh

Docker will then create a container off of (nearly) the same image that the server uses. Users should see the Jekyll build script come up. The resulting website will be available at <http://localhost:4000>.

## Useful Resources

- [Building your own Docker image](https://docs.docker.com/engine/reference/builder/)
- [Keywords for writing a Dockerfile](https://docs.docker.com/engine/reference/builder/)
- [Newbie's Overview of Docker](http://www.troubleshooters.com/linux/docker/docker_newbie.htm)