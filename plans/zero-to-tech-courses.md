# Plan: from barely using a computer to working in tech

Status: **proposal for review.** Nothing in this plan has been built, recorded or tested with real learners.

## Goal

A series of courses, each with videos and a project, that takes a person who barely knows how to type and use a computer to someone who can work in the tech sector and prove it to an employer.

It builds on work already in this repo:

- the [core skills](../playlists/core-skills.md), each with a project and a claim, a way to verify it and a value
- the [path](../playlists/sysde-path.md) from Linux basics to HPC and AI infrastructure
- the [titles](../playlists/titles.md) and [company titles](../playlists/company-titles.md) showing what employers call the work

This plan adds what comes before those: the people who aren't ready for the first core skill yet.

## Who it is for

- An adult who can read English, can barely type, and has used a phone more than a computer.
- Someone changing careers who needs a route, not a degree, and has a few hours a week.
- Not for people who already use a computer daily. They start later (see Placement).

## Design principles

1. **Every course ends with evidence.** A stranger can check it. This is the same rule as the core skills, from the first course on.
2. **Short lessons with practice built in.** Ten minutes of video, then the learner does the thing before the next one. A person who can't type yet can't follow a talk and take notes.
3. **No jargon before it's explained,** and each new term is used straight away.
4. **Only free, open tools and a cheap or used computer.** The learner shouldn't need to buy anything beyond a basic laptop and an internet connection.
5. **Soft skills run through every course,** not in a separate course at the end: teaching yourself, plain English, staying professional, presenting.
6. **Employer data never appears,** in the videos or the learner's evidence.
7. **No promises of jobs or pay.** Evidence improves the odds, and the first rungs are scarce.

## The courses

The times are my estimates and have not been tested with real learners. Plan to change them after a pilot.

| # | Course | The learner can afterward | Evidence to show | Estimate |
| --- | --- | --- | --- | --- |
| 0 | Using a computer | Type without looking, use files and folders, keyboard shortcuts, a browser, email and accounts; avoid scams; keep a computer updated and backed up | A recorded checklist of tasks done unaided; a typing test result | 20 to 40 hours |
| 1 | How computers and the internet work | Explain what an operating system, a server, a network and the cloud are, in plain English | A one-page explanation written for a friend, checked by a stranger | 15 to 25 hours |
| 2 | Text and the command line | Work in a terminal, read and edit text files, find things, understand permissions and processes | The setup notes for a Linux machine that a stranger can follow | 40 to 60 hours |
| 3 | Scripting and Git | Write small scripts, use Git and GitHub, make a pull request | A public repo with a working tool, tests and a README | 60 to 100 hours |
| 4 | Networking and services | Explain and configure IP, DNS and TLS, run a small service and secure it | A network diagram plus the config that builds it | 40 to 60 hours |
| 5 | Troubleshooting, monitoring and writing | Find the cause of a failure, set up an alert, write a runbook | Five incident write-ups and a runbook a stranger can use | 60 to 80 hours |
| 6 | Automation and AI-assisted work | Make a setup repeatable, work with an AI agent under written rules, and check what it produces | A dotfiles repo and a one-command build, plus a record of the agent's mistakes you caught | 60 to 80 hours |
| 7 | Infrastructure and HPC | Run containers, a Kubernetes cluster and a Slurm cluster, and read why a job waits | A small cluster that recovers from a failure, with the logs | 100 to 150 hours |
| 8 | Getting hired | Build the evidence page, network through public work, interview and present | The capstone page and a recorded presentation | 40 to 60 hours |

These come to roughly 450 to 650 hours. At ten hours a week, that is about a year or more. That figure is only arithmetic on my estimates, so treat it as a guess to test.

### Course 0: Using a computer

