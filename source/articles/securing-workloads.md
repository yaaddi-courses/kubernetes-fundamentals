# Who may do what, and what a pod may do

**Covers:** Authentication, Authorization, Admission control, ServiceAccount, Least privilege, securityContext, Pod Security Standards, Pod Security Admission, Image scanning

## What problem does this solve? {#overview}
A cluster runs other people's code and holds your secrets. Security here is not one switch. It is a set of checks, each asking a different question. Let's walk through them in the order you meet them.

## Authentication {#authentication}
The first question is: who are you? The API server checks a certificate, a token or an identity from an outside provider. Kubernetes keeps no user database of its own.

## Authorization {#authorization}
The second question is: may you do this? RBAC is the usual answer. A request to delete pods is allowed only if some role bound to you grants that verb on that resource.

## Admission control {#admission-control}
The third question is: is the object acceptable? Admission controllers run after authorization and before the object is stored. Some change it, such as adding default resource requests from a LimitRange. Others reject it, such as a pod that breaks a security rule.

## ServiceAccount {#serviceaccount}
Programs need identities too. A ServiceAccount is the identity of processes in a pod. Every namespace has a default one. It is better to give each app its own, so you can grant rights to it alone.

## Least privilege {#least-privilege}
Grant only what is needed. If an app only reads ConfigMaps, a role that reads ConfigMaps in one namespace is enough. If the app is taken over, the damage stays small.

## securityContext {#securitycontext}
This block in a pod or container spec sets how the process runs. runAsNonRoot refuses to start a root container. You can also drop Linux capabilities, forbid privilege escalation and make the root file system read-only with readOnlyRootFilesystem.

## Pod Security Standards {#pod-security-standards}
Writing those settings for every pod is easy to forget, so Kubernetes defines three levels. Privileged allows everything. Baseline blocks the known dangerous settings. Restricted follows current hardening practice and is the strictest.

## Pod Security Admission {#pod-security-admission}
This built-in admission controller applies a level to a namespace through labels. It can enforce, meaning reject, or only warn and record. It replaced the older PodSecurityPolicy, which was removed in version 1.25.

## Image scanning {#image-scanning}
Your image includes libraries you did not write. Scanners such as Trivy compare them with lists of known vulnerabilities. Scan when you build, and scan again later, because new flaws are found in old code. Small base images help: fewer parts, fewer problems.

## A worked example {#example}
A new developer tries to create a pod that runs as root in a namespace labelled to enforce Restricted.

1. Authentication succeeds: the token is valid.
2. Authorization succeeds: a RoleBinding lets the developer create pods.
3. Admission fails: the pod does not set runAsNonRoot.

So 2 of 3 gates passed, and the object is never stored. The developer adds runAsNonRoot, drops all capabilities, turns off privilege escalation and sets a default seccomp profile. All 3 gates pass.

## A common mistake {#mistake}
A common slip is binding a powerful role to the default ServiceAccount to make an error go away. Every pod in that namespace that uses it then gets the same power. Create a separate account for the one app that needs it.

## Key points {#key-points}
- Authentication asks who, authorization asks may you, admission asks is this object acceptable.
- Pods use ServiceAccounts; give each only what it needs.
- A securityContext controls user, capabilities and file system.
- Pod Security Standards are Privileged, Baseline and Restricted.
- Scan images at build time and again later.
