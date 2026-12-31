# Current job titles

A list of titles I see for this kind of work, with what each usually means and where it fits on the [series map](../diagrams/series-map.svg). Titles vary by employer, so read the posting, not the name. Look up a title you've heard in the index below.

> Open an [issue](https://github.com/rwxrob/learning/issues) if I've got one wrong.

## The most common tech titles right now

Software engineer is the most common title by a wide margin in every source I found. After it, the order depends on who is counting, but the same families keep coming up. Counts below are from December 2026 unless noted.

| Title family                                | What the sources say                                                                                                                                       |
| ------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Software engineer and developer             | First everywhere. About 17% of ads on one aggregator, and about 25% of one board's tech postings. Full-stack and back-end are the biggest kinds. |
| Full-stack and back-end developer           | The two biggest roles in the Stack Overflow 2025 survey, at 27.0% and 14.2% of respondents.                                                                |
| Product manager, engineering manager        | Near the top of every posting count, though they aren't engineering jobs.                                                                                  |
| Data engineer, data scientist, data analyst | All in the top dozen on the posting counts. Data engineer is rising in Europe.                                                                             |
| AI engineer and machine learning engineer   | The fastest-rising title in the European data, where AI engineer's share of ads more than doubled in a year.                                                          |
| DevOps engineer, SRE, platform engineer     | DevOps is in the top fifteen of most posting counts. SRE and platform engineer are smaller but growing.                                               |
| Security engineer and analyst               | Security engineer is in the top ten of one count. BLS projects information security analysts to grow 28.5% from 2024 to 2034, far above average.        |
| Systems, network and Linux administrator    | Large but not growing. BLS projects network and computer systems administrators to fall 4% from 2025 to 2035.                                              |
| IT support and help desk                    | A big share of postings (about 8% on one board). BLS projects computer support specialists to shrink slightly, by 2.7% from 2024 to 2034.                  |
| Solutions architect and solutions engineer  | In the top dozen on several counts. Often a customer-facing job.                                                                                               |

**Sources, all read on 2026-12-31:**

- [Stack Overflow Developer Survey 2025](https://survey.stackoverflow.co/2025/developers#developer-roles): about 43,500 answers to the role question. Self-reported, and it leans toward people active on Stack Overflow.
- [BLS Occupational Outlook Handbook](https://www.bls.gov/ooh/computer-and-information-technology/software-developers.htm): software developers, QA analysts and testers held about 1.9 million jobs in 2025, with a median pay of $134,040 and 10% projected growth from 2025 to 2035. Network and computer systems administrators held about 323,600 jobs, with a median pay of $99,130.
- Job-posting counts from several aggregators: [Skillenai](https://skillenai.com/data/compare/roles) (US ads, September to December 2026), [TalentUp](http://www.talentup.io/blog/most-popular-jobs-in-it-in-2026) (20 European countries, January to September 2026) and [BespokeJobs](https://bespokejobs.ai/insights/fields/tech). I don't know their methods, and each counts a different set of ads, so use them for the rough order, not exact numbers.

Counts of ads are not counts of jobs, and they favor titles that employers write often.

## Find your title

This index lists the titles I'm asked about, in alphabetical order. **Area** is my own sorting and may change. **Series map** says where the title opens up on the map, or says it isn't on this chart (the chart covers automation and infrastructure work for AI). "(cert)" marks a certification name that people also use as a title.

| Title                                    | Area                      | Series map                      | Usually means                                                                                                                         |
| ---------------------------------------- | ------------------------- | ------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------- |
| AI engineer                              | Software, AI              | Not on this chart               | Builds applications on top of AI models. Fast-growing title.                                                                          |
| AI infrastructure engineer               | Infrastructure            | Capstone                        | Builds and runs the platforms that train and serve models.                                                                            |
| AI platform engineer                     | Infrastructure            | AI assistance                   | Builds the internal platform that machine learning teams use.                                                                         |
| ASIC design engineer                     | Hardware                  | Not on this chart               | Designs chips in a hardware description language. NVIDIA posts many.                                                                  |
| Automation engineer                      | Automation                | Automation                      | Replaces manual work with scripts, Ansible and pipelines.                                                                             |
| Backend engineer                         | Software                  | Queues and workflows            | Builds the server side of applications: APIs, databases, queues.                                                                      |
| Cloud engineer                           | Infrastructure            | Kubernetes                      | Builds and runs systems on a cloud provider.                                                                                          |
| Cloud infrastructure engineer            | Infrastructure            | Kubernetes                      | Same work, the title other employers use. About 1% of the Stack Overflow answers.                                                     |
| Data center technician                   | Hardware operations       | Home Lab                        | Installs, cables and repairs servers in a data center.                                                                                |
| Data engineer                            | Data                      | Not on this chart               | Builds the pipelines that move and store data.                                                                                        |
| Design verification engineer             | Hardware                  | Not on this chart               | Tests chip designs in simulation before they're built.                                                                                |
| DevOps engineer                          | Automation                | CI/CD and GitOps                | Builds the pipelines and tooling that get software deployed. Some employers use it for the same work as SRE.                          |
| DevSecOps engineer                       | Automation, security      | CI/CD and GitOps                | DevOps with security checks built into the pipeline, such as image scanning.                                                          |
| Embedded software engineer               | Hardware, software        | Not on this chart               | Writes software that runs on small devices and chips.                                                                                 |
| Firmware engineer                        | Hardware, software        | Not on this chart               | Writes the low-level software inside hardware such as GPUs and network cards.                                                         |
| Frontend engineer                        | Software                  | Not on this chart               | Builds what runs in the browser or app.                                                                                               |
| Full-stack engineer                      | Software                  | Not on this chart               | Frontend and backend. The biggest single role in the Stack Overflow 2025 survey.                                                      |
| HPC cluster or operations engineer       | Infrastructure            | Slurm                           | Runs batch-scheduled compute clusters with Slurm and similar tools.                                                                   |
| Infrastructure as Code engineer          | Automation                | Automation                      | Builds infrastructure with Terraform or OpenTofu, Ansible and similar tools.                                                          |
| IT support engineer or specialist        | Support                   | Home Lab                        | Helps users with machines and accounts. A common first job.                                                                           |
| Kubernetes administrator (CKA, cert)     | Infrastructure            | Kubernetes                      | Runs Kubernetes clusters. Named after the Certified Kubernetes Administrator exam.                                                    |
| Kubernetes developer (CKAD, cert)        | Software                  | Kubernetes                      | Deploys applications onto Kubernetes. Named after the Certified Kubernetes Application Developer exam.                                |
| Linux systems administrator              | Infrastructure            | Home Lab                        | Installs, patches and runs Linux servers. The classic title behind many newer ones.                                                   |
| Machine learning engineer                | Software, AI              | Not on this chart               | Trains, tunes and ships machine learning models.                                                                                      |
| MLOps engineer                           | Automation, AI            | AI assistance                   | Builds the pipelines that train, deploy and monitor models.                                                                           |
| Microservices application developer      | Software                  | Queues and workflows            | Builds an application as small services. Usually posted as software engineer or backend engineer.                                     |
| Network engineer                         | Infrastructure            | Home Lab                        | Designs, builds and maintains the network that connects systems: routers, switches, LANs, WANs, firewalls and addressing.             |
| Observability engineer                   | Infrastructure            | Observability                   | Builds the metrics, logs and tracing that show how systems behave.                                                                    |
| Platform engineer                        | Infrastructure            | Kubernetes                      | Builds the internal platform other engineers deploy onto. Often a rename of what SRE and DevOps teams did.                            |
| Red Hat Certified Engineer (RHCE, cert)  | Infrastructure, automation | Automation                      | Red Hat's exam for automating and managing Red Hat Linux with Ansible.                                                                |
| Release engineer                         | Automation                | CI/CD and GitOps                | Manages how builds are cut, tested and shipped.                                                                                       |
| Security engineer                        | Security                  | Not on this chart               | Builds and defends systems. Different from a security analyst, who monitors and investigates.                                         |
| Senior software engineer                 | Software                  | Not on this chart               | See the notes below. A level, not a separate kind of job.                                                                             |
| SDE (software development engineer)      | Software                  | CI/CD and GitOps                | Amazon's name for its main software engineer track.                                                                                   |
| SRE (site reliability engineer)          | Infrastructure            | Observability                   | Keeps services reliable using software: automation, monitoring, alerting, incident response and capacity planning.                    |
| SysDE (systems development engineer)     | Automation                | Automation                      | A software developer with strong systems skills who improves operations through automation and tools. Mostly Amazon.                  |
| Terraform engineer                       | Automation                | Automation                      | Another name for an Infrastructure as Code engineer who works mainly in Terraform or OpenTofu.                                        |

## Notes

- **Where a title lands on the map is my judgment.** The postings don't say which layer a role belongs to, and one title often spans several.
- **Some titles on the chart's roles column don't appear in Amazon or NVIDIA postings:** Kubernetes administrator and developer, RHCE, Microservices Application Developer, Linux systems administrator, DevSecOps engineer, Cloud infrastructure engineer, Infrastructure as Code engineer and Terraform engineer. I searched Amazon and NVIDIA titles for Kubernetes administrator and Kubernetes developer and found none. I added them because they're widely used elsewhere. I haven't counted them in other postings.
- **Senior software engineer** is a level, not a separate kind of job: "senior" is added to a title such as software engineer. Employers define it differently, usually by years of experience and scope of ownership. I added it from general knowledge, not a source I checked. It also matters because many postings now start at senior, which is part of the missing-ladder problem.
- **Network engineer** is not a BLS occupation name. BLS covers the work under "Network and computer systems administrators" (network administrators install and manage routers, switches and cabling; projected employment down 4 percent from 2025 to 2035) and "Computer network architects" (median pay $134,050 in May 2025). I took the BLS figures from its Occupational Outlook Handbook pages; the architect pay figure is from the similar-occupations table. Network engineer is the common posting title, but I haven't checked postings.
- **SysDE** is mainly an Amazon title. Amazon appears to use it for SRE-type work. Outside Amazon, the same job is more often called SRE, platform engineer or infrastructure engineer.
- **SDE** at Amazon is a separate track from SysDE. Some forum posts suggest SysDE carries less status. That's anecdotal, not Amazon policy.
- **SRE** I described from general knowledge, not from a source I checked here. Verify it against current postings.
- **The "Usually means" column is my summary, mostly from general knowledge.** Only the numbers in the first section come from the sources listed there.
- See [titles at NVIDIA and Amazon](company-titles.md) for counts from two companies.

## To confirm

- How often each title appears in current postings
- What the typical requirements are for each
- Where the titles overlap and where they differ in practice
- Whether the four areas (automation, infrastructure, software, hardware) are the right split
