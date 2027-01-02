# Core skills

The skills every engineer on the [titles list](titles.md) should learn, each paired with a project for the video series. See the [path](sysde-path.md).

> This is built from a few postings and my own judgment, not a survey. Check it against postings for your target title. Open an [issue](https://github.com/rwxrob/learning/issues) if I've got something wrong. Projects use open tools only and nothing from any employer.

## The goal: evidence an employer can verify

The early rungs of the career ladder are scarce, so the end result of the series is unique evidence that the person can be trusted to make money and add value for a company, and that any company can verify.

Evidence has to be:

- **Unique to the person.** Their own system, problem and write-ups, not a copy of mine. Identical output proves nothing about any one person.
- **Verifiable by a stranger.** Public repos with signed commits so authorship is checkable, a system the employer can run or inspect, reproducible builds, and merged work in projects the viewer doesn't control.
- **Tied to value.** An outcome a business cares about, with a number: time saved, errors prevented, cost reduced, uptime kept, faster recovery. "I built a cluster" is weaker than "this cluster recovers a failed node in two minutes, and here is the incident log showing it."
- **Evidence of trust, not only skill.** Honest incident write-ups, documented mistakes and runbooks someone else can follow show judgment and accountability.

Each project below ends with three lines:

- **Claim:** what the evidence says the person can do.
- **Verify:** how a stranger checks it without taking their word for it.
- **Value:** the business problem it addresses and the number to measure.

## Limits to state plainly in the series

- Evidence improves the odds. It does not guarantee a job, and the series must not promise one.
- Evidence can be faked: copied repos, or AI-written work the person doesn't understand. The live check is explaining their own work on video or in an interview, and the [reviewing AI output](#reviewing-ai-output) skill.
- Employer data stays out of everything. Evidence comes from open tools and the viewer's own systems.

## How the series works

- Each skill is one part of the series, made of several videos, with one project that runs through it.
- Parts build on each other. By the end a viewer has a small running system they built, automated, monitored and wrote up.
- Each part ends with the thing to show: a repo, a dashboard, a runbook or a written incident.

## Core skills for every title

### Linux and the command line

- **Learn:** files, permissions, processes, packages, `systemd`, logs, `grep`, `sed`, `awk`.
- **Project:** set up a Linux machine or VM from scratch and document every step so someone else can repeat it.
- **Show:** the setup notes in a repo.
- **Claim:** I can bring up and secure a Linux machine, and explain each choice.
- **Verify:** a stranger follows the notes on a fresh VM and gets the same result.
- **Value:** hours to a working machine, and the number of steps that need judgment.

### Three languages, used well

- **Learn:** bash and Python first. Bash first, because it is the shell you already use, then Python for anything bigger. Then Go, to write and to read, with Go templates for Helm, as a group of its own just before Kubernetes. Read other people's code in all three, not only write your own.
- **Project:** a command-line tool in bash and another in Python, each solving a real chore, with tests. Later, a small Go command-line tool with tests.
- **Show:** a repo with a README, tests and a release.
- **Claim:** I can write, test and ship working software that other people can use.
- **Verify:** the tests run and pass from a clean checkout, and the release installs.
- **Value:** the chore's time saved per run, multiplied by how often it runs.

### Automation

- **Learn:** if you do something twice by hand, script it. Idempotent scripts, then a configuration tool such as Ansible.
- **Project:** turn the Linux setup project into a script that builds the same machine with no hand steps.
- **Show:** one command that goes from a blank machine to a working one.
- **Claim:** I can make a result repeatable, so it doesn't depend on my memory.
- **Verify:** run the command twice on a blank machine. The second run changes nothing.
- **Value:** build time before and after, and the errors that can no longer happen.

### Git and code review

- **Learn:** branches, signed commits, pull requests, reading a diff, writing a good description.
- **Project:** review an open-source change, then make a small contribution of your own.
- **Show:** a merged or reviewed pull request.
- **Claim:** I can work in a team's process and my changes are accepted by people who don't know me.
- **Verify:** the pull request is public, under the maintainers' name, with signed commits.
- **Value:** a maintainer chose to merge it. Note what problem it fixed.

### Networking

- **Learn:** IP, DNS, routing, TLS, firewalls, SSH.
- **Project:** put two machines on a network you design, serve a small service over TLS and restrict it with a firewall.
- **Show:** a network diagram and the config that builds it.
- **Claim:** I can design a small network and secure the path to a service.
- **Verify:** a scan from outside shows only the intended ports and a valid certificate.
- **Value:** the attack surface removed, shown as ports closed.

### Troubleshooting

- **Learn:** form a hypothesis, test it, narrow the cause, write down what you found.
- **Project:** break your own system on purpose in five ways and diagnose each one cold, without looking at what you changed.
- **Show:** five short incident writeups.
- **Claim:** I can find the cause of a failure I didn't create, and say how I found it.
- **Verify:** someone else breaks the system in a way I haven't seen, on camera or in an interview, and I diagnose it.
- **Value:** time to diagnose, recorded for each incident.

### Monitoring and observability

- **Learn:** metrics, logs, alerts, and service-level objectives. Prometheus and Grafana are open and widely used.
- **Project:** monitor the system from the earlier projects and set one alert that fires before a user would notice.
- **Show:** a dashboard and an alert rule, plus a note on why you chose its threshold.
- **Claim:** I can see a problem coming and tell the right person.
- **Verify:** trigger the fault. The alert fires, and the record shows when.
- **Value:** minutes of warning before impact.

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
- **Claim:** I can make my work operable by other people.
- **Verify:** a stranger follows the runbook and recovers the system, with no help from me.
- **Value:** time for a new person to operate the system without the author.

### Reviewing AI output

- **Learn:** read what a model produced, test it, and say why it is right or wrong.
- **Project:** have a model write a script or config for an earlier project, then find and fix what is wrong with it.
- **Show:** the original output, your corrections and what each correction caught.
- **Claim:** I can use AI to move faster and still be accountable for what ships.
- **Verify:** the record shows the model's mistakes and how I found each one.
- **Value:** defects caught before they reached the running system.

### Configuring AI agents

- **Learn:** the files that shape what an agent can see, do and ask you about, and how they combine. An instructions file such as `AGENTS.md`, custom agents, commands, skills, permission rules, MCP servers and plugins. Use an open agent such as OpenCode to learn on, and read the official documentation for the version you run, because this changes fast. Several of these ideas carry across tools: `AGENTS.md`, skills and MCP are read by more than one agent, so what you learn transfers.
- **Project:** write the agent setup for one of your earlier projects. Include an instructions file, a custom agent with narrow permissions that asks before anything changes or deletes, one command and one skill. Run it on a real task, then try to break its rules and fix what you find.
- **Show:** the setup in a repo, a one-page note saying what each file controls, and a log of a test where a rule asked about or blocked something.
- **Claim:** I can control what an AI agent can see, do and ask me about, and explain why each setting is there.
- **Verify:** a stranger gives the agent a task that should hit a rule, such as deleting files. The agent asks or refuses as configured, and I explain each setting without notes.
- **Value:** actions that need approval compared with actions that run on their own, and mistakes caught before they ran.
- **Note:** I added this from my own judgment, not from a survey of postings. Check it against postings for your target title.

### Dotfiles and an agentic terminal

A dotfiles repo is a version-controlled home for your shell, editor, Git and tool settings, plus the scripts that put them in place on any machine. It is the one project that shows nearly every other skill at once, and it shows how you work every day.

- **Learn:** the shell and its startup files, a terminal multiplexer such as `tmux`, an editor, Git configuration with signed commits, small scripts that install tools, and how to run an AI agent in the terminal under rules you wrote. Fluent means you drive these without looking things up, and you read every command the agent runs.
- **Project:** build your own dotfiles repo:
  - one directory per tool, with plain, visible file names and a `setup` script that links each one into place
  - a top-level `./setup` that is safe to run twice and reports what failed without stopping the rest
  - install scripts for a fresh machine, written for the systems you use
  - settings that belong to one machine, and anything secret, kept out of the repo
  - the agent's instructions file, permission rules, custom agents, commands and skills kept in the repo and linked into place by `setup`
  - a `check` script that runs the repo's lint and tests, and signed commits on a branch with a pull request
  - a README that explains where things live and why
- **Show:** the public repo, plus a recording of a blank machine or VM going from nothing to your working environment with one command, and a short session where the agent does real work inside your rules.
- **Claim:** I can make any machine productive with one command, and I use an agent in the terminal under rules I wrote, while reading and understanding every command it runs.
- **Verify:**
  - a stranger runs `./setup` on a fresh VM and gets a working environment, and a second run changes nothing
  - a secret scan of the whole Git history finds nothing
  - the commits are signed, so authorship is checkable
  - the stranger asks the agent for something your instructions forbid, such as committing to `main`, and it refuses or asks first
  - I explain any file in the repo without notes
- **Value:** minutes from blank machine to productive, the number of manual steps left, and the mistakes the agent's rules stopped before they ran.
- **Make it your own:** the repo is meant to be yours, not a copy. Readers can study my [dot repo](https://github.com/rwxrob/dot) for one example of the structure, but a copied repo proves nothing, because the evidence has to be unique to the person. Build your own, and be able to explain every choice.
- **Cautions:** never commit keys, tokens or passwords, and never put an employer's data or settings in a public repo. Any step that touches keys or an online account happens only after you've read it and said yes at a terminal.

## Soft skills for every title

These are core too. An employer verifies them the same way as the technical skills: by watching, reading and asking people who worked with the person. Each one links to the capstone, where the evidence gets explained live.

### Autodidactic

- **Learn:** teaching yourself. Set a goal, pick sources, practice, test yourself, and write down what you learned. Score yourself honestly on the skill stack scale in the [README](../README.md#skill-stack).
- **Project:** pick a skill you don't have, learn it in 30 days and keep a public log of what you read, tried, got wrong and fixed.
- **Show:** the learning log with a before and after score.
- **Claim:** I can learn what the job demands without a teacher.
- **Verify:** a stranger picks a topic from the log and asks questions, or hands over a tool I haven't seen and watches how I learn it.
- **Value:** time from zero to productive on a new tool.

### Knowing oneself

- **Learn:** your strengths and gaps, what energizes you and what burns you out, what you value and what you won't do. The "unfun and fun" skill pair in the README is one example of using this.
- **Project:** write a personal operating manual: where I'm reliable, where I'm not, how I work best, what I need from a team, and what rules a job out.
- **Show:** a one-page manual. Publish only what you're comfortable with an employer reading. Private details stay private.
- **Claim:** I know where I'm reliable and where I'm not, and I say so.
- **Verify:** people who worked with me say it matches, and my record agrees with what I wrote.
- **Value:** better estimates and fewer mismatched jobs.

### English, reading and writing

- **Learn:** plain, clear English, the vocabulary of technical work, and how to read documentation, man pages and source code. The documentation, postings and tools in this series are in English. This is for everyone, not only people learning English as a second language. For technical documents such as runbooks, see [Writing](#writing).
- **Project:** read a man page or a project's documentation and write a one-page summary a newcomer could act on. Then rewrite an unclear explanation of your own in plain English.
- **Show:** the summary and the before and after of the rewrite.
- **Claim:** I can learn from written English and communicate in it clearly.
- **Verify:** a stranger acts on the summary with no help from me, and a reader marks which sentences were unclear.
- **Value:** fewer clarifying questions and fewer mistakes from misread instructions.

### Video conferencing

- **Learn:** audio before video, a stable connection, lighting and background, screen sharing, using chat, joining on time, recovering when something fails, and recording.
- **Project:** run a 30-minute mock meeting with a stranger, share your screen, explain your system and recover from a failure that someone else causes on purpose, such as a dropped screen share.
- **Show:** the recording.
- **Claim:** I can work with a remote team on video without wasting their time.
- **Verify:** an observer checks audio and video quality and watches how I recover from the failure.
- **Value:** meeting minutes not lost to setup problems.

### Presenting

- **Learn:** knowing your audience, structuring a talk, demonstrating instead of describing, keeping to time and taking questions.
- **Project:** a 10-minute presentation of your system, then 10 minutes of questions from people who haven't seen it.
- **Show:** the recording.
- **Claim:** I can explain my work to technical and non-technical people.
- **Verify:** I answer unscripted questions on camera, and the audience can repeat back what the system does.
- **Value:** decisions made from my explanation, or an audience that can use what I built.

### Staying professional

- **Learn:** reliability, answering messages, being honest about mistakes, keeping confidences, respecting others, disagreeing without drama, and keeping a clean public record online.
- **Project:** write down your own standards and test them with three scenarios: you broke something in production, you disagree with a decision, and you received unfair feedback. Then review your public profiles with an employer's eyes.
- **Show:** the standards and your written answers to the scenarios. Make no private details public.
- **Claim:** I can be trusted with access and responsibility.
- **Verify:** references, and a record that shows follow-through: pull requests answered, issues closed, commitments kept.
- **Value:** trust is what an employer pays to extend. Access follows it.
- **Rule for the series:** never use an employer's data, code or names in public work.

### Professional networking

The aim is to get in through people instead of cold applications. Referrals are a small share of applications but a much larger share of hires. Ashby's data (about 250,000 hires) puts referrals at roughly 1% of applications and 18% of hires, and Gem reports they convert at about 11 times the rate of inbound applications. These are vendor datasets and definitions vary, so treat them as directional. In-person meetups are smaller and more local than they were, so the plan below works mostly through public work and direct contact, with events as an extra.

- **Learn:** the sequence below, and how to write a short, specific message to one person.

- **The sequence:**
  1. Pick about 10 people or teams who do the work you want, not 100 postings. Use their public work, such as repos, talks, mailing lists and docs.
  2. Become useful to them in public first: fix a bug, improve documentation, answer a question or write up a problem you solved.
  3. Write one direct message per person with a specific reason. Reference something they did and something you did.
  4. Ask for advice, not a job: a 20-minute conversation about how their team works and what to learn next.
  5. Show the evidence page after they've seen your work, so they can vouch for you with something checkable.
  6. Follow up, say what you did with their advice and keep in touch. Referrals often come months later.
  7. When a role opens, ask plainly: "I'd like to apply to X. Would you be willing to refer me, or point me to the hiring manager?"

- **Where to be useful, by role** (from my general knowledge, not checked here; confirm each community is active before you rely on it):

  | Role                             | Where to be useful in public                                                                                                          | Who to meet there                                                                |
  | -------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- |
  | SysDE                            | Linux distribution projects (Debian, Ubuntu, Fedora), Ansible, Prometheus and Grafana, open-source tools big employers publish         | Maintainers and contributors. Ask what they run and what breaks.                 |
  | SRE                              | Prometheus, Grafana, and the SRE community around SREcon                                                                              | Speakers and authors of incident write-ups. Respond to a post-mortem with a question. |
  | HPC / AI infrastructure engineer | Slurm (mailing list, bug tracker, user group meeting), Kubernetes batch and scheduling projects, HPC conferences such as ISC and SC    | Cluster admins at universities and national labs. Research computing groups are often open about their setups. |
  | Network engineer                 | NANOG, the IETF, RIPE meetings, local network operator groups                                                                         | Operators who post configs and outage reviews.                                   |
  | SDE and senior software engineer | The open-source projects a target company uses or publishes, including issue trackers and design discussions                          | The engineers who review pull requests. A reviewed contribution is an introduction. |

- **Moves that work for every role:**
  - Fix documentation first. It's low-risk and maintainers notice it.
  - Report bugs well, with a minimal reproduction.
  - Join one small community and be useful for a few months before asking for anything.
  - Give a short talk, virtual or in person, about something you built.
  - Attend one conference a year on purpose: pick a talk, then thank the speaker with a specific question.

- **Project:** build a small network of real working relationships in 90 days: contribute to one project, join two communities, have six conversations and follow up on each.

- **Show:** the contributions, the threads where you helped, and a log of your conversations with anything private removed.

- **Claim:** people outside my circle know my work and will say so.

- **Verify:** merged contributions under a maintainer's name, public threads where I helped, and references willing to be named.

- **Value:** introductions, referrals and interviews that came from the work, counted honestly.

- **Cautions:**
  - Never ask anyone to share their employer's confidential information.
  - Don't send identical mass messages. Fewer, more specific contacts work better.
  - Be honest about your level. Overstating gets found out in a screen.
  - This improves the odds. It does not promise a job.

## Add these for infrastructure and HPC titles

### Containers and Kubernetes

- **Project:** build a cluster, deploy an app to it from Git and recover it after you delete a node.
- **Claim:** I can run an application on Kubernetes and recover it from a failure.
- **Verify:** delete a node while watching. The application comes back, and the log shows it.
- **Value:** recovery time, in minutes.

### A batch scheduler

- **Project:** stand up a small Slurm cluster on VMs, submit jobs, set limits and read why a job is pending. Compare PBS and LSF ideas afterward.
- **Claim:** I can run a shared compute cluster fairly and explain where jobs wait.
- **Verify:** submit competing jobs. The accounting output shows the limits working.
- **Value:** utilization of the nodes and the wait time for jobs.

### Infrastructure as code and CI/CD

- **Project:** a pipeline that builds and configures the cluster from a pull request.
- **Claim:** I can change infrastructure safely, through review.
- **Verify:** open a pull request. The pipeline runs in public, and a failing change is blocked.
- **Value:** time from change to running, and failures stopped before deployment.

### Storage and GPU basics

- **Project:** shared storage for the cluster, and a job that reports what accelerator it sees. Without hardware, learn the concepts and the tooling and say so.
- **Claim:** I understand the storage and accelerator layers jobs depend on.
- **Verify:** the job's output on real or simulated hardware, clearly labeled as one or the other.
- **Value:** read and write speed, with the method used to measure it.

## Add this for software engineer titles

### Data structures, algorithms and system design

- **Project:** design and build a small service, then explain the tradeoffs.
- **Claim:** I can design a system and justify its choices.
- **Verify:** a design document and a live explanation of the tradeoffs.
- **Value:** a load it handles, with the test that shows it.
- **Note:** Amazon's software development hiring is known for testing these, but I haven't verified that in my searches.

## Capstone: the evidence page

The series ends with one public page that an employer can read in minutes:

- one paragraph per project saying the claim, linked to the verify step and the value number
- links to every repo, pull request, dashboard and write-up
- the signed-commit history showing who did the work and when
- a short video where the person explains their own system, unscripted, and answers a stranger's question about it

## Open questions for the series

- What order do the parts go in, and which projects can be skipped by viewers who already know a skill?
- How much of the infrastructure path can be done on WSL2 or a laptop without cloud costs?
- Which projects should share one repo so viewers can follow a single system from start to finish?
- How do we keep each viewer's evidence unique when they follow the same videos?
