# Proxmox VE Post-Install Setup

## Overview

After installing Proxmox VE on my Dell OptiPlex 3070, I configured the update repositories and checked for updates on `pve-main`. This guide documents that setup and shows how to update the host from the web interface or over SSH.

## Configure the update repositories

1. In the Proxmox web interface, select **pve-main → Updates → Repositories**.
2. Add the **No-Subscription** repository if it’s missing.
3. Disable the Enterprise repository entries and leave the Debian base and security repositories enabled.
4. Confirm that `pve-no-subscription` is enabled.

The no-subscription repository gives my homelab access to Proxmox updates without a paid subscription. The **No valid subscription** pop-up is a separate sign-in notice and can still appear after changing repositories.

![Proxmox update repository settings on pve-main](screenshots/proxmox-repositories.png)

## Check for updates in the web interface

On **pve-main → Updates**, click **Refresh** to check for available packages. If updates are listed, review them and click **Upgrade**. My first check reported that the host was already up to date.

If an update requires a reboot, plan for downtime for any running VMs. After the reboot, verify that the Proxmox dashboard is reachable again.

## Optional community script

While writing this guide, I came across the [PVE Post Install community script](https://community-scripts.org/scripts/post-pve-install). It offers prompts for configuring repositories, hiding the subscription pop-up, updating Proxmox, and rebooting.

The script runs with administrator privileges in **pve-main → Shell**. The host needs to be running, and its VMs can be shut down. Before running it, review the source and choose the options that fit your setup.

![PVE Post Install community script](screenshots/proxmox-post-install-script.png)

## Update over SSH

From PowerShell or Command Prompt, connect to the Proxmox host using an account with SSH access. Replace `username` and `proxmox-host` with your login and the host’s IP address or DNS name.

```powershell
ssh username@proxmox-host
```

Once connected, run the following on the Proxmox host with root privileges. `apt update` refreshes the package list. `apt full-upgrade` shows the proposed changes for review before applying them.

```bash
apt update
apt full-upgrade
```

Proxmox VE is based on Debian, so familiar Linux commands like `ls` and `cd` also work in the host shell.

![Proxmox update check over SSH](screenshots/proxmox-ssh-update.png)

## References

- [Proxmox VE Administration Guide](https://pve.proxmox.com/pve-docs/pve-admin-guide.html)
- [PVE Post Install community script](https://community-scripts.org/scripts/post-pve-install)