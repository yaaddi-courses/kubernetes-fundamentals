# Ports, APIs, gateways and roles

**Covers:** Port, Ports, API, Proxy, Gateway API, HTTPRoute, Roles, ClusterRole

## Traffic in and permissions around it {#overview}
Two questions come up whenever a cluster is shared and reachable. How does a message find the right program, and who is allowed to change things? This article gathers the words used to answer both. Some are general computing terms. Others are Kubernetes objects that you will write yourself.

## Port {#port}
A port is a number that tells apart the programs listening on one network address. A web server often listens on port 80 or 8080. A Service also has a port, and it forwards to the port on which the container listens.

## Ports {#ports}
One pod can open several ports, for example one for web traffic and one for measurements. Each needs its own number.

## API {#api}
An API, or application programming interface, is the agreed way for programs to talk to each other. The Kubernetes API is served by the API server. Every object you create, from pods to quotas, goes through it, whether you use `kubectl` or your own program.

## Proxy {#proxy}
A proxy is a go-between: traffic reaches it first, and it forwards the traffic for someone else. It can add encryption, count requests or choose which copy should answer. In a pod, a proxy is often added as a helper beside the main program.

## Gateway API {#gateway-api}
Gateway API is the newer set of objects for bringing traffic into a cluster. The older Ingress API still works, but it is frozen and gets no new features. Gateway API splits the job: a Gateway describes where traffic enters, and route objects describe where it goes. It is installed as an add-on, together with an implementation such as Envoy Gateway or Cilium.

## HTTPRoute {#httproute}
An HTTPRoute is the route object for web traffic. It matches a host name or a path and sends the request to a Service. It attaches to a Gateway. It can also split traffic between two versions, which is useful for trying a new release on a few users.

## Roles {#roles}
Roles are lists of allowed actions, such as reading pods or updating Deployments. A Role belongs to one namespace. It grants nothing on its own. A RoleBinding hands it to a user or service account.

## ClusterRole {#clusterrole}
A ClusterRole is a list of allowed actions that is not tied to a namespace. It is needed for things that belong to the whole cluster, such as nodes. Bound with a ClusterRoleBinding, it applies everywhere. Bound with a RoleBinding, it applies only in that namespace.

## A worked example {#example}
Here is a route that sends shop orders to their own Service:

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: shop
spec:
  parentRefs:
    - name: shop-gateway
  hostnames: ["shop.example.com"]
  rules:
    - matches:
        - path:
            type: PathPrefix
            value: /orders
      backendRefs:
        - name: orders
          port: 80
```

Follow one message:

1. It reaches the Gateway named `shop-gateway`.
2. The host and the path `/orders` match the rule.
3. It goes to the `orders` Service on port 80.
4. The Service passes it to one of its pods.

Now the access side. Three teams each need to read pods in their own namespace. You can write 1 ClusterRole and 3 RoleBindings, not 3 separate Roles. Each team sees only its own namespace. One ClusterRoleBinding instead would show every team all 3 namespaces.

## A common mistake {#mistake}
A common slip is binding a ClusterRole across the cluster when one namespace was enough. Start narrow and widen only when needed.

## Key points {#key-points}
- A port picks the program, and a proxy passes traffic on.
- Gateway API succeeds Ingress, with HTTPRoute for web rules.
- A Role covers one namespace, and a ClusterRole can cover all.
