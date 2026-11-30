# Raspberry Pi Infrastructure Lab

I started this lab to get hands-on experience managing Linux servers and keeping self-hosted services running over time. I use two Raspberry Pi 5s to practice deploying containers, setting up remote access, monitoring services, and troubleshooting changes. I document what I configured, how I tested it, and what I learned when something broke.

The Raspberry Pis host my Docker services. The Dell OptiPlex 3070 is my separate virtualization host for building and testing virtual machines. See the [Proxmox lab](../proxmox/) for that setup.

## Hardware and host roles

| Host | Hardware | Role |
| --- | --- | --- |
| `pi-main` | Raspberry Pi 5, 8 GB RAM | Primary Docker host for applications, monitoring, and the reverse proxy |
| `pi-worker1` | Raspberry Pi 5, 4 GB RAM | Secondary Docker host used for testing and managed through Portainer Agent |

Both Pis run Ubuntu Server 24.04 LTS on ARM64. I originally experimented with Docker Swarm across both nodes. I later moved the core services back to Docker Compose on `pi-main`, and the Swarm notes document that earlier setup.

## What I’ve documented

| Area | Topics |
| --- | --- |
| Linux setup and hardening | Ubuntu Server setup, SSH key authentication, and host firewall configuration |
| Networking and access | Tailscale for remote administration and Traefik for routing requests to services |
| Containers | Docker setup, Portainer management, and my two-node Docker Swarm experiment |
| Monitoring | Prometheus for collecting metrics, Grafana for dashboards, Node Exporter for host metrics, and Uptime Kuma for availability checks |
| Self-hosted services | Homepage as a starting point for accessing services, Nextcloud for file access, and Vaultwarden for password management |
| File sharing | Samba setup and testing access through group permissions |

## What I’m learning

- Administer Ubuntu Server and troubleshoot services through logs, metrics, and configuration checks.
- Manage container updates, networking, and persistent data with Docker Compose.
- Understand how DNS, reverse proxies, and remote access work together when a service is reachable from one device but unavailable from another.
- Write documentation that someone else could use to repeat a setup or verify a change.