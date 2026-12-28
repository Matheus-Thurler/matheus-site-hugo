---
title: "An empty cluster is not a delete: how my daemon could erase VM disks"
date: 2026-12-28
description: "KubeSilicon v0.6.0 ties its state to one cluster, so a recreated kind cluster no longer costs you the VM disks. Also: a tighter job sandbox, an image checksum that could be bypassed, and binaries in the release."
cover: /images/covers/kubesilicon-empty-cluster.webp
readingTime: "6"
katex: false
mermaid: false
draft: false
slug: empty-cluster-not-a-delete-kubesilicon
tags: ['kubernetes', 'kubevirt', 'kubesilicon', 'apple-silicon', 'macos', 'virtualization']
categories: ['kubernetes']
---

After the [last post](/posts/two-daemons-one-disk-kubesilicon/) I left KubeSilicon alone for a month. When I came back, I went through the whole project looking for bugs before adding anything. The worst one was in the design, not in a corner case.

## An object that is not there

`kubesilicond` runs on the Mac and keeps the VM disks. The cluster only stores the `SiliconVM` objects. If an object is deleted while the daemon is down, the daemon notices at the next start and removes the leftover state. That is ordinary controller behavior, and it is what you want.

Now recreate your kind cluster, or start the daemon with the wrong context. The API server answers, the CRDs are there, and the list of VMs is empty. For the daemon, every VM on the Mac looks deleted. v0.5.1 removed all of them, disks included.

An empty answer from the wrong cluster looks exactly like a cleanup request.

v0.6.0 records which cluster the state belongs to, using the UID of the `kube-system` namespace. It is created with the cluster and changes when the cluster is recreated. On a mismatch the daemon stops, touches nothing, and prints what to do:

```
~/.kubesilicon holds VMs or jobs of another cluster: start with another -root, or, to DELETE
their disks and results and use it for this cluster, run: echo <uid> > ~/.kubesilicon/cluster
```

My first version only checked at startup. A second review swapped the cluster under a running daemon and the disk was gone again. So the daemon now also asks before it removes the state of any object it cannot find.

## What else changed

| Situation | v0.5.1 | v0.6.0 |
|---|---|---|
| Cluster recreated, or wrong context | VM disks deleted | the daemon stops, disks stay |
| CRDs not installed | waits forever, quietly | exits and says so |
| Wrong `sha256` on an image | downloads it again non-stop | tries every 30 s |
| VM fails to start | reason only in a file on the Mac | reason in `status.message` |
| VM not `Ready` | its DNS name still resolves | resolves only while `Ready` |
| A Service already has the VM's name | the VM gets part of its traffic | left alone |
| Job ends with background processes | they keep running | they end with it |

## The part outside the sandbox

A `SiliconJob` script runs under `sandbox-exec`. The process that downloads its inputs and uploads its outputs does not. If a job declared `model.pt` as an output and left a symlink there, that process followed the link and uploaded whatever file it pointed to, from anywhere my user can read.

The work directory is now opened once, before the script runs, through Go's `os.Root`. Every path is resolved inside it, so a link that leaves it is refused.

The other one was in the image cache. `spec.disk.sha256` pins an image, but the cache file was named after the URL and the checksum glued together. A URL that ended in the checksum got the same file as the pinned one, and cached images were not checked again. One line break in the key fixed it.

## Install without Go

Releases now carry signed binaries and the CRDs:

```sh
V=v0.6.0
URL=https://github.com/Matheus-Thurler/KubeSilicon/releases/download/$V
mkdir -p ~/.local/bin && curl -fsSL $URL/kubesilicon-$V-darwin-arm64.tar.gz | tar -xz -C ~/.local/bin kubesilicond kubesilicon
kubectl --context kind-<your-cluster> apply -f $URL/crds.yaml
~/.local/bin/kubesilicond -context kind-<your-cluster>
```

The signature is ad hoc and not notarized, so macOS blocks a copy downloaded with a browser. `curl` works.

## Limits

- **Still one Mac.** No failover, no live migration, no GPU for the VMs.
- **The sandbox is not a boundary against hostile code.** Let people create jobs only if you would let them log in to that Mac.
- **A process that detaches with `setsid` outlives its job** and can touch the files of the next job with the same name. It is an [open issue](https://github.com/Matheus-Thurler/KubeSilicon/issues/46).
- **macOS 13 is the minimum on paper.** I only ran it on macOS 27.

## Upgrading

Apply the CRDs and the role again before you restart the daemon. The new check needs to read the `kube-system` namespace, and with the old role the daemon stops and says so.

```sh
kubectl apply -f config/crd/ -f config/rbac/daemon.yaml
make install CTX=kind-<your-cluster>
```

If the state on your Mac is from a cluster that no longer exists, the daemon refuses it on the first start. That is the point: decide what to do with those disks before it does. Each VM image is also downloaded once more.

The full list is in the [release notes](https://github.com/Matheus-Thurler/KubeSilicon/releases/tag/v0.6.0).
