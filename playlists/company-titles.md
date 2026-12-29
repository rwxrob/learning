# Job titles at NVIDIA and amazon

Titles collected from the public career sites of NVIDIA and Amazon on 2026-12-29, with how many current postings use each. More companies will be added. See [current job titles](titles.md) for what the main titles mean.

## How this was collected

- **NVIDIA:** 2,000 postings from its public Workday career site. That number looks like the site's cap, so it is a subset of everything open, and counts for any one title are probably understated. A direct search for "site reliability" on the same site returned 103 postings, far more than the 5 shown below.
- **Amazon:** 6,579 postings from its public job search, limited to these categories: software development, systems/quality/security engineering, machine learning and science, hardware development, data science, solutions architect, technical program/product management, business intelligence and database administration. Warehouse, retail and corporate roles are left out.
- **Counting:** I removed seniority words at the start (Senior, Staff, Principal and so on), level numbers at the end, and anything after a comma or dash, then counted what was left. Spelling variants are not merged, so Amazon's "Software Development Engineer", "Software Dev Engineer" and "SDE" appear as separate rows.
- **Counts are postings, not people.** One title can be many postings for the same team.

## NVIDIA: most common titles

| Title                           | Postings |
| ------------------------------- | -------: |
| Software Engineer               |      121 |
| Manager                         |       93 |
| System Software Engineer        |       76 |
| Solutions Architect             |       68 |
| Director                        |       45 |
| Technical Program Manager       |       31 |
| Product Manager                 |       28 |
| Research Scientist              |       26 |
| Developer Relations Manager     |       26 |
| PhD Research Intern             |       24 |
| Systems Software Engineer       |       20 |
| ASIC Verification Engineer      |       19 |
| Product Engineer                |       17 |
| Engineer                        |       16 |
| ASIC Design Engineer            |       15 |
| Account Manager                 |       14 |
| Engineering Manager             |       12 |
| Machine Learning Engineer       |       12 |
| Product Development Engineer    |       11 |
| Mixed Signal Design Engineer    |       11 |
| Firmware Engineer               |       10 |
| Software Architect              |       10 |
| Math Libraries Engineer         |        9 |
| Compiler Engineer               |        8 |
| Software Developer              |        7 |

### NVIDIA: operations and infrastructure titles

| Title                             | Postings |
| --------------------------------- | -------: |
| Site Reliability Engineer         |        5 |
| HPC Support Engineer              |        4 |
| Production Engineer               |        3 |
| AI Infrastructure Engineer        |        2 |
| HPC AI Cluster Engineer           |        2 |
| HPC Architect                     |        2 |
| Infrastructure Engineer           |        2 |
| Network Engineer                  |        2 |
| Network Site Reliability Engineer |        2 |
| DevOps Engineer                   |        2 |
| HPC Storage Engineer              |        1 |
| Infrastructure Automation Engineer |       1 |
| AI Factory Infrastructure Lead    |        1 |

## Amazon: most common titles

| Title                                    | Postings |
| ---------------------------------------- | -------: |
| Software Development Engineer            |      924 |
| Applied Scientist                        |      291 |
| Delivery Consultant                      |      270 |
| Technical Program Manager                |      248 |
| Software Development Engineer II         |      247 |
| Software Development Manager             |      211 |
| Product Manager                          |      208 |
| Solutions Architect                      |      199 |
| Software Dev Engineer                    |      140 |
| System Development Engineer              |       97 |
| Software Engineer                        |       86 |
| Systems Development Engineer             |       86 |
| Technical Account Manager                |       85 |
| Security Engineer                        |       74 |
| Forward Deployed Engineer                |       61 |
| Data Engineer                            |       52 |
| Business Intelligence Engineer           |       43 |
| Technical Infrastructure Program Manager |       42 |
| Engagement Manager                       |       41 |
| Embedded Software Engineer               |       38 |
| Data Scientist                           |       37 |
| Hardware Development Engineer            |       35 |
| Network Development Engineer             |       27 |
| Systems Engineer                         |       25 |
| Machine Learning Engineer                |       20 |

### Amazon: operations and infrastructure titles

| Title                                              | Postings |
| -------------------------------------------------- | -------: |
| System Development Engineer                        |       97 |
| Systems Development Engineer                       |       86 |
| Network Development Engineer                       |       27 |
| Systems Development Engineer II                    |       14 |
| System Development Engineer II                     |       12 |
| Systems Development Manager                        |        6 |
| Infrastructure Reliability Engineer                |        6 |
| Hardware Reliability Engineer                      |        5 |
| Security Operations Engineer                       |        3 |
| AWS Security Operations/Incident Response Engineer |        3 |
| Cloud Operations Architect                         |        3 |
| HPC Platform Engineer                              |        2 |

## What I notice

- **Amazon's SysDE is everywhere.** The "System" and "Systems" spellings together are over 180 postings before counting the level variants, which supports treating it as Amazon's operations-plus-development title.
- **NVIDIA uses plain titles for the work you do:** Site Reliability Engineer, HPC Cluster Engineer, AI Infrastructure Engineer and DevOps Engineer, not SysDE.
- **The ops titles are a small share at both.** Software engineer titles dominate. The titles for your path are a niche, not the main hiring volume.
- **No "systems administrator" shows up in the top lists at either company,** which fits what you suspected, but I didn't search for it directly here.

## Still to do

- Add the other tech companies from Fortune's 2026 Fastest-Growing list. Their career sites need different endpoints, and I haven't found working ones yet.
- Merge spelling variants so the counts are comparable.
- Repeat the collection on a schedule so the counts show change over time.
