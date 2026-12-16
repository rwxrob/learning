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
| Network plugin | Calico, installed with the Tigera operator and its default iptables data plane | Widely used, with network policy built in; the pod range is set in the config so it never clashes with the VM network |
| Load balancer | MetalLB in layer 2 mode | Gives `LoadBalancer` services real addresses on bare nodes, which clouds do for you |
| Ingress and mesh | Istio, as an optional add-on | Common in enterprises; also acts as the Gateway API implementation |
| Traffic API | The Kubernetes [Gateway API](https://gateway-api.sigs.k8s.io/) | The current standard for routing into a cluster, replacing Ingress |
| Topology | 1 control plane and 2 workers by default; the number of each is a setting | The default fits 15 GB of RAM; 3 control planes is a setting away |
| Prompts | None | Every parameter is an environment variable with a documented default |
| Repeatability | Every step is safe to run again | Matches the habit in my `dot` installers |

## Learning levels

Level 1 is the installer in this plan. Later levels redo the same cluster the way most enterprises deploy bare-node clusters, with Ansible and Kubespray (which runs `kubeadm` underneath) and with infrastructure as code. Each level keeps the same `K8S_*` settings, so a layout such as `K8S_CPS=3` means the same thing at every level.

| Level | What I do | What it teaches |
| --- | --- | --- |
| 1 | The bash installer in this plan | Every manual step and why |
| 2 | My own small Ansible playbook for the same steps | Roles, inventory and idempotence |
| 3 | [Kubespray](https://github.com/kubernetes-sigs/kubespray) against an inventory of the Incus VMs | How teams deploy bare-node clusters |
| 4 | OpenTofu (Terraform) creates the VMs with the [`lxc/incus` provider](https://registry.terraform.io/providers/lxc/incus/latest), then Kubespray builds the cluster | Provisioning as code |
| 5 | ArgoCD installs the add-ons from a Git repo | GitOps on top of the cluster |

- Do them in order. Kubespray hides the steps behind roles, which is harder to debug without having done them by hand.
- The Incus provider can't run commands inside an instance after creating it, so at level 4 OpenTofu (Terraform) creates the machines and Ansible configures them.
- I always use OpenTofu, the open-source fork of Terraform, and whenever it's mentioned I note that it is Terraform. The two share a configuration language, and job postings and most documentation just say "Terraform". I haven't verified every provider on OpenTofu.
- These levels line up with the skill stack rows for Ansible, Infrastructure as code, GitOps and ArgoCD.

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
2. **Read the settings:** environment variables, each with a default (see Configuration below), then validate them all before creating anything.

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
11. **Install Calico:** nodes stay `NotReady` until this is done. The pod range comes from the config and matches the one given to `kubeadm init`.
12. **Join the workers:** with a fresh token and the discovery hash.
13. **Copy the kubeconfig:** to the host, with restrictive permissions.
14. **Verify:** see below.

### Add-ons (optional, in this order)
Each is switched on in the config and installed only after the core cluster verifies, so a failure points at one layer.

- **Gateway API CRDs:** installed first and pinned to a release. They are only a set of resource definitions, and something must implement them.
- **MetalLB:** with an address pool carved from the VM network and layer 2 announcements. Layer 2 needs the nodes to share one network, which they do on the Incus bridge.
- **Istio:** installed with `istioctl` or Helm using a pinned version. It implements the Gateway API (`GatewayClass` `istio`), so one Gateway gets a MetalLB address and routes to a service in the mesh.

**On the "api gateway" question:** the Gateway API and Istio don't conflict. Istio also has its own `Gateway` and `VirtualService` resources, but they're in a different API group, so both can exist. To avoid confusion, the labs use the Gateway API resources and leave Istio's own routing resources for a later comparison. The Gateway API is a specification, not a product, so it's an interface here and not a separate API gateway such as Kong or Envoy Gateway. I'd add one of those later if I want to compare.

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

## Configuration

All settings are environment variables prefixed with `K8S_`. Anything unset takes the default, so `k8s up` alone builds the default cluster. An optional file named by `K8S_CONFIG` can set several at once; variables already in the environment win over the file. The script prints the final values it will use at the start, so a run is reproducible from its own output.

| Variable | Default | Meaning |
| --- | --- | --- |
| `K8S_NAME` | `lab` | Cluster name, used as a prefix for the VMs |
| `K8S_CPS` | `1` | Number of control-plane nodes; must be odd (1, 3 or 5) so `etcd` keeps a quorum |
| `K8S_WORKERS` | `2` | Number of worker nodes; `0` makes the control planes run workloads too |
| `K8S_VERSION` | a pinned minor version | Kubernetes version to install |
| `K8S_CNI` | `calico` | Network plugin; only `calico` at first, with the name kept as a setting for later |
| `K8S_POD_CIDR` | `10.244.0.0/16` | Pod range, which must not overlap the VM network |
| `K8S_SERVICE_CIDR` | `10.96.0.0/12` | Service range |
| `K8S_API_LB` | `haproxy` | How three or more control planes share one API address: `haproxy` or `kube-vip`; ignored with one |
| `K8S_METALLB` | `0` | `1` installs MetalLB |
| `K8S_METALLB_POOL` | a range from the VM network | Addresses MetalLB may hand out |
| `K8S_GATEWAY_API` | `0` | `1` installs the Gateway API CRDs |
| `K8S_ISTIO` | `0` | `1` installs Istio; it implies `K8S_GATEWAY_API=1` and `K8S_METALLB=1` |
| `K8S_ISTIO_MODE` | `sidecar` | `sidecar` or `ambient` |
| `K8S_VCPUS` | `2` | vCPUs per node |
| `K8S_MEM_CP` / `K8S_MEM_WORKER` | `2560MiB` / `2560MiB` | Memory per control-plane and worker node |
| `K8S_DISK` | `20GiB` | Disk per node |

Examples:

```sh
k8s up                                              # 1 control plane, 2 workers
K8S_CPS=3 K8S_WORKERS=0 k8s up                      # 3 control planes that run workloads
K8S_CPS=3 K8S_WORKERS=2 K8S_ISTIO=1 k8s up          # full HA with Istio, MetalLB and the Gateway API
K8S_NAME=test K8S_WORKERS=1 k8s up                  # a second small cluster alongside the first
```

Before creating anything the script checks that:
- Values are valid (an odd control-plane count, known option names, non-overlapping ranges).
- The total memory the layout needs fits in what WSL has free, and fails with the numbers if not; Istio's extra use is included in that sum.
- A cluster with the same name doesn't already exist, unless the settings match the existing one, so a rerun is safe.

Teardown reads the same variables, so `K8S_NAME=test k8s down --yes` removes only that cluster.

## Verification

The script ends by proving the cluster works instead of assuming it:
- All nodes are `Ready`, and the versions match the config.
- The system pods are running.
- A deployment spread across nodes comes up.
- A pod on one node reaches a pod on another, and a service by name (DNS) resolves.
- A default-deny network policy blocks traffic, then an allow rule restores it.
- With add-ons: a `LoadBalancer` service gets an address from MetalLB; a Gateway and `HTTPRoute` send traffic to a service through Istio; a mesh policy that requires mutual TLS rejects plain traffic.

## Labs after it works

These are the enterprise tasks that need real nodes:
- Break a worker (stop `kubelet`), find why it's `NotReady`, and fix it.
- Cordon, drain and uncordon a node.
- Back up and restore `etcd`.
- Upgrade the cluster one minor version, control plane first.
- Rotate certificates and expire a join token.
- Add a node, then remove one.
- Write a Calico policy that denies by default, then allow one path.
- Exhaust the MetalLB pool and see what happens to a new service.
- Route a percentage of traffic to a second version with an `HTTPRoute`.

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
- Istio in sidecar mode or ambient mode? Ambient has fewer moving parts but has had compatibility caveats with some Calico setups, so check the current docs first.
- Which address range does MetalLB take, and is it reachable from Windows, or only from inside WSL2?
- Should `K8S_CONFIG` files be committed as named presets (for example `ha`, `small`, `full`)?
- Should `learn-k8s` be public from the start?

## Limits

- **No GPUs in the nodes.** WSL2 doesn't pass the GPU through to nested VMs. GPU work stays on the Windows-side route my `videos` repo already uses.
- **Memory:** three nodes at 2 vCPUs and 2 to 3 GB each fit in 15 GB, with little to spare. Istio adds noticeable memory use, so with it enabled the workers probably need 3 to 4 GB each; I haven't measured it. More than three nodes would need `.wslconfig` changes in `dot`.
- **Shutdowns:** stopping WSL stops the VMs. The installer should work out whether they restart on their own, or whether `k8s up` handles it.
