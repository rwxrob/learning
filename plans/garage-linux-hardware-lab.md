# Plan: a garage Linux hardware lab from refurbished PCs

Status: **proposal for review.** Nothing in this plan has been built or run.

## Goal

Refurbish old PCs with Linux and collect them into a small physical lab in a garage, to learn hardware and networking fundamentals on real machines. It gives the [Home Lab](../diagrams/series-map.pdf) series a physical layer, and it feeds the hands-on evidence that [IT support and data center routes](../playlists/entry-routes.md) ask for.

## Why add it

- **A WSL2 home lab can't teach the hardware side.** It gives you no real second machine, no bare-metal provisioning, no hardware faults and no real network. A shelf of physical PCs does.
- **There is a lot of old hardware.** Microsoft ended Windows 10 support on October 14, 2025. One estimate puts about 240 million PCs as unable to meet Windows 11's requirements (Tom's Hardware, from an industry estimate). Charities already refurbish them with Linux. For example, PCs for People says it distributes Linux laptops that are 6th or 7th generation and Windows laptops that are 8th generation or newer.
- **Employers hire for these skills.** Amazon has hundreds of data center technician and network technician postings that ask for little experience. I haven't read their full descriptions, so I don't know how much physical hardware practice they expect.
- **It makes verifiable evidence.** Build logs, an inventory, a network diagram, a runbook and incident write-ups from real failures are things a stranger can check.

## Levels

Each level ends with something to show. Do them in order.

| Level | What I do | What it teaches | Evidence |
| --- | --- | --- | --- |
| 0 | Safety and basics: static discharge, tools, safe power, wiping drives before anything else, an inventory by serial number | Handling hardware safely and responsibly | The inventory sheet and the wipe record |
| 1 | Refurbish one PC: diagnose it, clean it, test memory and the disk, replace parts, set up the firmware, install Linux (Ubuntu or Mint, then a Red Hat family distribution) | Components, firmware, boot process, hardware compatibility | A build log with before and after |
| 2 | Build a small fleet of 3 to 5 machines on a shelf or rack: label, standardize, plan power and cooling | Cabling, power budget, heat, asset tracking | Photos, a power budget and the inventory |
| 3 | Networking on real gear: a used managed switch, VLANs, subnets, DHCP and DNS, a Linux router and firewall, Ethernet cabling | Fundamentals that the CCNA and every infrastructure role depend on | A network diagram plus the configs that build it |
| 4 | Bare-metal provisioning: PXE boot, automated installs, Ansible, wake-on-LAN, serial console | How machines are installed without a person at the keyboard | One command that rebuilds a machine from nothing |
| 5 | Clusters on physical nodes: Slurm across three or more machines, Kubernetes with `kubeadm`, shared storage such as NFS | Real multi-node scheduling and failure | A cluster that recovers when I pull a power cable or swap a failed disk |

## Fit with the rest of the series

- **Home Lab stays first, in WSL2 or virtual machines,** where it's cheap to break things. The garage lab is the physical extension, for the parts WSL2 can't teach.
- **Slurm and Kubernetes** can run on the physical nodes at level 5, which adds real hardware faults and real networking to those series.
- **It helps the entry routes:** data center technician, network technician, and the CCNA route (real switches and cabling next to Packet Tracer).
- The series map doesn't show this layer yet. Decide whether it becomes a box under Home Lab or part of Home Lab.

## Getting hardware

- Business laptop and desktop refreshes (companies retiring PCs that can't run Windows 11), schools, and local e-waste or refurbishing programs. One local program I read about, Triangle Ecycling, gets laptops from retiring businesses. I haven't checked what any program will let an individual take.
- Repair cafés and charities that refurbish PCs (for example PCs for People, Computer Aid and the Restart Project). Volunteering teaches the same skills and builds a network. Ask first about their rules.
- Check each PC before you take it: CPU supports virtualization (needed for VMs), enough RAM, a working network port, and whether the firmware locks you out.

## Videos

A learn-together series, matching the informal YouTube plan:

- Rescue an old PC with Linux, from the first power-on to a working desktop or server.
- Wipe a drive properly, and why a factory reset isn't enough.
- Build the shelf: power, cooling and labels.
- Subnetting and VLANs on a used switch.
- PXE boot a machine from nothing.
- Pull the plug: failure drills on a physical cluster.

## Cautions

- **Wipe every drive before anything else,** record the result and keep the record. A BitLocker-encrypted drive can't be read without the key, and you must not guess at it. A factory reset is not a wipe. Use a method that suits the drive type.
- **Electrical safety.** A garage circuit can be overloaded by several old PCs. Plan the power budget, use surge protection, and don't run extension cords unattended. Get an electrician if unsure. This is general advice, not specific to any code.
- **Heat, dust and noise.** Old desktops run warm and loud, and garages swing in temperature.
- **Swollen laptop batteries are a fire risk.** Remove and dispose of them properly.
- **Dispose of what you can't reuse through a certified e-waste recycler,** because many places regulate it.
- **Old hardware is power-hungry and slow.** It's for learning, not for running anything important.
- **No employer data, equipment or configurations.** Build the lab from your own machines and open tools.

## Open questions

- How many machines, and what budget for a switch, cabling, a shelf and a UPS?
- Which distributions (Ubuntu or Mint, plus Rocky or AlmaLinux for the Red Hat family)? Linux Mint 27 was reported released on December 18, 2026 (one secondary source), so check what the current releases support on old hardware.
- What are the garage's limits: power, temperature, noise, security and space?
- Where does the lab show up in the series map and the course plan?
- Which hardware sources and volunteering programs are open to individuals near me?
