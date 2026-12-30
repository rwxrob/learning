# Comparing four careers

SysDE (systems development engineer), SDE (software development engineer), HPC and AI infrastructure engineer, and security engineer, compared by what employers list in their job postings. See [titles](titles.md) and [company titles](company-titles.md) for what the titles mean and how common they are.

## How this was collected

- **Date:** 2026-12-30, from Amazon's and NVIDIA's public job sites.
- **SysDE:** 269 Amazon postings in the job family "System Development Engineering" with "System" or "Systems" in the title.
- **SDE:** 1,546 Amazon postings in the software development category with SDE-style titles, including senior and principal levels.
- **Security engineer:** 171 Amazon postings titled Security Engineer, Application Security Engineer and close variants (AWS Security, AI Security, Platform Security and others).
- **HPC and AI infrastructure engineer:** 17 NVIDIA postings, because Amazon has almost none (earlier I found two "HPC Platform Engineer" postings). The titles are operations and infrastructure roles: HPC Operations Engineer, HPC Site Reliability Engineer, HPC AI Cluster Engineer, AI Infrastructure Engineer, observability and storage engineers. I excluded compiler, math library, performance, architect, support, security and management roles.
- **What I searched:** only the qualification text. At Amazon that's the basic and preferred qualifications. At NVIDIA it's the "What we need to see" and "Ways to stand out" sections. A match means the word appears there, not that it is required.

## The comparison

Share of postings whose qualification text mentions each topic. The HPC column is a small sample from a different company, so compare it loosely.

| Topic | SysDE | SDE | HPC infrastructure | Security |
| --- | ---: | ---: | ---: | ---: |
| Python | 93% | 9% | 100% | 76% |
| Linux or Unix | 61% | 4% | 65% | 5% |
| Shell scripting (Bash) | 12% | 0% | 65% | 2% |
| Automation | 71% | 3% | 47% | 61% |
| CI/CD | 47% | 2% | 6% | 1% |
| Networking | 51% | 3% | 71% | 64% |
| Storage or file systems | 36% | 2% | 65% | 4% |
| Distributed systems | 37% | 2% | 24% | 0% |
| Kubernetes or containers | 2% | 1% | 71% | 2% |
| Job scheduler (Slurm, PBS, LSF) | 0% | 0% | 65% | 0% |
| HPC or MPI | 0% | 0% | 82% | 0% |
| GPU or accelerators | 3% | 1% | 65% | 0% |
| Monitoring or observability | 13% | 2% | 35% | 3% |
| Cloud (AWS, GCP, Azure) | 20% | 8% | 29% | 57% |
| Security (any mention) | 39% | 7% | 18% | 99% |
| Threat modeling, pen testing, vulnerabilities | 1% | 1% | not measured | 89% |
| Cryptography, authentication, identity | 5% | 2% | not measured | 61% |
| Incident response | 2% | 1% | not measured | 21% |
| Object-oriented design | 3% | 38% | not measured | 32% |
| Professional software development | 38% | 91% | not measured | 1% |
| Computer science degree or bachelor's | 41% | 97% | 100% | 81% |

- Language lists (Java, C++, Go) are mostly boilerplate such as "at least one modern language such as Python, Ruby, Golang, Java, C++", so I left them out of the table. Python stands out because SDE postings rarely name it.
- "Not measured" means I didn't recompute that topic for the narrowed HPC sample.

## Experience asked for

The largest "N+ years" figure in each posting's qualification text.

| | No years listed | Median |
| --- | ---: | ---: |
| SysDE | 41% | 2 years |
| SDE | 6% | 3 years |
| Security engineer | 26% | 3 years |
| HPC infrastructure (17 NVIDIA postings) | 0% | 8 years |

- The HPC sample ranges from 2 to 18 years and is mostly senior titles, so it is a later step, not a first job.
- About one in five SysDE postings asks for a US security clearance (Top Secret with SCI), which is a separate pool of roles.

## Reading the four roles

- **SysDE:** Linux, automation, networking, CI/CD, distributed systems and a scripting-friendly language like Python. It is the lowest bar of the four, with 41% listing no years.
- **SDE:** the odd one out. It mentions object-oriented design and professional software development far more, and almost none of the operations topics.
- **HPC and AI infrastructure:** SysDE's operations skills plus schedulers, containers, GPUs, MPI and storage. It asks for the most experience.
- **Security engineer:** a different branch. It mentions threat modeling, penetration testing and vulnerabilities (89%), cryptography and authentication (61%) and cloud (57%). It mentions Linux in only 5% of postings, which surprised me, and I'd read some security postings in full before relying on it.

## What they share and where they split

- **Shared by all four:** a programming language. A computer science degree or bachelor's is mentioned in all four too, but far less often for SysDE (41%) than for the others (81% to 100%).
- **Shared by three:** networking (SysDE, HPC and security) and automation (SysDE, HPC and security).
- **SysDE and HPC infrastructure overlap most:** Linux, scripting, storage and networking. HPC adds schedulers, containers, GPUs and MPI, and asks for much more experience.
- **SDE and security share design and programming depth,** with security adding the attacker's view.

## What this means for the courses

- **Trunk first:** a language (Python is the safest choice), Linux and the command line, networking basics, Git and writing. This serves at least three of the four.
- **Then choose a branch:**
  - SysDE: CI/CD, automation, distributed systems.
  - HPC infrastructure: schedulers, Kubernetes and containers, GPUs and storage, reached through SysDE experience.
  - SDE: object-oriented design and building larger services.
  - Security: threat modeling, vulnerabilities, cryptography and cloud security.
- **Kubernetes and Slurm are an HPC skill, not a SysDE one,** at least in Amazon's postings. Their weight in the course plan should follow that.
- **Security is a fork from the trunk,** not a later step after SysDE, because its postings barely mention the operations skills.

## Limits

- Two employers, and the HPC role comes only from NVIDIA with 17 postings.
- Qualification text only, not the full descriptions or interviews.
- The postings use different formats at Amazon and NVIDIA, so the columns aren't perfectly comparable.
- Keyword counts. A word appearing is not the same as a requirement.
- I widened a few keyword patterns when I added the other roles, so the SysDE and SDE figures can differ by a point or two from my earlier two-way comparison.
