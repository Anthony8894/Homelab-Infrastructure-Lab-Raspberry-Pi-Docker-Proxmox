# Modded Minecraft Server on Proxmox

## Overview

I’ve wanted to host my own Minecraft server since I was a kid. Some of my favorite memories were playing with friends on a private server, and I always wanted to run one of my own. Now that I have more hands-on IT experience and a Proxmox host, I’m finally giving it a shot.

I want my friends to be able to join a modded world together. I’m using the project to learn how to run a Linux server, control who can connect, isolate a workload from my home network, and recover the world if an update or mod change goes wrong.

## Project plan

This is a working document. I’ll update it as I build the server and verify what works.

| Item | Current plan |
| --- | --- |
| Proxmox host | `pve-main`, my Dell OptiPlex 3070 with 32 GB RAM and a 500 GB NVMe SSD |
| Guest OS | Ubuntu Server LTS, which builds on what I’ve learned from managing my Raspberry Pis |
| Game | Minecraft Java Edition |
| Main mod | Book of Dragons. I’ll confirm the exact release, Minecraft version, mod loader, and Java version before installing. |
| Players | Up to 8–10 friends. I’ll start with a smaller group and see how the server handles the mods and larger map. |
| World | Start with a test world. Add map packs and other mods after the base setup is stable. |

I like that I can try different mods as the server evolves. I’ll back up the world before adding, removing, or updating mods, since those changes can affect an existing save.

## Security and player access

- Run the game in a dedicated VM on an isolated network. Use firewall rules to block the Minecraft VM from reaching my home devices and homelab management interfaces.
- Share the Minecraft VM with invited friends through Tailscale. Limit player access to the Minecraft game port (`25565/TCP`) and keep that port unforwarded on the ASUS router.
- Keep Minecraft account authentication enabled and use the in-game allowlist. Use the Proxmox console for administration and run the Minecraft server under a dedicated Linux user.
- Before inviting the group, test with one friend from outside my home network. Verify that they can join the game and that they can’t reach SSH or the Proxmox dashboard through their shared access.

## Build checklist

- [ ] Confirm the Book of Dragons release and record the required versions.
- [ ] Create the Ubuntu Server VM and set up network isolation.
- [ ] Install the server and test it with a small world.
- [ ] Configure Tailscale access and test it with one friend.
- [ ] Back up the world and server configuration, then restore them to a test instance.
- [ ] Try the larger map and monitor CPU usage, memory, and server tick performance before inviting more players.

Once the build is repeatable, I’ll document the installation steps and firewall tests in this folder.