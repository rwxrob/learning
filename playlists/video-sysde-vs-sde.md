# Video: SysDE or SDE? What the job postings ask for

A one-page outline for a video. Every number comes from the [comparison](sysde-vs-sde.md) and the other notes in this repo. Collected 2026-12-30 from Amazon's public job search and the BLS Occupational Outlook Handbook.

**One sentence:** a systems development engineer (SysDE) and a software development engineer (SDE) share a trunk of software skills, then split at operating systems and automation on one side and software craft on the other, and Amazon's SysDE postings ask for less experience than its SDE postings.

## Hook (first minute)

- You want a tech job, and you keep seeing two titles that sound the same.
- I read the qualifications in 269 SysDE and 1,546 SDE postings at Amazon so you don't have to.
- By the end you'll know which skills are shared, where the two roles split, and what the postings do *not* ask for.

## Beat 1: why SysDE exists

- The old job was system administrator. The BLS projects employment of network and computer systems administrators to decline 4 percent from 2025 to 2035, partly because DevOps-style software developers and automation are taking over the tasks.
- SysDE is Amazon's name for the software-developer version of operations: someone who writes code to run systems. Outside Amazon it's more often called SRE, platform engineer or infrastructure engineer. That mapping is my inference, not Amazon's statement.

## Beat 2: what both roles need

- A programming language. SysDE postings list Python, Ruby, Go, Java, C++, C# or Rust. SDE postings say "at least one language".
- Designing for reliability and scale.
- Professional software development experience.
- **On screen:** a Venn diagram, three items in the middle.

## Beat 3: where they split

| Qualifications mention | SysDE | SDE |
| --- | ---: | ---: |
| Linux or Unix | 61% | 4% |
| Automation | 71% | 3% |
| Networking | 50% | 3% |
| CI/CD | 47% | 2% |
| Distributed systems | 37% | 2% |
| Security | 39% | 7% |
| Object-oriented design | 3% | 38% |

- SysDE: operating systems, automation, networking, security.
- SDE: object-oriented design, building larger services, mentoring and leading.

## Beat 4: how hard is it to get in?

- 42% of SysDE postings list no years of experience, against 7% of SDE.
- A degree or bachelor's is mentioned in 41% of SysDE postings and 97% of SDE postings.
- About one in five SysDE postings asks for a US security clearance, which is a separate pool of roles.
- A posting that lists no years can still be competitive, so you still need evidence you can do the work. See the [core skills](core-skills.md). I haven't measured how many entry-level postings exist or how many applicants each gets.

## Beat 5: what the postings do not ask for

- Kubernetes: 2% of SysDE qualifications. Slurm and HPC: 0%. They matter on some teams and at companies like NVIDIA, so they're ways to stand out, not the core.
- Data structures and algorithms: 2% of SysDE, 6% of SDE. People say interviews test them, but the postings don't say so. I haven't verified it.
- On-call and incident work: barely named (2% of SysDE qualifications). If it's part of your own day, say so from experience, and keep any employer details out.

## Beat 6: what to do about it

1. Learn the trunk: Linux, one language, Git, testing, writing, troubleshooting.
2. Pick a branch: automation, networking and CI/CD for SysDE, or object-oriented design and larger services for SDE.
3. Show evidence a stranger can check. Postings don't hire people. Proof does.
4. Add Kubernetes or Slurm if you want a specific kind of team.

## Say these caveats on camera

- One company, and qualifications only, not the full descriptions.
- Keyword counts, not requirements. A word appearing means it was mentioned.
- No interview data, so interviews may test things postings don't mention.
- Titles vary by employer, so read the posting, not the name.

## Chapters

0:00 The two titles · Why SysDE exists · What both need · Where they split · How hard to get in · What the postings leave out · What to do · The caveats

## Sources in this repo

- [SysDE and SDE comparison](sysde-vs-sde.md)
- [Job titles](titles.md) and [company titles](company-titles.md)
- [Core skills](core-skills.md)
