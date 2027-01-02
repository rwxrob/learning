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
| 1 | Agentic Terminal Velocity, with the Linux Command Line Field Guide | Work in a terminal, read and edit text files, find things, understand permissions, processes and packages, and read what an AI agent's command pipeline will do before approving it | The setup notes for a Linux machine that a stranger can follow, plus explanations of pipelines an agent proposed | 40 to 60 hours |
| 2 | Scripting and Git | Write small scripts, use Git and GitHub, make a pull request | A public repo with a working tool, tests and a README | 60 to 100 hours |
| 3 | Networking and services | Explain and configure IP, DNS and TLS, run a small service and secure it | A network diagram plus the config that builds it | 40 to 60 hours |
| 4 | Troubleshooting, monitoring and writing | Find the cause of a failure, set up an alert, write a runbook | Five incident write-ups and a runbook a stranger can use | 60 to 80 hours |
| 5 | Automation and AI-assisted work | Make a setup repeatable, work with an AI agent under written rules, and check what it produces | A dotfiles repo and a one-command build, plus a record of the agent's mistakes you caught | 60 to 80 hours |
| 6 | Infrastructure and HPC | Run containers, a Kubernetes cluster and a Slurm cluster, and read why a job waits | A small cluster that recovers from a failure, with the logs | 100 to 150 hours |
| 7 | Getting hired | Build the evidence page, network through public work, interview and present | The capstone page and a recorded presentation | 40 to 60 hours |

These come to roughly 400 to 590 hours. At ten hours a week, that is about ten to fourteen months. That figure is only arithmetic on my estimates, so treat it as a guess to test.

### Group 1: Agentic Terminal Velocity and the field guide

Group 1 is two things I'm already building, used together:

- **[Agentic Terminal Velocity](https://github.com/rwxrob/agentic-terminal-velocity)** (the "Boost" series): AI agents teach the Linux command line. It takes apart the pipelines agents actually run, one stage at a time. Each entry says what the whole pipeline does, what every stage does, what flows between stages, whether it changes anything and what to check before you approve it.
- **[Linux Command Line Field Guide](https://github.com/rwxrob/linux-command-line-field-guide):** the command reference and cheat sheet that the series points to for every command. It's written for any reader, in order, and built live on stream. Its contents list 15 commands so far, from `type`, `man` and `help` through `cat`, `echo`, `xargs`, `cd`, `ls` and `bash`.

Why this works as group 1:

- A learner starts with the habit that matters most for the job: reading what a command will do before running it, whether they or an agent wrote it.
- It teaches the Linux terminal and how to supervise an agent at the same time. That covers the fourth item in the list of things I may add.
- The field guide stays useful after the series, as a lookup.

Where it stands, as I read the repos: Agentic Terminal Velocity says it's being built from scratch, with its previous site, PDF and EPUB removed, and the field guide covers only the first commands. So group 1 isn't ready, and the first work is to finish enough of both for a learner to complete it.

### Groups 2 to 5

These map directly to the [core skills](../playlists/core-skills.md): one language, Git, automation, networking, troubleshooting, monitoring, writing, reviewing AI output, configuring AI agents, and dotfiles. Group 1 comes first, so a learner isn't asked to program in the same month they first open a terminal.

### Group 6: infrastructure and HPC

- Containers, Kubernetes, a batch scheduler such as Slurm, infrastructure as code and CI/CD, and storage and GPU basics.
- This is the group that reaches the HPC and AI infrastructure titles. See the [Kubernetes installer plan](k8s-cluster-installer.md) for one lab that fits here.
- Slurm is a skill I'm still building myself, so I'll make this group as I learn it and say so.

### Group 7: getting hired

- The evidence page, professional networking, interviews and presenting. See the networking and soft skills sections of the core skills.

## Where each stage leads

| After group | What a learner might apply for | Evidence from this repo |
| --- | --- | --- |
| 1 and 2 | Help desk or computer support | BLS lists computer support specialists with a median pay of $62,890 (May 2025). I haven't checked how many entry-level openings exist. |
| 4 and 5 | Junior operations or infrastructure roles, as a route toward SysDE | The [titles](../playlists/titles.md) list |
| 6 and 7 | SysDE, and then HPC or AI infrastructure engineer | NVIDIA and Amazon postings in [company titles](../playlists/company-titles.md) |

The early rungs are scarce, and most of those roles want experience, so the evidence is what stands in for it. Nothing here guarantees a job.

## Placement

A short check at the start places a learner so they skip what they know:

- Can you move around a terminal and edit a file? If not, start at group 1.
- Can you write a short script and use Git? If not, start at group 2.
- Can you explain DNS and secure a small service? If not, start at group 3.
- Can you diagnose a failure and write a runbook? If not, start at group 4.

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
