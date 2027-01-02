# How pods talk to each other

**Covers:** CNI, NetworkPolicy, Headless Service, Service mesh, mTLS

## What problem does this solve? {#overview}
Pods land on many machines, and they still need to talk. You may wonder how a pod on one node reaches a pod on another, and how you stop it from reaching things it shouldn't. Let's build the picture from the ground up.

## The pod network {#pod-network}
Kubernetes asks for a simple model. Every pod gets its own IP address, and pods can reach one another across nodes without their addresses being translated on the way. Containers inside the same pod share that address, so they talk over localhost. Because every pod has a real address, you do not have to juggle port numbers between applications the way you might on a single shared machine.

## CNI {#cni}
Kubernetes does not build that network itself. A network plugin does, following the Container Network Interface. Cilium and Calico are well known examples. Without a working plugin, pods cannot be connected and nodes do not become ready.

## NetworkPolicy {#networkpolicy}
By default every pod may talk to every other pod. A NetworkPolicy changes that for the pods it selects: only the connections it allows get through. You can restrict incoming traffic, outgoing traffic or both. There is a catch that surprises people. The policy is only a description. The network plugin has to enforce it, and a plugin without that support ignores it silently.

## Headless Service {#headless-service}
A normal Service gives you one virtual address. Sometimes you want the individual pods instead, for example when database members must find each other by name. Set clusterIP to None and you have a headless Service. DNS then returns the pod addresses. With a StatefulSet, each pod also gets its own stable name.

## Service mesh {#service-mesh}
As the number of services grows, every team ends up writing the same retry, encryption and measurement code. A service mesh moves that work into the platform. Istio and Linkerd are examples. Many meshes add a proxy as a sidecar next to each app, and some newer designs run proxies per node instead. The app code stays as it was.

## mTLS {#mtls}
Ordinary TLS lets your browser check who the server is. Mutual TLS goes both ways: each side presents a certificate, and the traffic is encrypted. A mesh can issue and rotate those certificates for you.

## A worked example {#example}
A shop has 3 parts: a web front end, an order API and a database. You want only the API to reach the database.

Without a policy, all 3 can connect to it, so there are 2 possible callers, the front end and the API. You write a NetworkPolicy that selects the database pods and allows incoming traffic only from pods labelled app=orders, on the database port. Now there is 1 caller. If someone takes over the front end, a direct connection to the database is refused.

To check it, run a short command from a front end pod and see it time out, then run the same command from an API pod and see it connect.

## A common mistake {#mistake}
A common slip is writing a policy, seeing no error, and assuming the traffic is blocked. If the network plugin does not support policies, nothing changes. Always test a connection that should fail.

## Key points {#key-points}
- Every pod has its own IP, and pods reach each other across nodes.
- A CNI plugin builds that network.
- Without a NetworkPolicy, all pod traffic is allowed.
- A headless Service returns pod addresses instead of one virtual address.
- A service mesh adds mutual TLS, traffic control and measurements without code changes.
