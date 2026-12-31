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
| 3 | Networking on real gear: a used managed switch, VLANs, subnets, DHCP and DNS, an OPNsense router and firewall on one refurbished PC (see below), a Linux router for comparison, Ethernet cabling | Fundamentals that the CCNA and every infrastructure role depend on | A network diagram, the router's configuration backup, and the configs that build the rest |
| 4 | Bare-metal provisioning: PXE boot, automated installs (cloud-init on Ubuntu, Kickstart on the Red Hat machine), Ansible, wake-on-LAN, serial console | How machines are installed without a person at the keyboard | One command that rebuilds a machine from nothing |
| 5 | Clusters on physical nodes: Slurm across three or more machines, Kubernetes with `kubeadm`, shared storage such as NFS | Real multi-node scheduling and failure | A cluster that recovers when I pull a power cable or swap a failed disk |

## Fit with the rest of the series

- **Home Lab starts with "Home Lab init": use whatever machine you already have,** a Windows PC with WSL2 or a Mac, and prefer WSL2. It's cheap to break things there. The garage lab is the physical extension, for the parts that machine can't teach. See "Home Lab init" below.
- **Slurm and Kubernetes** can run on the physical nodes at level 5, which adds real hardware faults and real networking to those series.
- **It helps the entry routes:** data center technician, network technician, and the CCNA route (real switches and cabling next to Packet Tracer).
- The series map doesn't show this layer yet. Decide whether it becomes a box under Home Lab or part of Home Lab.

## Home Lab init: start with what you have

The first stage of the Home Lab series uses the learner's own computer, with no purchase. Windows with WSL2 is the preferred start. A Mac also works for most of it.

**Why WSL2 is preferred: it's the most likely to give you the GPU**

- WSL2 shares the Windows host's GPU with the Linux environment through GPU paravirtualization. With an NVIDIA GPU and a current Windows driver, CUDA works inside WSL2 and `nvidia-smi` runs there. Don't install a separate Linux NVIDIA driver inside WSL2, because it conflicts with this.
- AMD and Intel GPUs work through DirectML and OpenGL or Vulkan translation. CUDA is NVIDIA-only. One guide says AMD's ROCm in WSL2 is less mature, with a narrower list of supported cards.
- Overhead is modest. One guide puts it at around 5% for compute-bound work and says it's the Windows host that shares the card, so a busy game or browser can take GPU time.
- Docker Desktop and the NVIDIA container toolkit can pass the GPU into containers inside WSL2.

**Mac: most of the course works, but GPU work is native**

- macOS is Unix, so the shell, scripting, Git, networking tools and editing carry over. Linux itself runs in a virtual machine or a container.
- Linux containers on a Mac generally can't use the Apple GPU. A project document that quotes Docker from February 2026 says there is no GPU passthrough for Metal in containers. GPU work on a Mac runs natively on macOS instead (for example Metal and MLX) and isn't the same as GPU work on NVIDIA and Linux.
- A third-party tool, Kiri, announced a beta GPU passthrough for Macs on December 22, 2026. I haven't tested it or checked its claims.

**What this means for the series**

- The init stage covers Linux, scripting, networking basics, Git, containers and Kubernetes on one machine. Slurm and Kubernetes GPU examples assume an NVIDIA card with WSL2.
- A learner without a discrete GPU, or on a Mac, does everything except real GPU jobs. Use CPU jobs to learn scheduling, and say plainly that the GPU part is simulated or skipped.
- The limits I found earlier still apply. WSL2's GPU belongs to the WSL2 environment, so I believe it isn't passed into virtual machines you start inside it. The `/dev/nvidiaX` device files that a typical Slurm GPU setup points at don't exist in WSL2, so GPU scheduling there needs a workaround. I haven't verified either point. There's also no second machine or real network, which is what the garage lab adds.
- Check each learner's machine first: a GPU that the Windows driver supports for WSL, and enough memory. WSL2 limits memory by default, and it can be raised in `.wslconfig`.

## The OPNsense router

The lab's router and firewall is an old PC running OPNsense, a free open-source firewall and router distribution. This is where the network fundamentals get practiced on a real box.

**What it is**

- OPNsense is built on FreeBSD, not Linux. That's useful on purpose: the lab also builds a Linux router with `nftables` and compares the two, so I see more than one way to do the same job.
- It includes a stateful firewall, NAT, VLANs, DHCP, DNS (Unbound), VPNs (WireGuard, OpenVPN and IPsec), traffic shaping, and intrusion detection and prevention with Suricata. Configuration is in a web interface and saved as an XML backup.
- The Community Edition is free. Releases come twice a year, in January and July. The series current in December 2026 was 26.7, on FreeBSD 15.1, according to guides I read from November and December 2026. Check the OPNsense site for what's current.
- pfSense is the other well-known FreeBSD firewall, OpenWrt is a Linux-based router system, and VyOS is another. I'm using OPNsense. Compare the alternatives later.

