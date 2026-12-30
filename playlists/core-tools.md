# Core tools

The essential tools for the career path in this repo, checked against what job postings ask for. See the [core skills](core-skills.md) for the skills each one supports and the [career comparison](career-comparison.md) for the posting data.

## The list

| Tool | What it covers | What the postings show |
| --- | --- | --- |
| Linux (Ubuntu and the Red Hat family) | The operating system that clusters and servers run on | Linux appears in 61% of SysDE and 65% of HPC infrastructure qualifications. An NVIDIA cluster engineer posting asks for "administering Centos/RHEL and/or Ubuntu" |
| The Linux command line | Working in a terminal; the [field guide](https://github.com/rwxrob/linux-command-line-field-guide) is the reference | Same as Linux |
| Bash | Small scripts and glue | 65% of HPC infrastructure postings, 12% of SysDE |
| Python | Services, APIs and scripting | 93% of SysDE, 100% of the 17 HPC infrastructure postings, and named in the Senior Automation Infrastructure Engineer posting |
| Go | My own language for tools and services | Amazon accepts it in its language lists, and it appears in 29% of the HPC infrastructure postings. Python is named far more often |
| REST | Building and calling APIs | The automation posting asks for "production APIs". I didn't measure it as a keyword |
| Kubernetes application development | Containers and applications that run on a cluster | Containers or Kubernetes in 71% of HPC infrastructure postings, but 2% of SysDE |
| Kubernetes and Slurm, as a user with some admin | Submitting and troubleshooting work, plus basic administration | A job scheduler in 65% of HPC infrastructure postings, 0% of SysDE |
| OpenCode with Claude | The AI agent used in the terminal | See the note below. Not named as a tool in the postings, which ask for AI-assisted work in general |

## Claude Pro in OpenCode: check the current terms

- Anthropic's terms say third-party developers may not offer Claude.ai login or route requests through Free, Pro or Max plan credentials.
- OpenCode removed its Claude subscription plugin in March 2026 after legal requests.
- In late October 2026 OpenCode added a "Claude Agent" route. In it, the unmodified Claude Code program, signed in with your own subscription on the same machine, makes the model calls. Anthropic's compliance page allows signing in to unmodified Claude Code, but I found no statement from Anthropic about OpenCode by name, so this route sits in a gray area.
- The routes that don't depend on interpretation are an Anthropic API key, Claude through Amazon Bedrock or Google Vertex AI, or Claude Code itself with your subscription.
- I read this from guides and news articles dated October to December 2026, not from Anthropic's terms directly. Read them yourself before teaching a setup.

For education, I'd teach the ideas that carry across tools (an instructions file, permissions, skills, MCP servers) and say which sign-in route is current. Don't make a subscription route a requirement for learners.

## In the postings but not on the list yet

- **Git and code review.**
- **Networking:** SysDE 51%, HPC infrastructure 71%.
- **Monitoring and observability:** 35% of HPC infrastructure postings, and the automation posting names it.
- **Infrastructure as code:** Terraform and Helm appear in the automation posting. 29% of HPC postings mention configuration management or infrastructure as code.
- **CI/CD:** 47% of SysDE postings.
- **Queues and workflow tools:** the automation posting names Kafka, RabbitMQ, Redis, Airflow, Argo Workflows, Celery and Temporal as ways to stand out.
- **Distributed systems failure handling:** the same posting names async processing, partial failures and data consistency.
- **Writing:** runbooks and incident notes, which I treat as a core skill.
- **Security basics:** 39% of SysDE postings mention security.

## Limits

- Percentages are keyword matches in qualification text from Amazon and NVIDIA postings, collected 2026-12-30. They show what is mentioned, not what is required.
- The HPC infrastructure sample is only 17 postings, all from NVIDIA.
