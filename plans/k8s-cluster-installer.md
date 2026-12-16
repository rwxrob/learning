# Plan: a self-teaching Kubernetes cluster installer for WSL2

Status: **proposal for review.** Nothing in this plan has been built or run.

## Goal

A script that stands up, and tears down, a multi-node Kubernetes cluster under WSL2 using the same steps a team follows on raw nodes in an enterprise. It takes no prompts. Everything it needs comes from one config file, and every step in the script is commented well enough that reading the script teaches the procedure.

This supports the [skill stack](../README.md#skill-stack): Kubernetes is at 4 with a goal of 4, so this is how I keep that skill sharp and practice the node-level work that managed clusters and `kind` hide.

## Design decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Node type | Real VMs, with their own kernel and systemd | The closest to raw enterprise nodes that WSL2 allows |
| VM tool | [Incus](https://linuxcontainers.org/incus/) in VM mode, using `/dev/kvm` | Scriptable and quick to create and destroy; available from Ubuntu's own apt |
| Cluster tool | `kubeadm` | It's the standard bare-node procedure, so the steps transfer to real hardware |
| Container runtime | `containerd` with the systemd cgroup driver | What `kubeadm` clusters use by default |
| Network plugin | Cilium by default, chosen in the config (Calico or Flannel as alternatives) | Cilium is widely used; the choice is a config value, not code |
| Topology | 1 control plane and 2 workers, set in the config | Fits 15 GB of RAM; an optional 3-control-plane layout is a later stretch |
| Prompts | None | Parameters come from the config file and environment only |
| Repeatability | Every step is safe to run again | Matches the habit in my `dot` installers |

## Where the pieces live

| Piece | Home | Why |
| --- | --- | --- |
| `install/ubuntu/install-incus` | [`dot`](https://github.com/rwxrob/dot) | Machine setup, optional and not part of `install-all` |
| The cluster scripts and labs | A new `learn-k8s` repo | Keeps `dot` about machine setup, and gives the labs room to grow |
| This plan | `learning` | The plan and scores live here |

## What the installer does

The script is one file with numbered steps. Each step starts with a comment block saying what it does, why an enterprise team does it, and what breaks without it.

### Per-machine setup (once)
1. **Check the host:** `/dev/kvm` exists, enough CPU and memory is free, and Incus is installed and initialized.
2. **Read the config:** one file holds cluster name, node names and counts, vCPUs, memory, disk, Kubernetes version, network plugin, pod and service ranges.

### On each node (what a team does on raw machines)
3. **Create the machines:** VMs from an Ubuntu image, with fixed names and addresses so certificates and joins are stable.
4. **Base preparation:** set hostnames, make time sync work, and update packages.
5. **Turn swap off:** the kubelet refuses to run with it by default.
6. **Load kernel modules:** `overlay` and `br_netfilter`.
7. **Set sysctls:** IP forwarding and bridge traffic through iptables.
8. **Install `containerd`:** and set `SystemdCgroup = true`.
9. **Install `kubeadm`, `kubelet` and `kubectl`:** from the official package repository for the chosen minor version, then hold them so a routine update can't upgrade the cluster by accident.

### Building the cluster
10. **Initialize the control plane:** `kubeadm init` with a **config file**, not flags, as teams do so the setup is reviewable and repeatable.
11. **Install the network plugin:** nodes stay `NotReady` until this is done.
12. **Join the workers:** with a fresh token and the discovery hash.
13. **Copy the kubeconfig:** to the host, with restrictive permissions.
14. **Verify:** see below.

### Teardown
15. **`down`:** delete the VMs, the host kubeconfig and local state. It needs an explicit flag, such as `--yes`, since it must not prompt.
16. **`reset` (a lighter option):** run `kubeadm reset` on each node and leave the VMs, to practice rebuilding without recreating machines.

## Commands

```text
k8s up       # build everything from the config file
k8s down     # tear it all down (needs --yes)
k8s status   # nodes, versions, what's running
k8s verify   # run the checks below
```

## Verification

The script ends by proving the cluster works instead of assuming it:
- All nodes are `Ready`, and the versions match the config.
- The system pods are running.
- A deployment spread across nodes comes up.
- A pod on one node reaches a pod on another, and a service by name (DNS) resolves.
- A default-deny network policy blocks traffic, then an allow rule restores it.

## Labs after it works

These are the enterprise tasks that need real nodes:
- Break a worker (stop `kubelet`), find why it's `NotReady`, and fix it.
- Cordon, drain and uncordon a node.
- Back up and restore `etcd`.
- Upgrade the cluster one minor version, control plane first.
- Rotate certificates and expire a join token.
- Add a node, then remove one.

These overlap with what the CKA exam covers, if I ever want that certification.

## Phases

1. **Decide:** review this plan and settle the open questions.
2. **Incus installer in `dot`:** optional, as a PR.
3. **`learn-k8s` repo:** the skeleton, in the same style as `learn-c` and `learn-pic`.
4. **The installer:** built one step at a time, tested after each step.
5. **Labs:** one per Friday session, recorded where it helps.
6. **Stretch:** a 3-control-plane layout, a Talos track, and a separate Slurm cluster on the same tool.

## Open questions

- Does mirrored networking in `.wslconfig` let the VMs reach the internet and each other? This must be checked first.
- Is nested virtualization fast enough on this machine?
- Which Kubernetes minor version to pin first?
- Cilium or Calico as the default?
- Should the config be one file or one per cluster layout?
- Should `learn-k8s` be public from the start?

## Limits

- **No GPUs in the nodes.** WSL2 doesn't pass the GPU through to nested VMs. GPU work stays on the Windows-side route my `videos` repo already uses.
- **Memory:** three nodes at 2 vCPUs and 2 to 3 GB each fit in 15 GB, with little to spare. More than three nodes would need `.wslconfig` changes in `dot`.
- **Shutdowns:** stopping WSL stops the VMs. The installer should work out whether they restart on their own, or whether `k8s up` handles it.
