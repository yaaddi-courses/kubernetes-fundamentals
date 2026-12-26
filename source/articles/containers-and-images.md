# Containers, images and Dockerfiles

**Covers:** Container, Containers, Container image, Image, Images, Dockerfile, Dockerfiles

## The things Kubernetes moves around {#overview}
Kubernetes never runs your source code directly. It runs packaged programs. Before the cluster can do anything for you, three ideas need to be clear: the recipe that describes a package, the package itself and the running copy of that package. People mix these words up all the time. Once they are separate in your head, error messages become much easier to read.

## Container {#container}
A container is one running program together with the files and libraries it needs. It is isolated from other programs on the same machine, but it shares the machine's operating system kernel. That makes it far lighter than a virtual machine, which carries a whole operating system of its own. A container starts in seconds or less.

A container is also disposable. If it stops, you do not repair it. You start a fresh one from the same source, and anything it wrote inside itself is gone.

## Containers {#containers}
One application is usually made of several containers, such as a web front end, a background worker and a cache. Each does one job and can be replaced on its own. Kubernetes exists because this number grows quickly. Ten containers can be handled by hand, but hundreds cannot. The cluster places them on machines, restarts the failed ones and adds more when traffic rises.

## Container image {#container-image}
A container image is a sealed package that never changes once built, and containers are started from it. It holds the program, its libraries and the command to run. The same image gives the same result on a laptop, on a test server and in production. Images are stored in a registry, and the kubelet asks the container runtime to download them to a node when a pod needs them.

An image has a name and usually a tag, such as `shop/web:1.4`. The tag says which version you want.

## Image {#image}
In daily speech, people shorten container image to image. An image is not running. Think of it as a mould, and a container as an object made with that mould. One image can start one container or a thousand. To change what runs, you build a new image with a new tag and tell the cluster to use it.

## Images {#images}
Because images are stored outside the cluster, a wrong name stops a pod before it starts. A misspelled tag, a private registry without a password or a network problem all lead to a failed download. Keep images small, so nodes download them quickly, and avoid the `latest` tag, which does not tell you which version you have.

## Dockerfile {#dockerfile}
A Dockerfile is a plain text recipe for building an image. Each line is one step: start from a base image, copy the code in, install the libraries and set the start command. A build tool reads the steps from top to bottom and produces the image.

## Dockerfiles {#dockerfiles}
Teams keep Dockerfiles in the same repository as the code, so anyone can rebuild the image and see what is inside. Kubernetes does not read them. It only needs the finished image. Writing Dockerfiles belongs to the build stage, before anything reaches the cluster.

## A worked example {#example}
Here is a small Dockerfile for a web program:

```dockerfile
FROM python:3.13-slim
COPY app.py /app.py
CMD ["python", "/app.py"]
```

Follow the chain:

1. You write the Dockerfile, three lines long.
2. A build turns it into an image called `shop/web:1.4`.
3. You push the image to a registry.
4. A pod names that image, and the node downloads it.
5. The runtime starts a container from it.

Now count the reuse. A Deployment with 5 replicas starts 5 containers, all from that one image. If the image is 120 megabytes and the pods land on 3 nodes, each node downloads it once: 360 megabytes in total, not 600. A later pod on the same node starts at once, because the image is already there.

To ship a fix, you change `app.py`, build `shop/web:1.5` and update the Deployment. The old image stays in the registry, so you can return to it.

## A common mistake {#mistake}
A common slip is changing a file inside a running container. The change disappears when the container is replaced. Change the Dockerfile or the code and build a new image.

## Key points {#key-points}
- A Dockerfile is the recipe, an image is the package and a container is the running copy.
- One image can start many identical containers.
- Images come from a registry, so a wrong tag stops the pod.
- Fix problems by building a new image, not by editing a container.
