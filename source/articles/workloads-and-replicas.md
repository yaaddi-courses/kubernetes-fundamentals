# Workloads, controllers, replicas and Jobs

**Covers:** Workload, Workloads, Controller, Controllers, Replica, Replicas, Job, Jobs

## Words you will meet everywhere {#overview}
Kubernetes pages use a few general words again and again. They describe what you run, who looks after it and how many copies exist. None of them is hard, but each has a precise meaning. Learning them once saves you from guessing later, whether you are reading a manifest, an error message or a colleague's note.

## Workload {#workload}
A workload is an application that runs on the cluster, seen as one thing you manage. A web shop's front end is a workload. A nightly report is another. The word covers the pods and the object that manages them. When someone says a workload is unhealthy, they mean the application as a whole, not one particular pod.

## Workloads {#workloads}
Different workloads have different needs. Some must stay up all the time, such as a web server. Some need a stable name and their own disk, such as a database. Some must run on every node, such as a log collector. Some run once and finish. Kubernetes offers a different object for each shape, so the first question about any new program is which shape it has.

## Controller {#controller}
A controller is a program inside the control plane that watches the cluster and fixes differences. You state what you want, and the controller compares it with what exists. If something is missing, it creates it. If there is too much, it removes it. It then keeps watching. This repeated comparison is often called a control loop.

## Controllers {#controllers}
There are many controllers, and each handles one kind of object. One manages ReplicaSets, another manages Deployments, and others handle nodes or Jobs. You rarely talk to them. You change the wanted state through the API server, and the right controller notices.

## Replica {#replica}
A replica is one of several identical copies of a pod. If you ask for three replicas of your front end, you get three pods made from the same template. Each can serve the same kind of work, so traffic can be shared between them.

## Replicas {#replicas}
Replicas give you two things. The first is capacity, because more copies serve more users. The second is survival, because when one copy or one machine fails, the others keep working. A single replica gives neither. Every update or failure then risks a gap for your users.

## Job {#job}
A Job is the object for work that ends. It starts one or more pods and waits for them to finish successfully. If a pod fails, the Job tries again, up to a limit. After success, nothing is restarted. Converting a file or preparing a database are typical examples.

## Jobs {#jobs}
Jobs can run one at a time or several in parallel. A CronJob creates Jobs on a schedule. Finished Jobs stay for a while so that you can read their logs, and you can set a time after which they are removed.

## A worked example {#example}
Picture a small shop with three workloads:

| Workload | Shape | Object | Replicas |
|---|---|---|---|
| Web front end | always on | Deployment | 3 |
| Database | needs its own disk | StatefulSet | 1 |
| Nightly report | runs and ends | CronJob | none |

Now walk through a night. At 3 a.m. a node fails and takes one front end pod with it. The controller sees 2 replicas instead of 3 and creates a new one on another node. Users notice little, because the 2 remaining copies carry the load: each now serves about half of the traffic, not a third.

At 4 a.m. the CronJob creates a Job. The Job starts a pod, which works for 10 minutes and exits with success. Nothing restarts it. Over a week, that makes 7 Jobs and about 70 minutes of work.

If the report had been a Deployment, it would have started again each time it finished, and you might have sent hundreds of copies of the same report.

## A common mistake {#mistake}
A common slip is deleting a pod to get rid of an application. The controller makes a new one. Delete or scale the managing object instead.

## Key points {#key-points}
- A workload is an application you manage, and its shape decides which object to use.
- Controllers compare the wanted state with reality and fix the difference.
- Replicas are identical copies, for capacity and survival.
- A Job is for work that ends.
