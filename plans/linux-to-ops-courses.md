# Plan: from computer user to Linux operations engineer

Status: **proposal for review.** Nothing in this plan has been built, recorded or tested with real learners.

## Goal

A set of video series groups, each with videos and a project, that takes someone who already uses a computer well but doesn't know Linux, and builds them into someone who can do the job I do: systems development engineering for HPC and AI infrastructure. At the end they can prove it to an employer with evidence a stranger can check.

It builds on work already in this repo:

- the [core skills](../playlists/core-skills.md), each with a project, a claim, a way to verify it and a value
- the [path](../playlists/sysde-path.md) from Linux basics to HPC and AI infrastructure
- the [titles](../playlists/titles.md) and [company titles](../playlists/company-titles.md) showing what employers call the work

## Who it is for

- Someone who uses a computer every day: files, a browser, installing apps, probably on Windows or macOS.
- Someone who has never used Linux or a terminal, or tried and gave up.
- Someone who wants the job I do, or a close one: SysDE, SRE-style work, or HPC and AI infrastructure.
- Likely starting points: help desk or computer support staff, developers who never learned operations, students, and career changers who already have computer skills.
- **Not for people who can't yet type or use a computer.** There are many free and cheap courses for that, and I'm not going to make another.

## Why start at Linux

- Beginner computer courses are already common and cheap. A quick search found many Udemy courses for computer basics, help desk and beginner Linux, some selling for about $10. I read only their descriptions, so I can't say how good they are.
- Linux is the first thing in my path that most computer users haven't done, and everything after depends on it.
- What I add is the destination: Linux as the first step on a specific job path, with evidence at the end of each group, taught with AI agents as the tutor and as the thing to supervise. That is Agentic Terminal Velocity, with the field guide as its reference.

## What I can offer that I haven't seen elsewhere

These are guesses from a quick search, not facts. Check each one before building the groups:

1. **Evidence a stranger can verify at the end of each group.** I didn't see any course description promise this.
2. **A path that ends at HPC and AI infrastructure,** including a batch scheduler such as Slurm. I didn't see this in the beginner courses I read.
3. **Feedback on the evidence,** from a person, not only videos.
4. **Learning to work with an AI agent under written rules,** not only learning to use one.

## Design principles

1. **Every group ends with evidence.** A stranger can check it. This is the same rule as the core skills.
2. **Short lessons with practice built in.** Ten minutes of video, then the learner does the thing before the next one.
3. **No jargon before it's explained,** and each new term is used straight away.
4. **Only free, open tools and a cheap or used computer.** The learner shouldn't need to buy anything beyond a basic laptop and an internet connection.
5. **Soft skills run through every group,** not in a separate group at the end: teaching yourself, plain English, staying professional, presenting.
6. **Employer data never appears,** in the videos or the learner's evidence.
7. **No promises of jobs or pay.** Evidence improves the odds, and the first rungs are scarce.

## The video series groups

The times are my estimates and have not been tested with real learners. Plan to change them after a pilot.

