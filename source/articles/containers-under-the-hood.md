# What is really inside a container

**Covers:** Virtual machine, Linux namespaces, cgroups, OCI, CRI, containerd, CRI-O, Registry, Image tag, Digest

## What problem does this solve? {#overview}
You have run containers, but you may still picture them as tiny computers. That picture leads to wrong answers about security and resources. Let's look at what a container is made of, and at the shared standards that let different tools work together.

## Virtual machine {#virtual-machine}
A virtual machine behaves like a whole computer. It runs its own guest operating system on top of software that shares out the physical hardware. That gives strong separation, but each one must boot and carries a full system. A container does not. It is an ordinary process on the host, sharing the host's kernel, which is the core of the operating system. That is why it starts quickly and uses little space.

## Linux namespaces {#linux-namespaces}
If a container is just a process, why does it feel alone? Linux namespaces give a process its own view of certain things: its process list, its network interfaces, its mounted file systems. Inside, your app may look like the only program running. Please don't confuse these with Kubernetes namespaces, which group objects in the API. Same word, different idea.

## cgroups {#cgroups}
Namespaces control what a process can see. cgroups, short for control groups, control how much it can use. When you set a memory limit on a container, the kernel enforces it through cgroups. Go over the memory limit and a process is killed; ask for more CPU than the limit and it is slowed down.

## OCI {#oci}
The Open Container Initiative writes open standards for the image format, for how a runtime runs a container, and for how images are distributed. Because of them, an image built with Docker runs under other runtimes too.

## CRI {#cri}
The kubelet does not start containers itself. It asks a container runtime, through the Container Runtime Interface. containerd and CRI-O are common runtimes that implement it. Kubernetes once had special code for Docker Engine, called dockershim, which was removed in version 1.24. Your Docker-built images still work, because they follow the OCI format.

## containerd {#containerd}
containerd is a widely used container runtime. The kubelet asks it, through CRI, to pull images and to start and stop containers. It is a CNCF project.

## CRI-O {#cri-o}
CRI-O is another runtime, built for Kubernetes to implement CRI and nothing more. It runs the same OCI images as containerd does.

## Registry {#registry}
A registry is a server that stores images. You push an image to it after building, and each node pulls the image before starting a container. Private registries need credentials.

## Image tag {#image-tag}
A tag is a readable label such as shop:1.2. It is convenient, but it can be moved to a different image later. A tag called latest tells you nothing about which version you are getting.

## Digest {#digest}
A digest is computed from the image content. Change one byte and the digest changes, so pulling by digest always gives you exactly the same image.

## A worked example {#example}
Suppose a node has 8 GiB of memory and runs 3 containers, each with a 2 GiB limit. The limits add up to 3 x 2 = 6 GiB, so 2 GiB are left for the system and other pods. One container has a leak. When it reaches 2 GiB, its cgroup limit stops it: the process is killed and the kubelet restarts the container. The other 2 keep their memory.

Now compare with 3 virtual machines of 2 GiB each. Each needs memory for its own guest operating system as well as the app. If a guest system takes 0.5 GiB, that is 3 x 0.5 = 1.5 GiB spent before any app does anything.

## A common mistake {#mistake}
A common slip is treating a container as a strong security wall, like a virtual machine. All containers on a node share one kernel, so a kernel flaw can affect them all. Run as a non-root user and give containers only what they need.

## Key points {#key-points}
- A virtual machine has its own guest system; a container shares the host kernel.
- Linux namespaces limit what a process sees; cgroups limit what it uses.
- OCI standardizes images and runtimes; CRI connects the kubelet to a runtime.
- Nodes pull images from a registry.
- Tags can move, digests cannot.
