# Getting a change safely to users

**Covers:** Continuous integration, Continuous delivery, Continuous deployment, Pipeline, GitOps, Argo CD, Flux, Drift, Canary, Blue-green, Recreate

## What problem does this solve? {#overview}
Writing a change is only half the job. It still has to be checked, packaged and released without breaking things for users. Let's follow the path and meet the words for each step.

## Continuous integration {#continuous-integration}
Instead of merging weeks of work at once, people merge small changes often. Each merge is built and tested automatically. A broken change is found within minutes, while you still remember what you did. It also keeps each review small enough for a colleague to read with care.

## Continuous delivery {#continuous-delivery}
Here every change that passes is kept ready to release. A person, or a business decision, still chooses when.

## Continuous deployment {#continuous-deployment}
This removes that last manual step: whatever passes the checks goes to production automatically. The two names look alike, and the difference is exactly that final button.

## Pipeline {#pipeline}
The automated chain of build, test and release steps is called a pipeline. For containers it usually ends by pushing a new image to a registry.

## GitOps {#gitops}
GitOps makes a Git repository the record of what should be running. You change the files with a commit, and software in the cluster pulls them and applies them, again and again. You get a history, reviews and an easy way back.

## Argo CD {#argo-cd}
Argo CD is a widely used GitOps tool with a web view that shows whether the cluster matches Git.

## Flux {#flux}
Flux is another, built as a set of controllers that follow Git repositories and apply what they find, including Helm charts and Kustomize folders.

## Drift {#drift}
When the running system differs from what Git says, that is drift. A GitOps tool reports it and, if you allow, puts the declared state back.

## Canary {#canary}
Now to releasing. A canary gives the new version a small share of traffic. You watch errors and latency, then widen the share or go back.

## Blue-green {#blue-green}
Here two full environments exist. Blue serves users while green is prepared and tested. Then traffic switches over at once, and switching back is equally quick. It costs double capacity for a while.

## Recreate {#recreate}
Recreate is the plain one: stop every old pod, then start the new ones. Users see downtime, but two versions never run together. A Deployment offers Recreate and RollingUpdate. Canary and blue-green usually need extra work or tools.

## A worked example {#example}
Your app has 20 replicas and takes 1,000 requests per second. You start a canary with 1 new pod beside 19 old ones. If traffic is spread evenly, the new pod gets 1,000 / 20 = 50 requests per second, which is 5 percent.

The new version fails 4 percent of its requests, so 2 requests fail per second. You roll back after a minute, and about 120 requests failed. Had you replaced all 20 pods at once, 4 percent of 1,000 is 40 failures per second, or 2,400 in the same minute.

## A common mistake {#mistake}
A common slip in GitOps is fixing production by hand with kubectl and not updating Git. The tool sees drift and may undo your fix. Make the change in Git.

## Key points {#key-points}
- Continuous integration tests small merges; delivery keeps them releasable; deployment ships them automatically.
- GitOps keeps the desired state in Git, applied by tools such as Argo CD or Flux.
- Canary limits risk, blue-green switches at once, Recreate accepts downtime.