| # | Video series group | The learner can afterward | Evidence to show | Estimate |
| --- | --- | --- | --- | --- |
| 1 | Terminal, Git and safe agent use (Agentic Terminal Velocity, with the Linux Command Line Field Guide) | Work in a terminal, make and edit files, save work in Git and GitHub, read what an AI agent's command pipeline will do before approving it, and follow written rules for working with an agent | A public repo of setup notes for a Linux machine that a stranger can follow, with a commit history, plus explanations of pipelines an agent proposed | 30 to 50 hours |
| 2 | Text tools, bash and Python | Filter and reshape text with `grep`, `sed`, `awk` and `jq`, write bash scripts, write small Python programs, and share them through Git | A public repo with a bash tool and a Python tool, each with tests and a README | 60 to 100 hours |
| 3 | Home lab, machines and containers | Set up a Linux machine or virtual machine, manage users, permissions, processes, disks and packages, log in over SSH, and run a container | A lab notebook and a script that rebuilds a virtual machine | 50 to 80 hours |
| 4 | Networking, services and security basics | Explain and configure IP, DNS and TLS, run a small service and secure it with keys, a firewall and least privilege | A network diagram plus the config that builds it | 50 to 70 hours |
| 5 | Troubleshooting, monitoring and writing | Find the cause of a failure, set up an alert, write a runbook | Five incident write-ups and a runbook a stranger can use | 60 to 80 hours |
| 6 | Automated builds and agent configuration | Build and configure machines from code (cloud-init or Kickstart, OpenTofu, Ansible), run a basic CI/CD pipeline, keep dotfiles, and work with an AI agent under written rules and check what it produces | A dotfiles repo and a one-command build of a machine, plus a record of the agent's mistakes you caught | 80 to 120 hours |
| 7 | Go programming and reading | Write small Go programs, read other people's Go code (including the tools in the next group), and write Go templates, which Helm and `kubectl` output use | A small Go command-line tool with tests, a template you wrote, and a written read-through of a small open-source Go program | 40 to 60 hours |
| 8 | Infrastructure and HPC | Run Kubernetes clusters with a private registry, a Slurm cluster, and the GPU and storage basics under them, and read why a job waits | A small cluster that recovers from a failure, with the logs | 100 to 150 hours |
| 9 | Getting hired | Build the evidence page, network through public work, interview and present | The capstone page and a recorded presentation | 40 to 60 hours |

These come to roughly 510 to 770 hours. At ten hours a week, that is about twelve to eighteen months. That figure is only arithmetic on my estimates, so treat it as a guess to test. The estimates for groups 1, 3, 4, 6 and 7 are new guesses made after topics moved between groups, and none of them have been tested.

### Group 1: terminal, Git and safe agent use

Group 1 is two things I'm already building, used together:

