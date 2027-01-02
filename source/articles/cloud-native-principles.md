# The ideas behind cloud native

**Covers:** Cloud native, Microservices, Monolith, Loosely coupled, Immutable infrastructure, Serverless, Knative, VPA, Cluster Autoscaler, KEDA, FinOps, Rightsizing

## What problem does this solve? {#overview}
You have learned many tools. Why do they look the way they do? A few shared ideas explain most of them, and they also explain what things cost.

## Cloud native {#cloud-native}
Cloud native means building and running applications so they use what cloud environments offer: they scale, recover from failure and can be changed often. The CNCF definition names containers, service meshes, microservices, immutable infrastructure and declarative APIs as examples. It applies to public, private and mixed clouds.

## Microservices {#microservices}
Microservices split an application into small services, each with one job, each released on its own.

## Monolith {#monolith}
A monolith is the opposite: one unit, built and released together. It is simpler to start with and is often the right first choice.

## Loosely coupled {#loosely-coupled}
Services are loosely coupled when one can change or fail without dragging the others with it. Clear APIs make that possible.

## Immutable infrastructure {#immutable-infrastructure}
Instead of logging in and editing a running server, you build a new image and replace the old one. Every copy is then the same, and going back means running the previous image.

## Serverless {#serverless}
In a serverless model the platform runs and scales the servers for you. Idle applications can drop to zero copies, and you tend to pay for what you use.

## Knative {#knative}
Knative adds that style to Kubernetes: it runs request-driven workloads and scales them, including down to zero.

## VPA {#vpa}
You know the Horizontal Pod Autoscaler changes the number of pods. The Vertical Pod Autoscaler changes their size, by recommending or setting CPU and memory requests. It is an add-on.

## Cluster Autoscaler {#cluster-autoscaler}
When pods stay Pending because no node has room, the Cluster Autoscaler adds nodes. It removes nodes that are not needed.

## KEDA {#keda}
KEDA scales workloads from events, such as the number of messages waiting in a queue, and can scale to zero.

## FinOps {#finops}
FinOps is the habit of engineering, finance and business looking at cloud cost together and acting on it.

## Rightsizing {#rightsizing}
Rightsizing means setting requests close to what an app really uses. Reserved space costs money whether it is used or not.

## A worked example {#example}
A service has 10 replicas, each requesting 2 CPU cores, so 20 cores are reserved. Measurements show each uses about 0.5 cores at busy times. You rightsize to 0.7 cores, leaving headroom. The reservation falls to 10 x 0.7 = 7 cores, a saving of 13. With 4-core nodes, and ignoring system overhead, the 20 cores needed 5 nodes, while 7 cores fit on 2. The Cluster Autoscaler can then remove nodes.

A queue worker is different. It has nothing to do at night, so KEDA can scale it to 0 and bring it back when messages arrive.

## A common mistake {#mistake}
A common slip is splitting a small application into many services because it sounds modern. Every split adds network calls, deployments and things to watch. Split when a real need appears, such as teams blocking each other.

## Key points {#key-points}
- Cloud native systems are built to scale, recover and change often.
- Microservices are loosely coupled; a monolith ships as one.
- Immutable infrastructure replaces instead of editing.
- HPA changes pod count, VPA pod size, Cluster Autoscaler node count, and KEDA reacts to events.
- Rightsizing and shared cost review are the core of FinOps.
