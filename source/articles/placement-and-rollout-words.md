# Helpers, placement, storage claims and rollouts

**Covers:** Sidecar, Sidecars, Affinity, Scheduling, Claim, Claims, Provisioning, Rollout

## Short words with a precise meaning {#overview}
Conversations about clusters are full of short forms. People say sidecar instead of sidecar container, claim instead of PersistentVolumeClaim and rollout instead of the whole process of releasing a version. This article explains those short words, so that a sentence from a colleague or an error message makes sense at once.

## Sidecar {#sidecar}
A sidecar is a helper container that lives in the same pod as the main program. It shares the pod's network and can share its storage. Kubernetes has a built-in form of it: an entry under `initContainers` with `restartPolicy: Always`. Such a helper starts before the main container and keeps running beside it.

## Sidecars {#sidecars}
Sidecars often ship logs, handle encryption or reload settings. They let a team write a helper once and attach it to many applications. Each one still uses CPU and memory, so count them when you plan the size of your pods.

## Affinity {#affinity}
Affinity is a preference or rule about where a pod should go. Node affinity pulls a pod towards nodes with certain labels. There is also pod affinity, which places pods near other pods, and anti-affinity, which keeps them apart, for example so that two copies do not share one machine.

## Scheduling {#scheduling}
Scheduling is the act of choosing a node for a new pod. The scheduler first removes the nodes that cannot take it, then ranks the rest. It considers requested resources, affinity rules, taints and tolerations. Once chosen, a pod does not move. If it must go elsewhere, it is replaced.

## Claim {#claim}
A claim is the short form of PersistentVolumeClaim. It is a request for storage with a size and an access mode. The pod refers to the claim, never to the disk itself.

## Claims {#claims}
Claims belong to a namespace. A claim stays unbound until a matching volume exists. When you delete a claim, the reclaim policy of the volume decides what happens to the disk: Delete removes it, and Retain keeps it.

## Provisioning {#provisioning}
Provisioning means preparing a resource so that it can be used. For storage, it can be manual, with an administrator creating disks ahead of time, or dynamic, with a StorageClass creating a disk when a claim asks for one. Dynamic provisioning is the usual way in cloud clusters.

## Rollout {#rollout}
A rollout is the process of moving a Deployment to a new version. It replaces pods step by step. You can watch it with `kubectl rollout status`, pause it, resume it or undo it.

## A worked example {#example}
Follow one release of a shop with 4 copies, each with a log helper and no storage claim:

```bash
kubectl set image deployment/shop-web web=shop/web:1.5
kubectl rollout status deployment/shop-web
```

1. The rollout starts a new pod.
2. Scheduling picks a node. An anti-affinity preference keeps it away from a node that already runs a copy.
3. The sidecar starts first, then the web program.
4. When the pod is ready, an old one is stopped.
5. This repeats until all 4 are new.

Count the resources. If the program requests 200 millicores and its sidecar 50, each pod asks for 250. Four pods ask for 1,000, which is one core. During the rollout, one extra pod may exist, so the peak is 1,250 millicores.

For storage, imagine 3 claims of 10 gigabytes each. With dynamic provisioning, 3 disks appear on demand, 30 gigabytes in all, and nobody creates them by hand.

## A common mistake {#mistake}
A common slip is making affinity rules too strict. If no node satisfies them, the pod waits forever. Prefer a soft preference unless the rule is essential.

## Key points {#key-points}
- A sidecar is a helper in the same pod.
- Scheduling picks a node, and affinity guides the choice.
- A claim asks for storage, and provisioning creates it.
- A rollout replaces pods gradually and can be undone.
