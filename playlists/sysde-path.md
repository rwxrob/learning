# Playlist: the path to systems development engineering for HPC and ML

A progressive path for people who want to do what I do: operate Linux systems, batch schedulers and Kubernetes where machine learning work runs, and write the software that monitors and submits that work. Take the stages in order. Each ends with something you can show.

> This describes the public technologies and a general career path only. It says nothing about any employer's systems. Open an [issue](https://github.com/rwxrob/learning/issues) to suggest a better step.

## Stage 1: Linux fundamentals

- The command line, files, permissions, processes and packages
- Users, groups and `sudo`
- Text tools: `grep`, `sed`, `awk`, `find`
- Editing and reading logs
- **Show:** a Linux machine or VM you set up and documented from scratch

## Stage 2: Scripting and git

- Bash scripting (use `[[ ]]` and read other people's scripts)
- Python for automation
- Git and GitHub, with signed commits and pull requests
- **Show:** a repo of small, tested scripts that solve real chores

## Stage 3: Networking and services

- IP, DNS, routing, firewalls and SSH
- systemd services and timers
- Web servers, TLS and a REST API you build and call
- **Show:** a small service on your own machine, reachable and secured

## Stage 4: Monitoring and troubleshooting

- Metrics, logs and alerting (Prometheus and Grafana are open and widely used)
- Reading symptoms and narrowing causes
- Writing runbooks and incident notes
- **Show:** a dashboard and alert for something you run, plus a written incident you caused and fixed

## Stage 5: Automation and infrastructure as code

- Ansible
- CI/CD with GitHub Actions
- Reproducible environments
- **Show:** a pipeline that builds and configures a machine without hand work

## Stage 6: Containers and Kubernetes

- Containers and images
- Kubernetes objects, networking, storage and troubleshooting
- Application design for Kubernetes and GitOps with ArgoCD
- **Show:** a cluster you built, with an app deployed by Git

## Stage 7: Batch scheduling and HPC

- Slurm: partitions, queues, limits, accounting and fair-share
- PBS and how its ideas compare
- Node health, draining and reading why a job is pending
- Shared storage and GPU basics
- **Show:** a small Slurm cluster on VMs, with documentation

## Stage 8: Writing the tooling

- Wrappers for job submission
- Health checks and monitoring for the scheduler and cluster
- A small API or dashboard that shows job state
- **Show:** a tool other people could use, with a README

## Stage 9: Operating for others

- Supporting developers who submit and consume models
- On-call practice, change control and capacity planning
- Working with ticketing and observability tools used in companies
- **Show:** a case writeup of a problem you diagnosed end to end, with no private data

## Getting hired along the way

### The ladder

SysDE is not the lowest rung. This is the ladder the postings suggest, from searches of Amazon and NVIDIA postings on 2026-12-30. Treat the counts as a rough picture.

| Rung | Example titles | What the postings show |
| --- | --- | --- |
| 1. Support or data center | IT Support Engineer I; Data Center Technician; Technical Support Engineer I; Cloud Support Engineer | At Amazon, 2026-12-30: 602 Data Center Technician postings and 203 Data Center Operations Technician postings (about 58% to 61% ask for at most 1 year of experience), 125 IT Support Engineer, Technician or Associate postings (81% ask for at most 1 year), and only 1 posting titled help desk or service desk. Worldwide, not only the US. The most numerous entry roles, and the least about software |
| 2. SysDE I | System Development Engineer I | A real entry level, but few postings (about five in one search; most SysDE postings are unleveled or senior). Typical qualifications: experience automating, deploying and supporting infrastructure, one programming language and Linux. Some want a bachelor's degree |
| 3. SysDE II, then senior | System Development Engineer II; Senior System Development Engineer | The bulk of SysDE postings. The median years asked for is 2 across all SysDE postings |
| 4. HPC and AI infrastructure | HPC Operations Engineer; HPC AI Cluster Engineer; AI Infrastructure Engineer | In the 17 NVIDIA postings I read, the median experience asked for was 8 years |
| 5. Senior automation infrastructure | Senior Automation Infrastructure Engineer | The NVIDIA posting I read asks for 10 years and pays $187,500 to $442,000 base, depending on level |

- **Rung 1 is not growing, and the postings count is not the same as openings.** BLS counts 903,100 computer support specialists in 2025 and projects a 3% decline to 2035 (24,300 fewer jobs). For user support (help desk), it's 750,600 jobs and a 3% decline, which BLS attributes to chatbots and other automation. Network support is 152,500 jobs and roughly flat (1% growth). BLS expects about 48,700 openings a year across all computer support, and says all of them come from people leaving or changing occupations, none from growth. So entry openings exist, but they are replacement openings in a shrinking field.
- **The Amazon counts are one company's postings,** repeated across sites and countries (the data center technician postings cover 59 locations). By title they are mostly data center hardware roles, not help desk, though I haven't read the full descriptions. They show an employer hiring many people with little experience. They don't show those people move up to SysDE. I have no data on promotions.
- **SysDE has the lowest bar of the four main careers** (SysDE, SDE, HPC infrastructure and security): 41% of SysDE postings list no years, against 6% for SDE. It still asks for experience automating and supporting infrastructure, which the home lab and the evidence are for. See the career comparison in `career-comparison.md`.
- **NVIDIA's new college graduate postings I saw were mostly chip design and verification,** not infrastructure. I haven't found an NVIDIA entry rung for this path.
- **A SysDE title doesn't always mean infrastructure.** One "System Development Engineer I" posting I saw was a finance and controllership systems role.

### Roles and interviews

- **First roles:** IT support, data center technician or NOC work are normal starting points, not failures.
- **Next roles:** SysDE, then HPC / AI infrastructure engineer.
- **Ask in interviews:** about on-call rotations, staffing and how incidents are handled. Sustainable means asking.

See also: [modern high-demand tech careers](high-demand-careers.md) and [Targeting a role](../target-role.md).
