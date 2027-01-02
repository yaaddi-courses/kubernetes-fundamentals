# The quieter parts of a cluster

**Covers:** Controller manager, Cloud controller manager, kube-proxy, apiVersion, kubeconfig

## What problem does this solve? {#overview}
You already know the API server, etcd, the scheduler and the kubelet. So you might ask: when a pod dies and a new one appears, who actually noticed? And when you create a Service, what makes traffic reach a pod? Let's meet the parts that answer those questions, and then see how your own commands find the cluster.

## Controller manager {#controller-manager}
Kubernetes works by control loops. A controller looks at what you asked for, looks at what exists, and acts on the difference. The controller manager is the control plane program that runs the built-in controllers. One watches nodes and notices when one stops reporting. Another drives Jobs to completion. Another keeps ReplicaSets at their count. You never talk to it directly. You change objects through the API server, and the controllers react to those changes.

## Cloud controller manager {#cloud-controller-manager}
Some work depends on where the cluster runs. If you ask for a LoadBalancer Service, someone has to call your cloud provider and request a load balancer. That is the job of the cloud controller manager. It keeps provider-specific code out of the other components, so the rest of Kubernetes behaves the same everywhere. A cluster on your own laptop may have no cloud controller manager at all, because there is no provider to talk to.

## kube-proxy {#kube-proxy}
A Service has one stable address, but pods are where the work happens. kube-proxy runs on each node and keeps network rules there, so that traffic sent to a Service is forwarded to one of its pods. When pods come and go, it updates the rules. Despite the name, in its usual modes it does not sit in the middle of every connection; the node's kernel follows the rules. Some network plugins replace kube-proxy with their own method, which is why you may meet a cluster without it.

## apiVersion {#apiversion}
Every object you write carries the same few fields. apiVersion says which part and version of the API you are using, such as v1 for a Pod or apps/v1 for a Deployment. kind says what type of object it is. metadata holds the name and labels. spec describes what you want. Later, the system adds status, which describes what is really happening. A good habit is to read spec and status side by side when something looks wrong: kubectl get pod web -o yaml prints both. You can also point kubectl apply -f at a folder to submit every manifest in it, and kubectl get nodes lists the machines and whether they are ready.

## kubeconfig {#kubeconfig}
How does kubectl know where your cluster is? It reads a kubeconfig file, by default at .kube/config in your home folder. The file lists clusters with their addresses, users with their credentials, and contexts. A context joins one cluster, one user and, if you like, a default namespace. Switching context, with kubectl config use-context, points every later command somewhere else. Treat the file like a password, because anyone holding it can act as you.

## A worked example {#example}
Let's follow one request. You apply a Deployment with three replicas and a LoadBalancer Service in front of it.

1. kubectl reads your kubeconfig and sends both objects to the API server.
2. The Deployment controller, inside the controller manager, creates a ReplicaSet, and the ReplicaSet controller creates 3 pods.
3. The scheduler picks a node for each pod, and each kubelet starts its containers.
4. The cloud controller manager asks the provider for a load balancer.
5. kube-proxy on each node writes rules that send Service traffic to those 3 pods.

Now one node fails, taking 1 pod with it. After the node is judged lost, the ReplicaSet controller sees 2 pods where 3 were asked for, so it creates 3 - 2 = 1 new pod. kube-proxy updates the rules to include it. You typed nothing.

## A common mistake {#mistake}
A common slip is blaming the scheduler when a deleted pod does not come back. The scheduler only chooses a node for pods that already exist. Creating the replacement is a controller's job. So if no new pod object appears, look at the controller's events. If the pod appears but stays Pending, then look at scheduling.

## Key points {#key-points}
- The controller manager runs the loops that keep actual state close to desired state.
- The cloud controller manager handles requests to a cloud provider.
- kube-proxy sets up node rules so Service traffic reaches pods.
- apiVersion, kind, metadata and spec describe an object; status reports reality.
- A kubeconfig holds clusters, users and contexts, and must be kept private.