- Typing is practiced a little every day, with a measured result, not left to chance. I haven't chosen a target speed. A common target for office work is somewhere around 40 words a minute, but I haven't checked a source, so test what employers need.
- Files and folders, saving and finding things, copy and paste, keyboard shortcuts, and using more than one window.
- Browsers, search, email, passwords, two-factor sign-in and spotting scams.
- Updates and backups, and what to do when something goes wrong.
- Learning how to learn: how to search for an answer, read an error message and ask a good question.

### Course 1: How computers and the internet work

- Parts of a computer, what an operating system does and what a program is.
- What a network is, what a server is, what "the cloud" means in practice, and how a web page reaches you.
- A plain-English explanation is the evidence, which also starts the English, reading and writing skill.

### Courses 2 to 6

These map directly to the [core skills](../playlists/core-skills.md): Linux and the command line, one language, Git, automation, networking, troubleshooting, monitoring, writing, reviewing AI output, configuring AI agents, and dotfiles. Course 2 splits "Linux and the command line" from the heavier scripting, so a beginner isn't asked to program in the same month they first open a terminal.

### Course 7: Infrastructure and HPC

- Containers, Kubernetes, a batch scheduler such as Slurm, infrastructure as code and CI/CD, and storage and GPU basics.
- This is the course that reaches the HPC and AI infrastructure titles. See the [Kubernetes installer plan](k8s-cluster-installer.md) for one lab that fits here.

### Course 8: Getting hired

- The evidence page, professional networking, interviews and presenting. See the networking and soft skills sections of the core skills.

## Where each stage leads

| After course | What a learner might apply for | Evidence from this repo |
| --- | --- | --- |
| 2 and 3 | Help desk or computer support | BLS lists computer support specialists with a median pay of $62,890 (May 2025). I haven't checked how many entry-level openings exist. |
| 5 and 6 | Junior operations or infrastructure roles, as a route toward SysDE | The [titles](../playlists/titles.md) list |
| 7 and 8 | SysDE, and then HPC or AI infrastructure engineer | NVIDIA and Amazon postings in [company titles](../playlists/company-titles.md) |

The early rungs are scarce, and most of those roles want experience, so the evidence is what stands in for it. Nothing here guarantees a job.

## Placement

A short check at the start places a learner so they skip what they know:

- Can you type a paragraph without looking at the keys? If not, start at course 0.
- Can you describe what a server is? If not, start at course 1.
- Can you move around a terminal and edit a file? If not, start at course 2.
- Can you write a short script and use Git? If not, start at course 3.

## How the courses are delivered

- **Free:** the videos, on YouTube, and every project in public repos. This is also how people find the courses.
- **Paid:** feedback and verification, such as a reviewer who checks a learner's evidence, and a cohort that moves together. Cohort courses complete more often than self-paced ones in Ruzuku's data (about 53 percent against 42 percent), which is one vendor's figure, so treat it as directional.
- **Not passive.** Videos can earn without much work once made, but the review and feedback that make the evidence believable take people's time. See the earlier course-income discussion for the fee math.

## Risks

- **A year or more is a long time.** Learners drop out. Course 0 and the first wins have to come quickly.
- **Evidence can be copied or faked.** The live explanation of their own work, on video or in an interview, is the check.
- **The demand figures behind this are directional.** I took them from recruiter and vendor blogs and a few job-site checks, not from rigorous data.
- **Videos age.** Tools change, so the infrastructure, AI agent and HPC courses need scheduled updates.
- **Outside work and intellectual property.** I need to check my employment agreement before selling anything. Everything is built from open tools and my own systems.

## Open questions

- Who is the first pilot group, and how many learners do I need before trusting the time estimates?
- What hardware does a learner need, and can everything run on a cheap used laptop or in WSL2?
- Do I need captions and translations from the start? English is the working language of the material, but not every learner's first language.
- How is the evidence reviewed when many people submit it, and who does the reviewing?
- Which courses are free forever, and which have a paid tier?
- Should security and software development tracks follow the operations path, or stay out of scope?
