## overview

## Overview

Setting up Windows Server is one area where I’ve wanted more hands-on practice since I started working in IT. That’s why I chose Windows Server 2025 for my first Proxmox VM. I wanted a lab where I could build a server from scratch and work through the issues that come up during setup. Building an AD/DC is much different than using it for password resets. 

I built the VM on `pve-main`, my Dell OptiPlex 3070 running Proxmox VE. The VM has 2 vCPUs, 8 GiB of RAM, and an 80 GiB virtual disk.

## Current status

Windows Server is installed and running. During setup, Windows couldn’t see the virtual disk until I loaded the VirtIO SCSI driver. I documented the VM settings, the driver I used, and how I verified the installation in the [installation guide](installation.md).

## Next steps

- [ ] Verify the VirtIO network driver and apply Windows updates.
- [ ] Set up an isolated lab network for the server and a Windows 11 client VM.
- [ ] Configure Active Directory Domain Services (AD DS) and DNS for a test domain.
- [ ] Join the Windows 11 VM to the domain and verify that a Group Policy setting applies.