- **[Agentic Terminal Velocity](https://github.com/rwxrob/agentic-terminal-velocity)** (the "Boost" series): AI agents teach the Linux command line. It takes apart the pipelines agents actually run, one stage at a time. Each entry says what the whole pipeline does, what every stage does, what flows between stages, whether it changes anything and what to check before you approve it.
- **[Linux Command Line Field Guide](https://github.com/rwxrob/linux-command-line-field-guide):** the command reference and cheat sheet that the series points to for every command. It's written for any reader, in order, and built live on stream. Its contents list 15 commands so far, from `type`, `man` and `help` through `cat`, `echo`, `xargs`, `cd`, `ls` and `bash`.

Why this works as group 1:

- A learner starts with the habit that matters most for the job: reading what a command will do before running it, whether they or an agent wrote it.
- It teaches the Linux terminal and how to supervise an agent at the same time. That covers the fourth item in the list of things I may add.
- The field guide stays useful after the series, as a lookup.
- It also teaches Git and GitHub right after editing (field guide part 3), so the evidence for this group is a public repo from the start, and the first rules for working with an agent safely come with it: keep secrets out of prompts, read the diff, and ask first.

Where it stands, as I read the repos: Agentic Terminal Velocity says it's being built from scratch, with its previous site, PDF and EPUB removed, and the field guide covers only the first commands. So group 1 isn't ready, and the first work is to finish enough of both for a learner to complete it.

### Where the field guide's parts land

The field guide's [learning order](https://github.com/rwxrob/linux-command-line-field-guide/blob/main/learning-order.md) has 13 numbered parts plus part 0, shell navigation and help. Here is where each one is taught. The order is still a planning list, so it may change.

| Group | Field guide parts |
| --- | --- |
| 1 | 0 shell navigation and help, 1 files and text streams, 2 editing files, 3 saving work on GitHub |
| 2 | 4 text stream manipulation, 5 bytes and encodings, 6 shell habits, 13 shell scripts |
| 3 | 7 who can do what, 8 running programs, 9 disks, sizes and links, 11 archives and packages, and from part 12 `ssh`, `rsync` and `tmux` |
| 4 | From part 12: `ping`, `ip` and `curl` |
| 5 | 10 file forensics (`stat`, `lsof`, `strace` and the rest), used for troubleshooting |

### Groups 2 to 6

These map to the [core skills](../playlists/core-skills.md), in the order that each one needs the one before it.

- **Group 2, text tools, bash and Python.** Filter text first, then write bash scripts for the chores, and Python for anything bigger. See the languages section below.
- **Group 3, home lab, machines and containers.** The lab starts on the machine the learner has (WSL2 preferred, or a Mac), then adds Incus/KVM virtual machines and Podman containers. It matches the Home Lab box on the [series map](../diagrams/series-map.svg) and the [garage lab plan](garage-linux-hardware-lab.md). SSH comes here because every later machine is reached over it.
- **Group 4, networking, services and security basics.** Run a small service in a container or a virtual machine, then secure it: SSH keys, a firewall and least privilege. This is also where the learner first needs DNS and TLS.
- **Group 5, troubleshooting, monitoring and writing.** Logs, `lsof` and `strace`, an alert on something real, and a runbook another person can follow.
- **Group 6, automated builds and agent configuration.** OpenTofu creates the machines, cloud-init (Ubuntu) or Kickstart (Red Hat) sets them up, and Ansible configures them. Add a basic CI/CD pipeline, dotfiles, and AI agent configuration under written rules. It matches the Automation box on the series map.

### Group 7: Go programming and reading

- A group of its own, placed just before Kubernetes, because most of the tools in the next group are written in Go and a learner will need to read them when something breaks.
- **Programming:** the language basics, packages, errors, tests, and a small command-line tool.
- **Reading:** other people's Go, such as a small open-source tool, and the source of the Go-based tools that come next, read to find out why something behaves as it does.
- **Go templates:** Helm charts are Go templates, and `kubectl` can print its output through one. Writing one comes here so the next group can use them.
- It isn't known yet how much of this group's time goes to programming and how much to reading. The estimate is a guess.

### Group 8: infrastructure and HPC

- Containers at scale, Kubernetes, a batch scheduler such as Slurm, and storage and GPU basics. Kubernetes runs as three clusters (management, test and prod), with a private Harbor registry scanned by Trivy. Only the management cluster pulls from the internet.
- This is the group that reaches the HPC and AI infrastructure titles. See the [Kubernetes installer plan](k8s-cluster-installer.md) for one lab that fits here.
- Slurm is a skill I'm still building myself, so I'll make this group as I learn it and say so.

### Group 9: getting hired

- The evidence page, professional networking, interviews and presenting. See the networking and soft skills sections of the core skills.

## Languages: bash, Python and Go

The series teaches three languages, in this order: bash and Python first, and Go in its own group just before Kubernetes.

- **bash** is the shell that everything in the terminal runs in (field guide part 13), and the glue for commands, builds and pipelines. Taught in group 2.
- **Python** is for real tools, automation and the GPU code in the capstone. All 18 NVIDIA infrastructure postings I read name Python, and the sample role is Python services and production APIs. Taught in group 2.
- **Go** is taught to write and to read, in group 7, along with Go templates. Most Kubernetes-era tools are written in it, and Helm uses its templates.
- **The capstone can be ML-related or not.** If it is, it's in Python, with the GPU layer. If it isn't, it can be in Python or Go, the learner's choice. That settles the earlier question of Python or Go for it. See the capstone plan, `plans/capstone-automation-platform.md`.
- Read other people's code in every one of these, not only write your own.

## Where each stage leads

| After group | What a learner might apply for | Evidence from this repo |
| --- | --- | --- |
| 1 to 3 | Help desk, computer support or a junior Linux systems administrator role | BLS lists computer support specialists with a median pay of $62,890 (May 2025). I haven't checked how many entry-level openings exist, or how many junior Linux administrator roles. |
| 5 and 6 | Junior operations or infrastructure roles, as a route toward SysDE | The [titles](../playlists/titles.md) list |
| 8 and 9 | SysDE, and then HPC or AI infrastructure engineer | NVIDIA and Amazon postings in [company titles](../playlists/company-titles.md) |

The early rungs are scarce, and most of those roles want experience, so the evidence is what stands in for it. Nothing here guarantees a job.

## Placement

A short check at the start places a learner so they skip what they know:

- Can you move around a terminal, edit a file and save your work in Git? If not, start at group 1.
- Can you filter text with `grep` and `sed` and write a short bash and Python script? If not, start at group 2.
- Can you set up a Linux virtual machine, log in over SSH and run a container? If not, start at group 3.
- Can you explain DNS and secure a small service? If not, start at group 4.
- Can you diagnose a failure and write a runbook? If not, start at group 5.
- Can you rebuild a machine from code with OpenTofu, cloud-init and Ansible? If not, start at group 6.
- Can you write a small Go program, read someone else's, and write a Go template? If not, start at group 7.
- Can you run a Kubernetes cluster and explain why a Slurm job waits? If not, start at group 8.

Anyone who can't yet use a computer comfortably should finish a free or cheap computer basics course first. I'd link to one I've checked once I've looked at the options.

## How the video series groups are delivered

- **Free:** the videos, on YouTube, and every project in public repos. This is also how people find the groups.
- **Paid:** feedback and verification, such as a reviewer who checks a learner's evidence, and a cohort that moves together. Cohort courses complete more often than self-paced ones in Ruzuku's data (about 53 percent against 42 percent), which is one vendor's figure, so treat it as directional.
- **Not passive.** Videos can earn without much work once made, but the review and feedback that make the evidence believable take people's time. Udemy often discounts courses to $10 to $15 and pays instructors about 37 percent of sales it finds, so a video-only course there is a poor fit.

## Risks

- **A year is a long time.** Learners drop out. Group 1 and the first wins have to come quickly.
- **Existing Linux courses are cheap.** I have to be clear about what I add, and check the gaps listed above before building.
- **Evidence can be copied or faked.** The live explanation of their own work, on video or in an interview, is the check.
- **The demand figures behind this are directional.** I took them from recruiter and vendor blogs and a few job-site checks, not from rigorous data.
- **Videos age.** Tools change, so the AI agent, infrastructure and HPC groups need scheduled updates.
- **Outside work and intellectual property.** I need to check my employment agreement before selling anything. Everything is built from open tools and my own systems.

## Open questions

- Who is the first pilot group, and how many learners do I need before trusting the time estimates?
- Which of the four things I think I add are really missing from existing courses?
- What hardware does a learner need, and can everything run on a cheap used laptop or in WSL2?
- Do I need captions and translations from the start? English is the working language of the material, but not every learner's first language.
- How is the evidence reviewed when many people submit it, and who does the reviewing?
- Which groups are free forever, and which have a paid tier?
- The two group 1 repos use different licenses (Agentic Terminal Velocity's prose is non-commercial and no-derivatives, and the field guide is attribution and share-alike). How does that fit with a paid tier that sells feedback and evidence review, not the material itself?
- Should security and software development tracks follow the operations path, or stay out of scope?
- Do field guide parts 5 (bytes and encodings) and 10 (file forensics) stay in groups 2 and 5, or become optional?
- Is group 1 still too big? It covers parts 0 to 3 (about 20 steps), plus the first rules for working safely with an agent.
- Do the hours for group 6 (80 to 120) hold once Ansible, OpenTofu, cloud-init, Kickstart and CI/CD are all in it, or does it split?
- The capstone can be ML-related (Python) or not (Python or Go). Does a learner who picks the non-ML version get help from the same videos, or does it need its own walkthrough?
- How much of group 7 is writing Go and how much is reading it? Is 40 to 60 hours enough for both?
