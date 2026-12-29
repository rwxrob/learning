# Core skills

The skills every engineer on the [titles list](titles.md) should learn, each paired with a project for the video series. Every project ends with something the viewer can show, because the early rungs of the career ladder are scarce and shown work substitutes for experience. See the [path](sysde-path.md).

> This is built from a few postings and my own judgment, not a survey. Check it against postings for your target title. Open an [issue](https://github.com/rwxrob/learning/issues) if I've got something wrong. Projects use open tools only and nothing from any employer.

## How the series works

- Each skill is one part of the series, made of several videos, with one project that runs through it.
- Parts build on each other. By the end a viewer has a small running system they built, automated, monitored and wrote up.
- Each part ends with the thing to show: a repo, a dashboard, a runbook or a written incident.

## Core skills for every title

### Linux and the command line

- **Learn:** files, permissions, processes, packages, `systemd`, logs, `grep`, `sed`, `awk`.
- **Project:** set up a Linux machine or VM from scratch and document every step so someone else can repeat it.
- **Show:** the setup notes in a repo.

### One language, used well

- **Learn:** Python first, then compare with Go or C. Read other people's code, not only write your own.
- **Project:** a command-line tool that solves a real chore, with tests.
- **Show:** a repo with a README, tests and a release.

### Automation

- **Learn:** if you do something twice by hand, script it. Idempotent scripts, then a configuration tool such as Ansible.
- **Project:** turn the Linux setup project into a script that builds the same machine with no hand steps.
- **Show:** one command that goes from a blank machine to a working one.

### Git and code review

- **Learn:** branches, signed commits, pull requests, reading a diff, writing a good description.
- **Project:** review an open-source change, then make a small contribution of your own.
- **Show:** a merged or reviewed pull request.

### Networking

- **Learn:** IP, DNS, routing, TLS, firewalls, SSH.
- **Project:** put two machines on a network you design, serve a small service over TLS and restrict it with a firewall.
- **Show:** a network diagram and the config that builds it.

### Troubleshooting

- **Learn:** form a hypothesis, test it, narrow the cause, write down what you found.
- **Project:** break your own system on purpose in five ways and diagnose each one cold, without looking at what you changed.
- **Show:** five short incident writeups.

### Monitoring and observability

- **Learn:** metrics, logs, alerts, and service-level objectives. Prometheus and Grafana are open and widely used.
- **Project:** monitor the system from the earlier projects and set one alert that fires before a user would notice.
- **Show:** a dashboard and an alert rule, plus a note on why you chose its threshold.

### Writing

- **Learn:** runbooks, incident notes, design documents.
- **Runbook:** a written, step-by-step guide for operating a system or handling a known task or failure, written so someone who didn't build it can follow it, even tired at 3 a.m. A good runbook says:
  - what the system is and when to use the runbook
  - the exact commands to run, in order
  - how to check that each step worked
  - what to do if it didn't work, and who to contact next
- **How it differs from the others:** a runbook says *what to do*. An incident note records *what happened* after the fact. A design document explains *why it was built this way*.
- **Project:** write the runbook for the whole system so a stranger could operate it.
- **Show:** the runbook in the repo.

### Reviewing AI output

- **Learn:** read what a model produced, test it, and say why it is right or wrong.
- **Project:** have a model write a script or config for an earlier project, then find and fix what is wrong with it.
- **Show:** the original output, your corrections and what each correction caught.

## Add these for infrastructure and HPC titles

### Containers and Kubernetes

- **Project:** build a cluster, deploy an app to it from Git and recover it after you delete a node.

### A batch scheduler

- **Project:** stand up a small Slurm cluster on VMs, submit jobs, set limits and read why a job is pending. Compare PBS and LSF ideas afterward.

### Infrastructure as code and CI/CD

- **Project:** a pipeline that builds and configures the cluster from a pull request.

### Storage and GPU basics

- **Project:** shared storage for the cluster, and a job that reports what accelerator it sees. Without hardware, learn the concepts and the tooling and say so.

## Add this for software engineer titles

### Data structures, algorithms and system design

- **Project:** design and build a small service, then explain the tradeoffs.
- **Note:** Amazon's software development hiring is known for testing these, but I haven't verified that in my searches.

## Open questions for the series

- What order do the parts go in, and which projects can be skipped by viewers who already know a skill?
- How much of the infrastructure path can be done on WSL2 or a laptop without cloud costs?
- Which projects should share one repo so viewers can follow a single system from start to finish?
