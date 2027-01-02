# Storage drivers, sharing and scratch space

**Covers:** CSI, Access mode, emptyDir

## What problem does this solve? {#overview}
You already know volumes, claims and StorageClasses. Three questions remain. How does Kubernetes work with so many kinds of storage? How many machines can use one volume at once? And where do you put files that only matter while a pod lives? Each has a short answer, and together they explain many storage errors you will meet.

## CSI {#csi}
There are many storage products: cloud disks, network file systems, hardware arrays. Putting code for each one inside Kubernetes would tie every storage fix to a Kubernetes release. The Container Storage Interface solves that. A vendor writes a CSI driver, you install it in the cluster, and Kubernetes asks it to create, attach and remove volumes through one common set of calls. A StorageClass names the driver to use in its provisioner field.

Notice the family resemblance. CRI is the standard for container runtimes, CNI for networking and CSI for storage. In each case Kubernetes defines the plug, and others supply what goes into it.

## Access mode {#access-mode}
A volume also has a rule about who may use it. That rule is its access mode, and you ask for one in the claim.

| Mode | Who may mount it |
|---|---|
| ReadWriteOnce | one node, for reading and writing |
| ReadOnlyMany | many nodes, reading only |
| ReadWriteMany | many nodes, reading and writing |
| ReadWriteOncePod | exactly one pod in the whole cluster |

Here is the part that trips people up. ReadWriteOnce counts nodes, not pods. Two pods on the same node can both use such a volume. Also, a mode is only useful if the storage supports it. Many cloud block disks cannot be written from several nodes, so a claim for ReadWriteMany on them will not be satisfied.

## emptyDir {#emptydir}
Not every file deserves a permanent home. An emptyDir volume starts empty when a pod is placed on a node. All containers in the pod can mount it, which makes it a handy way to pass files between an app and its sidecar. It survives a container crash and restart. When the pod is removed from the node, the data is gone for good. Use it for caches and temporary files, never for the only copy of anything.

## A worked example {#example}
A report service has one pod with two containers. The first builds a 200 MiB file and the second uploads it. You mount the same emptyDir in both, so the file is written once and read directly, with no network copy.

Now the upload container crashes. The file is still there, and after the restart the upload resumes. Later the node is drained and the pod is moved. The emptyDir is removed, so the 200 MiB file must be built again on the new node. That is fine for a report you can rebuild, and it would be a disaster for customer orders.

If 3 upload pods on 3 different nodes had to read one shared input folder, you would need a PersistentVolume with ReadOnlyMany or ReadWriteMany, and storage that supports it.

## A common mistake {#mistake}
A common slip is testing on a single node, where a ReadWriteOnce volume seems to be shared without trouble, and then finding that pods on a second node cannot attach it. Check the access mode and where your pods can run before you add replicas.

A second slip is keeping real data in emptyDir because it worked in a demo.

## Key points {#key-points}
- A CSI driver lets a storage system work with Kubernetes.
- Access modes limit how a volume can be mounted, and ReadWriteOnce is per node.
- Check that your storage supports the mode you ask for.
- emptyDir survives container restarts but not pod removal.
- Important data belongs in a PersistentVolume.
