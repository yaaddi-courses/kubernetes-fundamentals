# Pod states and common errors

**Covers:** Pending, Succeeded, CrashLoopBackOff, ImagePullBackOff, Probe, Probes, Metrics

## Reading what the cluster tells you {#overview}
When something is wrong, `kubectl get pods` is usually the first command you type. Its status column is short, and each word points to a different cause. If you know what the common words mean, you can skip a lot of guessing. This article covers the states a beginner meets most, the checks Kubernetes performs and the numbers it collects.

## Pending {#pending}
Pending means the pod has been accepted but is not running yet. It may be waiting for a node with enough free capacity, for a storage claim to be filled or for images to download. `kubectl describe pod` shows the reason in its events. A pod that stays Pending for a long time usually asks for more than any node can give.

## Succeeded {#succeeded}
Succeeded means all containers in the pod finished without errors and will not be restarted. It is the normal end for a Job. A web server should never show it, because a server is meant to stay up.

## CrashLoopBackOff {#crashloopbackoff}
CrashLoopBackOff means a container starts, stops and is started again, over and over. Kubernetes waits longer before each new try. It is not a pod phase but a reason for waiting. The cause is usually inside the program: a missing setting, a wrong command or an error at startup. Read the output of the failed run with `kubectl logs mypod --previous`.

## ImagePullBackOff {#imagepullbackoff}
ImagePullBackOff means the node cannot download the container image, and it is waiting before trying again. Check the image name and tag first. Then check whether the registry needs a password and whether the node can reach it. Logs do not help here, because the program never started.

## Probe {#probe}
A probe is a small recurring check that the kubelet performs on a container. It can call a web address, open a network connection or run a command. The answer is pass or fail.

## Probes {#probes}
There are three kinds. A liveness probe restarts a stuck container. A readiness probe keeps traffic away from a container that is not ready. A startup probe gives a slow program time before the other two begin. Without them, Kubernetes only knows whether the process is alive.

## Metrics {#metrics}
Metrics are measurements taken over time, such as CPU use, memory use or the number of requests served. An autoscaler reads them to decide how many pods are needed. People read them to spot trends before they become failures. The command `kubectl top pods` shows current usage when a metrics server is installed.

## A worked example {#example}
Say a new release goes wrong. You list the pods:

```bash
kubectl get pods
kubectl describe pod shop-web-abc
kubectl logs shop-web-abc --previous
```

Work through it in order:

1. The first command shows one pod in ImagePullBackOff and one in CrashLoopBackOff.
2. For the first, `describe` shows that the tag `1.55` was not found. You meant `1.5`. Fix the manifest and apply it again.
3. For the second, the image downloaded, so the problem is in the program. The previous logs say a database address is missing. Add it to the ConfigMap.

A rough time budget helps. With waits of 10, 20, 40 and 80 seconds between restarts, four tries already take 150 seconds, or two and a half minutes. That is why a broken pod may look quiet for a while. It is waiting, not fixed.

If the last state says OOMKilled, the container ran out of memory. Compare its use with its memory limit.

## A common mistake {#mistake}
A common slip is deleting the failing pod at once. The new one fails the same way, and the clues are gone. Read the events and logs first.

## Key points {#key-points}
- Pending means not running yet, and Succeeded means finished well.
- CrashLoopBackOff points to the program. ImagePullBackOff points to the image.
- Probes check health, and metrics show usage over time.
- Describe and logs come before any fix.
