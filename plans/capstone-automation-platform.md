# Plan: the capstone HPC AI/ML automation platform

Status: **proposal for review.** Nothing in this plan has been built or run.

## Goal

A capstone project that ties the series together: an HPC AI/ML automation platform that submits work to Slurm and Kubernetes, with a queue, workflows, CI/CD, monitoring and failure recovery. It was inspired by a real sample role, the Senior Automation Infrastructure Engineer posting at NVIDIA (requisition JR2025805), which was used to shape this skill set. The posting asks for Python services, production APIs and Kubernetes-hosted systems that hardware engineers rely on, taken from design to production with reliability, observability and failure recovery.

## Architectural assumption: Python works directly with the GPUs

The platform has a layer that talks straight to the GPUs, and that layer is written in Python. It covers:

- **Inventory and health:** reading GPU state through NVML (NVIDIA's management library) and running health checks.
- **MIG partitioning:** creating and destroying Multi-Instance GPU (MIG) instances, so one physical GPU can be split into isolated slices.
- **Workload-side integration:** the code that actually uses the GPU, such as PyTorch jobs and NCCL tests.

The NVIDIA infrastructure postings I read fit this. All 18 name Python, and 5 of them (the AI and ML cluster and infrastructure roles) also name PyTorch, TensorFlow or JAX.

**Why a layer like this is worth building (from NVIDIA's and Slurm's documentation)**

- MIG can be managed through NVML APIs or the `nvidia-smi` command line. Creating GPU instances through NVML is documented as Linux only and needs a privileged user. Toggling MIG mode needs the `CAP_SYS_ADMIN` capability, and creating and destroying instances needs the `mig-config` capability, which root holds by default.
- Slurm treats a MIG instance as a GPU it can schedule, but one guide says Slurm cannot create these partitions dynamically.
- In the Slurm-on-Kubernetes project (Slinky), the bridge and NVIDIA's DRA driver consume MIG devices that already exist, and neither creates nor resizes them. Someone has to create the layout on each GPU node first.
- So a small Python agent on each GPU node can own that gap: set the MIG layout, then tell Slurm and Kubernetes what exists.

**What this does not settle**

- It's a choice, not a requirement. NVIDIA's NVML also has Go bindings, and an unofficial example creates MIG instances with them. The decision to use Python here is about the postings, the PyTorch ecosystem and the learner's likely tools.
- I believe the Python NVML bindings (`nvidia-ml-py`, also known as `pynvml`) expose the MIG functions, but I haven't checked.

## The hardware catch

- MIG is supported only on the NVIDIA GPUs the MIG user guide lists. Those need compute capability 8.0 or higher, and the list I saw includes the A100, A30, H100, H200 and some newer data center and workstation cards. I didn't see consumer GeForce cards on it.
- A WSL2 home lab with a consumer GPU therefore can't do real MIG partitioning. The NVML MIG calls are documented as Linux only, and I wouldn't expect them to work through WSL2's shared GPU. I haven't verified that.
- Options for the MIG part of the capstone:
  - Rent a data center GPU by the hour for those sessions, and show the bill.
  - Write the layer against a recorded or simulated NVML so the logic can be tested without hardware.
  - Say plainly in every video which parts ran on real MIG hardware and which were simulated.

## Components

| Component | What it does | Series it comes from |
| --- | --- | --- |
| API service (Python) | Accepts job requests and submits them to Slurm and Kubernetes | Core tools (REST, Python) |
| GPU agent (Python) | Reads GPU state, sets MIG layouts, runs health checks, reports upward | This plan |
| Queue and workflows | Buffers requests and runs multi-step jobs | Queues and workflows |
| CI/CD | Builds, tests, stores images and deploys from Git | CI/CD and GitOps |
| Observability | Metrics, logs, tickets and alerts | Observability |
| Machine build | Builds and rebuilds the lab from code | Automation |
| AI assistance | Skills and an MCP server that let an agent use the platform, with ask-first rules | AI assistance |

## Languages

Settled: the whole platform is Python, with bash for the glue, so the API service is in Python too. The posting names Python for services, and all 18 NVIDIA infrastructure postings I read name Python. The series also teaches Go, to write and to read, in its own group just before Kubernetes, along with Go templates for Helm. Go is taught, but nothing in this capstone has to be built in it. Whether something should be is an open question in the group plan.

## Open questions

- How do the GPU agent and the API service talk (an HTTP API, a queue, or both)?
- How does the agent keep Slurm's GPU configuration and Kubernetes' device plugin in step with the MIG layout?
- Where does a learner get a data center GPU, and what does it cost?
- What does a failure drill look like for the GPU layer (a GPU falling off the bus, a failed MIG creation)?
- How much of this is in scope for a learner with only a consumer GPU in WSL2?
