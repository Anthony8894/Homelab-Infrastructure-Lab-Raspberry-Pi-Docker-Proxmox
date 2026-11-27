# Homelab Infrastructure Lab — Raspberry Pi, Docker & Proxmox

This repository documents my home infrastructure lab. I started with two Raspberry Pi 5s running Ubuntu Server to practice Linux administration and self-hosting. I’ve since added a Dell OptiPlex 3070 running Proxmox VE so I can build and manage virtual machines alongside my Docker services.

My goal is to operate a small production-style environment where I can deploy services, monitor them, troubleshoot problems, and document what I learn. The lab is still evolving, and this repository is both my project log and part of my IT portfolio.

---

## 💡 Why This Project Matters

I wanted a lab I could keep running and come back to as I learned more. Setting up a service is the first step. Keeping it reachable, figuring out why it went down, and confirming that a fix worked are the parts I want more practice with.

That connects to the work I do at an MSP, where I support users and troubleshoot across different environments. The homelab gives me a place to build the infrastructure behind those tickets and practice the skills I want to take into systems administration and infrastructure operations.

---

## 🎯 Goals

- Get more comfortable managing Linux servers and containerized services.
- Learn how to use metrics, logs, and uptime checks to investigate problems.
- Build virtual machines in Proxmox and practice networking, backups, and restores.
- Practice private remote access, VLANs, and firewall rules as I build out the network.
- Document setup decisions, what went wrong, and how I verified the result.

---

## 🚧 Current Status

- **Containers:** The core Docker services run with Docker Compose on `pi-main`. Portainer helps me manage the environment, and `pi-worker1` runs Portainer Agent.
- **Monitoring:** Prometheus, Grafana, Node Exporter, and Uptime Kuma run on `pi-main`.
- **Reverse proxy and security:** Traefik routes traffic to services, and CrowdSec is integrated with it.
- **Virtualization:** Proxmox VE is installed on the Dell OptiPlex 3070. I verified access to the web interface from my main PC on the home LAN.
- **Remote access:** Both Raspberry Pis use Tailscale. The Dell has joined the same tailnet, and I’m working through trusted HTTPS and off-network access testing.

I previously tested Docker Swarm across both Pis. I kept that setup in the project documentation as part of the lab’s history. The current deployment uses Docker Compose.

---

## 🧱 Lab Overview

| Host | Hardware | Role |
| --- | --- | --- |
| `pi-main` | Raspberry Pi 5, 8 GB RAM | Primary Docker Compose host for applications, monitoring, and the reverse proxy |
| `pi-worker1` | Raspberry Pi 5, 4 GB RAM | Secondary Ubuntu Server host running Portainer Agent |
| `pve-main` | Dell OptiPlex 3070, Intel Core i5-9500T, 32 GB RAM, 500 GB NVMe SSD | Dedicated Proxmox VE host for VM projects |

Both Raspberry Pis run Ubuntu Server LTS on ARM64. The Dell gives me a separate host for virtualization, so I can build and rebuild VMs while the Pi-based services continue running.

---

## 🧰 Technologies & Tools

| Area | Tools and services |
| --- | --- |
| Infrastructure & containers | Ubuntu Server, Docker Engine, Docker Compose, Portainer CE |
| Virtualization | Proxmox VE on the Dell OptiPlex |
| Monitoring & logs | Prometheus for metrics, Grafana for dashboards, Node Exporter for host metrics, Uptime Kuma for availability checks, and Dozzle for container logs |
| Networking & security | Traefik, CrowdSec, SSH key authentication, UFW, and Tailscale |
| Self-hosted applications | Nextcloud for file storage, Vaultwarden for password management, and Homepage for dashboard shortcuts |

---

## 🌐 Service Access

| Service | How I access or manage it |
| --- | --- |
| Portainer | From the home LAN to manage Docker |
| Grafana | Through Traefik to review metrics and dashboards |
| Proxmox VE | Through the web interface on the home LAN. Tailscale access is being validated. |
| Raspberry Pi administration | Over SSH with key-based authentication, with Tailscale for private remote access |

---

## 🗺️ Architecture

The ASUS router is the home gateway. The Raspberry Pis and Proxmox host share the home LAN. `pi-main` runs the Docker services, `pi-worker1` is the secondary Pi, and `pve-main` is the VM host.

The [`Diagrams/`](Diagrams/) folder includes the original Docker Swarm diagram. A refreshed topology will show the current Compose setup, the Dell, and the managed switch.

---

## 🔮 Planned Infrastructure

- **Proxmox and Linux VMs:** Build an Ubuntu Server VM, practice virtual networking, and verify that I can restore the VM from a backup. I’ll document each guest as I add it.
- **Private remote management:** Finish testing the Proxmox dashboard over Tailscale and revisit Wake-on-LAN for the Dell.
- **Managed switch and firewall:** Document the TP-Link switch’s port assignments and practice VLANs. I’ll test OPNsense in an isolated Proxmox VM while the ASUS stays the home gateway, then decide whether to add a dedicated firewall appliance.
- **Windows and Active Directory:** Use VMware on my gaming PC for an on-demand Windows Server and Windows 11 lab. I want to practice domain joins, DNS, and Group Policy and explore how those exercises can support my Microsoft 365 Dental Lab.

---

## 🧠 What I’m Learning

- How to work through a service outage by checking the network, the host, the container or VM, and the application.
- How to use uptime checks, metrics, and logs together to narrow down a problem and confirm recovery.
- How to work through hardware and boot issues. While setting up the Dell, I used BIOS and the Proxmox dashboard to confirm that both detected the full 32 GB of RAM.
- How to write documentation I can come back to later, including what I tried, what worked, and how I verified it.

---

## 📂 Repository Structure

| Folder | Contents |
| --- | --- |
| [`Docs/`](Docs/) | Raspberry Pi setup, networking, Docker, monitoring, and security documentation |
| [`proxmox/`](proxmox/) | Dell hardware setup, Proxmox installation, and VM documentation as the lab grows |
| [`stacks/`](stacks/) | Docker service configurations |
| [`Diagrams/`](Diagrams/) | Homelab topology and architecture diagrams |
| [`Screenshots/`](Screenshots/) | Build and configuration screenshots |
| [`notes/`](notes/) | Project status and logbook |