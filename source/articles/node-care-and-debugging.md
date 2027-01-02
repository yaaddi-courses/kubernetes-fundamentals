# Caring for nodes and looking inside pods

**Covers:** Cordon, Drain, nodeSelector, Filtering, Scoring, kubectl exec, Ephemeral container, Port forwarding, Events, Endpoints

## What problem does this solve? {#overview}
Sooner or later a machine needs a patch, or a pod misbehaves and its logs tell you nothing. You need a safe way to empty a node, a way to steer where pods land, and a way to look inside a running workload. Let's take them in that order.

## Cordon {#cordon}
To cordon a node is to mark it closed for new pods. The scheduler skips it. Everything already running there keeps running, which is the part people often miss. You undo it with kubectl uncordon.

## Drain {#drain}
Drain goes further. It cordons the node and then evicts the pods, so their controllers can create replacements elsewhere. Drain respects a PodDisruptionBudget, so it may wait rather than take too many copies down at once. Pods that belong to a DaemonSet need an extra flag, --ignore-daemonsets, because a DaemonSet would put them straight back.

## nodeSelector {#nodeselector}
A nodeSelector is the simplest placement rule. You label some nodes, for example disk=ssd, and add the same label to the pod's nodeSelector. The pod can then go only to matching nodes. If none match, it stays Pending.

## Filtering {#filtering}
The scheduler decides in two steps. First it filters: it throws out every node that cannot run the pod, perhaps because there is not enough unreserved memory, a taint is not tolerated, or a selector does not match.

## Scoring {#scoring}
Then it scores the survivors, using rules such as how evenly work is spread, and picks the highest. If filtering removes every node, there is nothing to score, and the pod waits.

## kubectl exec {#kubectl-exec}
kubectl exec runs a command inside a running container. With the -it flags, as in kubectl exec -it web -- sh, you can open a shell, check a file or test whether a name resolves. It needs a running container that actually contains the command you ask for.

## Ephemeral container {#ephemeral-container}
Many good images contain no shell at all. For that case, kubectl debug adds an ephemeral container to the running pod. It brings its own tools, it is not restarted if it exits, and it is meant only for troubleshooting.

## Port forwarding {#port-forwarding}
kubectl port-forward opens a temporary tunnel from a port on your computer to a port on a pod. You can test a web app in your browser without exposing it to anyone else.

## Events {#events}
Events are short notes Kubernetes records about objects: a pod could not be scheduled, an image could not be pulled, a probe failed. kubectl describe lists them at the bottom. For program output use kubectl logs, and add -f to follow new lines as they arrive. They are kept only for a limited time, so read them soon.

## Endpoints {#endpoints}
A Service sends traffic to the addresses of ready pods that match its selector. That list is its endpoints. An empty list usually means the selector is wrong or no pod is ready.

## A worked example {#example}
A web page returns errors. You have 3 replicas behind a Service.

1. kubectl get pods shows 3 pods, but only 1 is ready, so 2 are not receiving traffic.
2. kubectl describe on a failing pod shows events saying the readiness probe failed.
3. kubectl logs shows the app cannot reach the database.
4. The image has no shell, so you add a debug container and look up the database name. It does not resolve.

You found a wrong Service name in a ConfigMap. After fixing it and restarting the pods, 3 of 3 are ready, and each handles about one third of the traffic instead of one pod carrying all of it.

## A common mistake {#mistake}
A common slip is deleting a failing pod straight away. Its replacement starts clean, and you lose the clue. Look at events and logs first, then delete if you still want to.

## Key points {#key-points}
- Cordon blocks new pods; drain also moves the existing ones away.
- A nodeSelector limits pods to labelled nodes.
- The scheduler filters nodes, then scores the rest.
- exec and debug let you look inside; port-forward lets you test locally.
- Events and endpoints often explain a problem before logs do.
