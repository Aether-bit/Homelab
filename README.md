# Home Lab

A personal lab I'm using to learn cloud and DevOps engineering hands-on.

This repo is a working notebook: setup steps, configuration notes, things that
broke, and how I fixed them. It's part of how I'm proving to myself (and
hopefully a future employer) that I can do the work, not just talk about it.

## Current status

- **Moved to GitLab:** this repo now lives at https://gitlab.com/aether-bit-group/Homelab and is mirrored to GitHub automatically.
- **Next step:** starting a Level 4 DevOps Engineer apprenticeship in month 2027.
- **Coming up:** CI/CD with GitLab CI, Terraform, and Ansible.

## Direction

I'm working toward a Cloud / DevOps Engineer role. The lab starts with solid
Linux and networking fundamentals, then builds upward into virtualisation,
infrastructure as code, containers, CI/CD, and Azure.

See [roadmap.md](roadmap.md) for my certification path and skills roadmap.

## Host

- **OS:** CachyOS (Arch-based Linux), daily-driven
- **Shell:** Fish
- **Hardware:** Custom desktop, 12th-gen Intel, 16GB RAM, NVMe SSD
- **Hypervisor:** KVM / QEMU with virt-manager

## Lab setup

Runs 2 to 3 concurrent Linux guests for hands-on practice:

- Debian server (general Linux admin practice)
- Ubuntu server (package management, services)

VMs are provisioned with cloud-init (see `vms/`) using static IPs and
key-only SSH. Disks are thin-provisioned qcow2 with save/resume, so the box
stays usable for normal daily work alongside the lab.

## Fundamentals covered

- Linux installation, configuration, and administration
- User and permission management (sudo, groups, file permissions)
- Package management (apt, pacman)
- SSH between host and guests, key-based authentication
- Network troubleshooting basics (ping, traceroute, ss, dig)
- System hardening (firewall rules, fail2ban, disabling root login)
- Docker fundamentals, volumes, and Compose
- Python basics

## Roadmap toward Cloud / DevOps

- **Infrastructure as code:** Terraform for provisioning, Ansible for
  configuration management, replacing manual VM setup with reproducible code
- **Containers:** Kubernetes next, building on Docker and Compose
- **CI/CD:** GitLab CI pipelines, starting with linting and testing the
  configs and scripts in this repo
- **Cloud (Azure):** AZ-900 passed (May 2026), AZ-104 next; deploying the
  lab patterns here into Azure rather than only local VMs
- **Scripting:** Bash and Python for automation tasks

## Repo layout

- `cloud/`: Azure and cloud study notes
- `configs/`: working configuration files
- `docs/`: focused writeups, e.g. a full SSH connection walkthrough and VM build notes
- `networking/`: networking notes (subnetting, routing)
- `notes/`: general session notes
- `scripts/`: automation and troubleshooting scripts
- `vms/`: cloud-init and VM provisioning files
