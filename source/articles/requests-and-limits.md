# Requests and limits for CPU and memory

**Covers:** Request, Requests, Limit, Limits, LimitRange, OOMKilled

## Sharing a machine fairly {#overview}
A node has a fixed amount of processor time and memory. Many containers live on it side by side. Without any rules, one greedy program could take everything and starve its neighbours. Kubernetes uses two numbers per container to prevent this. One says what the container needs, and the other says how far it may go. This article explains both, what happens when they are crossed and how a namespace can set them for you.

## Request {#request}
In a Kubernetes manifest, a request is the amount of CPU or memory reserved for a container. The scheduler adds up the requests of the pods on a node and only places a new pod where the sum still fits. It looks at requests, not at what the programs happen to use right now. In web talk, the same word also means a message sent to a server.

## Requests {#requests}
Set requests from real measurements. Requests that are too high waste money, because capacity sits reserved and idle. Requests that are too low pack too many pods onto one node, which then runs short. CPU is written in cores or thousandths of a core, so `250m` is a quarter of a core. Memory uses units such as `Mi` and `Gi`.

## Limit {#limit}
A limit is the most a container may use. It is set for each container, not for the pod as one unit. The two resources behave differently when the cap is reached. CPU is slowed down, which is called throttling. The program keeps running, only more slowly. Memory cannot be slowed down, so a container that goes over its memory limit can be stopped by the system.

## Limits {#limits}
Limits protect neighbours, but tight limits cause trouble of their own. A very low CPU limit can make a healthy program miss health checks. A very low memory limit can stop it again and again. Start with a memory limit near the peak you measured, with some room above it.

## OOMKilled {#oomkilled}
OOMKilled appears when the system ends a container for using too much memory. OOM stands for out of memory. You see the word in the pod's status or in `kubectl describe pod`. The kubelet usually restarts the container, and if it keeps happening, the pod shows a restart loop. The cure is to find a memory leak or to raise the limit.

## LimitRange {#limitrange}
A LimitRange is a rule inside one namespace. It can fill in a default request and limit for containers that declare none, and it can set the smallest and largest values allowed. It works on each container or pod. A ResourceQuota is different: it caps the total for the whole namespace. The two are often used together.

## A worked example {#example}
Here is a container with both numbers:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: shop-web
spec:
  containers:
    - name: web
      image: shop/web:1.4
      resources:
        requests:
          cpu: 250m
          memory: 256Mi
        limits:
          cpu: 500m
          memory: 512Mi
```

Now do the arithmetic. A node offers 2 cores and 4 gibibytes to pods. By CPU requests, it can hold 8 such pods, because 2,000 divided by 250 is 8. By memory requests, it can hold 16. The smaller number wins, so the node takes 8 pods.

If one pod tries to use a full core, it is held to half a core. If it tries to use 600 mebibytes of memory, it goes over 512 and can be OOMKilled.

Since version 1.35, you can also change the CPU and memory of a running pod without replacing it. This is called in-place resize, and it is useful for programs that are slow to start.

## A common mistake {#mistake}
A common slip is leaving out requests altogether. The scheduler then has little to go on, and pods without them are among the first to be removed when a node is short of memory.

## Key points {#key-points}
- A request reserves capacity and guides where the pod goes.
- A limit caps one container. CPU is throttled, memory overuse can be OOMKilled.
- A LimitRange sets defaults per container, and a ResourceQuota caps a namespace.
- Measure first, then choose the numbers.
