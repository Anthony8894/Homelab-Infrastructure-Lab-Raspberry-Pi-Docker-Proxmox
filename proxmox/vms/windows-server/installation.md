# Installing Windows Server 2025 on Proxmox

This guide documents how I installed my first Windows Server VM on `pve-main` and resolved a missing disk in Windows Setup.

## 1. Upload the installation media

In the Proxmox web interface, I opened **local (pve-main) → ISO Images → Upload** and uploaded both files:

- [Windows Server 2025 Evaluation ISO](https://www.microsoft.com/en-us/evalcenter/download-windows-server-2025)
- [VirtIO Windows driver ISO](https://fedorapeople.org/groups/virt/virtio-win/direct-downloads/), version `0.1.302` for this build

The Windows Server ISO starts Windows Setup. The VirtIO ISO contains the storage and network drivers for the VM.

## 2. Create the VM

| Setting | Value used |
| --- | --- |
| Host | `pve-main` |
| VM name and ID | `windows-server-test` (100) |
| Machine type | `q35` |
| BIOS | OVMF (UEFI) |
| EFI disk and TPM | EFI disk attached and TPM 2.0 enabled |
| CPU | 1 socket, 2 cores, `x86-64-v2-AES` |
| Memory | 8 GiB |
| System disk | 80 GiB on `local-lvm`, attached as `scsi0` |
| SCSI controller | VirtIO SCSI single |
| Network | VirtIO adapter on `vmbr0` for initial setup |
| CD/DVD drives | Windows Server ISO on `ide2` and VirtIO ISO on `ide0` |

I started the VM, opened **Console**, and booted from the Windows Server ISO. In Windows Setup, I selected the evaluation image with **Desktop Experience**.

## 3. Load the storage driver

When Windows Setup asked where to install Windows, the drive list was empty. I checked the VM hardware in Proxmox and confirmed that the 80 GiB disk was attached as `scsi0`. Windows Setup needed the driver for the VirtIO SCSI controller.

1. In Windows Setup, I selected **Load driver → Browse**.
2. On the VirtIO CD, I opened `vioscsi\2k25\amd64`.
3. I selected **Red Hat VirtIO SCSI pass-through controller** and clicked **Install**.
4. The 80 GiB disk appeared. I selected it and continued with Windows Setup.

<!-- Optional screenshot: The 80 GiB disk visible after loading the driver. -->

## 4. Verify the installation

I confirmed that Windows Server was running in the Proxmox VM. I also tested opening the Proxmox web interface remotely over Tailscale on port `8006`.

Once Windows boots from `scsi0`, the Windows installer ISO can be ejected under **Hardware → CD/DVD Drive (`ide2`) → Edit → Do not use any media**. Keep the VirtIO ISO attached until the remaining drivers are installed, then eject it the same way from `ide0`.

<!-- Optional screenshot: Windows Server running in the Proxmox console. -->

[Back to the VM overview](README.md)