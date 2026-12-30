# SysDE and SDE: where Amazon's postings diverge

The plan is to teach software-related skills up to the point where the SDE (software development engineer) and SysDE (systems development engineer) roles split. This compares the qualifications Amazon lists for each, to find that point. See [titles](titles.md) and [company titles](company-titles.md) for the earlier title counts.

## How this was collected

- **Date:** 2026-12-30, from Amazon's public job search.
- **SysDE sample:** 269 postings in Amazon's job family "System Development Engineering" with "System" or "Systems" in the title.
- **SDE sample:** 1,546 postings in the software development category with SDE-style titles (Software Development Engineer, Software Dev Engineer, SDE), including senior and principal levels.
- **What I searched:** only the text of the basic and preferred qualifications, not the full job descriptions. A match means the word appears there, not that it is required.
- **A first pass was too loose.** It matched any title containing "System", which pulled in hardware and network roles, and one keyword matched Amazon boilerplate. I tightened both and reran. The numbers below are from the second run.

## What both roles share

- **A programming language.** SysDE postings usually say "at least one modern language such as Python, Ruby, Golang, Java, C++, C#, Rust". SDE postings say "at least one software programming language".
- **Designing systems for reliability and scale.** About 17% of SysDE postings list "designing or architecting (design patterns, reliability and scaling) of new and existing systems", against 60% of SDE postings.
- **Professional software development experience,** in some form. It appears in 38% of SysDE postings and 91% of SDE postings.

The first two are the trunk. Everything in the middle of the [core skills](core-skills.md) (a language, Git, testing, writing, troubleshooting) belongs to both.

## Where they diverge

| Topic in the qualifications | SysDE | SDE |
| --- | ---: | ---: |
| Linux or Unix | 61% | 4% |
| Automation | 71% | 3% |
| Networking | 50% | 3% |
| CI/CD pipelines | 47% | 2% |
| Distributed systems | 37% | 2% |
| Security | 39% | 7% |
| Object-oriented design | 3% | 38% |
| Computer science degree or bachelor's mentioned | 41% | 97% |
| System design or architecture (any wording) | 47% | 94% |
| Python named | 93% | 9% |

- **SysDE leans toward operating systems:** Linux, automation, networking, CI/CD and security. A common line is "Knowledge of systems engineering fundamentals (networking, storage, operating systems)", and another is "Experience in automating, deploying, and supporting infrastructure".
- **SDE leans toward software craft:** object-oriented design, designing multi-tiered and distributed applications, and mentoring or leading a team (22% list it).
- **The entry bar differs.** 42% of SysDE postings list no years of experience, against 7% of SDE postings. The largest years figure mentioned has a median of 2 for SysDE and 3 for SDE.
- **Python and the language lists are partly boilerplate.** SysDE postings list Python among several languages, and SDE postings often say "any language". Treat those percentages as a rough sign, not a requirement.
- **About one in five SysDE postings asks for a US government security clearance** (Top Secret with SCI). That's a separate pool of roles with its own rules.

## What the postings do not ask for

- **Kubernetes and containers:** 2% of SysDE and 1% of SDE qualifications. Earlier I found "Kubernetes" in 106 Amazon postings by searching their full text, so it shows up in descriptions and in some teams (for example AWS Kubernetes), not in the qualifications.
- **HPC and Slurm:** 0% of SysDE qualifications.
- **Data structures and algorithms:** 2% of SysDE and 6% of SDE. I assumed earlier that SDE hiring tests them. The postings don't mention them, so that claim stays unverified. It may come up only in interviews.
- **On-call or incident work:** 2% and 1%.

## What this means for the courses

- **Trunk first:** Linux, one language, Git, testing, networking basics, troubleshooting and writing, then automation. These serve both roles.
- **SysDE branch:** CI/CD, more automation, networking, distributed systems, security, and operations. This is what Amazon's SysDE postings ask for.
- **SDE branch:** object-oriented design, designing and building larger services, and showing design and mentoring experience.
- **Kubernetes, Slurm and HPC are differentiators, not requirements, at Amazon.** They match your own work and NVIDIA's postings, but Amazon's SysDE qualifications mostly don't name them. Teach them as ways to stand out on certain teams, not as the core of a SysDE path. That's a change from how the plan treats course 6.
- **Check requirements against the full descriptions** before putting weight on any one percentage.

## Limits

- Keyword matching on qualification text only, from one company.
- The SDE sample is limited to one category and a title pattern, and the SysDE sample to the job family and a title pattern.
- No interview data. Interviews could test things the postings never mention.
- Counts are postings, not hires or openings.