**What it needs from the old PC**

- An x86-64 processor. It will not run on a Raspberry Pi.
- At least two network ports, one for the internet side and one for the lab side.
- About 3 GB of memory to run the installer, and about 4 GB of RAM and a 40 GB SSD for all standard features, according to OPNsense's hardware guide as summarized by secondary sources. Intrusion prevention needs more.
- Intel network cards are recommended, because of FreeBSD driver support. Other cards, including Realtek, generally work, but check each card against the FreeBSD hardware notes for the release you install. An old PC with one port needs a second network card.
- A processor with AES-NI helps with VPN speed.

**What I'd practice on it**

1. Install it from a USB stick, assign the internet and lab ports, and set the lab address from the console. Don't use the same subnet as the home router.
2. Change the default password, use HTTPS, and never expose the web interface or SSH on the internet side. Use WireGuard for remote access.
3. Set up DHCP and DNS for the lab, then VLANs for separate segments (for example a servers VLAN and an untrusted VLAN), with explicit firewall rules between them.
4. Add a WireGuard tunnel, then Suricata in detection mode, and look at what it reports.
5. Export the configuration backup after every change, and rebuild the router from that backup on a second machine.

**Cautions**

- Build and test it on the bench with a laptop on the lab port before putting it between the lab and the live network, and keep the old router configured and ready in case you lock yourself out.
- Do address changes from the console, not the web interface, so you don't cut off your own access.
- Turn off hardware offloading before using intrusion prevention, as OPNsense's guides say.
- An old PC running 24 hours a day uses more power than a small modern firewall box, so decide how long it stays on.

## One Red Hat family machine, built with Kickstart

The lab assumes at least one machine runs a Red Hat family distribution (Rocky Linux or AlmaLinux, which are free, or RHEL itself), and that it's installed with Kickstart. That makes the lab complete: Ubuntu machines are set up with cloud-init, and the Red Hat machine shows the other half of the automated-install picture. Many HPC clusters run the Red Hat family, so it's worth seeing early.

- **What Kickstart is:** a plain text file of answers to every question the Red Hat family installer (Anaconda) would ask, such as disk layout, packages, users, network and a post-install script. The installer reads it and runs with no one at the keyboard.
- **How it differs from cloud-init:** Kickstart runs during the install, and cloud-init runs at first boot. Red Hat family cloud images also run cloud-init, so you may meet both.
- **Where it fits in the levels:** level 1 installs the Red Hat machine by hand, once, so you know what the installer asks. Level 4 rebuilds it from a Kickstart file, delivered by PXE boot or a USB stick, and then Ansible configures it. The proof is the same as level 4's: one command rebuilds the machine from nothing.
- **It can't be done on Home Lab init.** WSL2 has no installer to automate. Practice first in a virtual machine on any PC, then move to the garage machine. I haven't tested this.
- **Check before relying on it:** Kickstart's options change between major releases, so read the install guide for the release you choose.

## Getting hardware

- Business laptop and desktop refreshes (companies retiring PCs that can't run Windows 11), schools, and local e-waste or refurbishing programs. One local program I read about, Triangle Ecycling, gets laptops from retiring businesses. I haven't checked what any program will let an individual take.
- Repair cafés and charities that refurbish PCs (for example PCs for People, Computer Aid and the Restart Project). Volunteering teaches the same skills and builds a network. Ask first about their rules.
- Check each PC before you take it: CPU supports virtualization (needed for VMs), enough RAM, a working network port, and whether the firmware locks you out. For the router PC, look for two Intel network ports, or an open slot for a second network card.

## Videos

A learn-together series, matching the informal YouTube plan:

- Rescue an old PC with Linux, from the first power-on to a working desktop or server.
- Wipe a drive properly, and why a factory reset isn't enough.
- Build the shelf: power, cooling and labels.
- Subnetting and VLANs on a used switch.
- Build an OPNsense router from an old PC, then lock yourself out on purpose and recover.
- PXE boot a machine from nothing.
- Install Rocky Linux by hand, then write the Kickstart file that does it for you.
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
- Where does the lab show up in the series map and the course plan? The map's Home Lab box says "on VMs or WSL2" and should be updated to "Home Lab init" with the garage lab as its physical extension.
- Is a Mac supported fully, or only for the command-line parts? What does a learner with no GPU do for the GPU examples?
- Which hardware sources and volunteering programs are open to individuals near me?
