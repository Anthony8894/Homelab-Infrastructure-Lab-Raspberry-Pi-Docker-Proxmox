# Installing Windows 11 Pro on DL-FRONTDESK-01

## Overview

This document shows how I installed Windows 11 Pro on `DL-FRONTDESK-01` in Proxmox. This VM acts as the front-desk computer for my Microsoft 365 Dental Lab.

## 1. Download and upload the ISO

I downloaded the x64 ISO from the [Microsoft Windows 11 download page](https://www.microsoft.com/en-us/software-download/windows11). I also reused the `virtio-win.iso` I already had for my Windows Server 2025 VM.

**Screenshot 1**

In Proxmox, I went to **pve-main → local → ISO Images → Upload** and uploaded the Windows 11 ISO. Then I clicked **Create VM** in the top-right corner.

## 2. Create the VM

**Screenshot 2**

On the **General** tab, I used `pve-main` as the node and named the VM `DL-FRONTDESK-01`.

**Screenshot 3**

On the **OS** tab, I selected the Windows 11 ISO and attached the VirtIO ISO as an additional CD/DVD drive so I could load the drivers during setup.

**Screenshot 4**

On the **System** tab, I made sure the VM had TPM 2.0 enabled. I chose the rest of the settings based on what made sense for my Proxmox setup.

**Screenshot 5**

The summary in this screenshot shows the CPU, memory, disk, and other settings I used for this VM.

## 3. Install Windows 11 Pro

**Screenshot 6**

I started the VM and booted from the Windows 11 installer ISO. If the boot manager comes up, select the virtual CD/DVD drive that contains the Windows installer. When Setup asked which edition to install, I chose **Windows 11 Pro**.

**Screenshot 7**

At the screen where Windows asks where to install, I clicked **Load driver** and browsed to the Windows 11 storage driver on the VirtIO ISO. For a VirtIO SCSI disk, that folder is `vioscsi\w11\amd64`. After loading the driver, I selected the VM’s disk and continued the installation.

## 4. Finish setup and install the network driver

During the initial Windows setup (OOBE), the VM didn't have network access yet. On the Windows build I used, I pressed **Shift + F10** to open Command Prompt and ran `OOBE\BYPASSNRO`. After the VM restarted, I selected **I don't have internet** and finished setup offline. This option depends on the Windows build.

**Screenshot 8**

Once I reached the desktop, I opened **Device Manager**, right-clicked **Ethernet Controller**, and selected **Update driver**. I chose **Browse my computer for drivers** and pointed it to `NetKVM\w11\amd64` on the VirtIO ISO. That installed the virtual network adapter driver and gave the VM network access.

## 5. Check for Windows updates

**Screenshot 9**

After getting the VM online, the last step is to open **Settings → Windows Update** and check for updates. Install what's available and restart if Windows asks.

## References

I set up `DL-FRONTDESK-01` to act as the front-desk workstation in my Microsoft 365 Dental Lab. After installing Windows, I joined the VM to Microsoft Entra ID. I documented that part in my [M365 Dental Lab repo](https://github.com/Anthony8894/M365-Dental-Lab).