# Proxmox on a Dell OptiPlex 3070

**Start date: November 25, 2026**

## Overview

I’d been meaning to learn virtualization for a while. I originally planned to expand my Raspberry Pi setup, but when I found a used Dell OptiPlex 3070, I decided to give Proxmox a try. The Dell came without RAM or storage, so I reused two memory sticks I already had and bought a 500 GB NVMe SSD.

## Specs

- Dell OptiPlex 3070
- Intel Core i5-9500T
- Two 16 GB DDR4 modules installed
- 500 GB SanDisk M.2 NVMe SSD

Proxmox reported 15.43 GiB of usable RAM after installation. I’m still checking why the system only sees about half of the installed memory.

<!-- Add a screenshot of the Proxmox node summary here. -->

## Installation

I downloaded the Proxmox VE ISO from the official website and flashed it to a USB drive with balenaEtcher.

<!-- Add a screenshot of balenaEtcher here. -->

After installing the RAM and SSD, I went into the Dell’s BIOS, enabled virtualization, and turned off Secure Boot. I booted from the USB, selected the NVMe SSD, and configured the hostname (`pve-main`), a static LAN IP, and the root password.

Once the installation finished, I booted from the SSD and signed in to the Proxmox web interface from my main PC.

## Plan

My first VM will run Ubuntu Server. I’ll use it to practice setting up VMs, configuring their networking, and testing backups and restores. As I add more VMs, I’ll document what each one does and explore how additional servers and test clients could support my M365 Dental Lab.