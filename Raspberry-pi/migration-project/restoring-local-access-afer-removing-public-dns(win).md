# Restoring Local Access After Removing Public DNS

## Overview

After removing public access to my homelab services, I realized that I could no longer access my applications using their original domain names, even when connected to my home network.

During the migration, I removed the public DNS records that previously pointed to my home IP address. I also removed the HTTP and HTTPS port forwarding rules from my ASUS router.

Although this reduced my public attack surface, it introduced another problem. My devices no longer knew which IP address to use when accessing my services through their domain names.

I still needed access to my password manager, Vaultwarden, so I decided to implement a temporary solution that would allow me to access it from my Windows computer while connected to my local network.

## Previous Configuration

My original setup consisted of Namecheap DNS and Traefik.

```text
Client
  ↓
Public DNS (Namecheap)
  ↓
Public IP Address
  ↓
ASUS Router (Port Forwarding)
  ↓
Traefik
  ↓
Docker Container
```

Namecheap DNS resolved my domain names to my public IP address, while Traefik routed incoming requests to the appropriate Docker containers.

Removing the public DNS records meant that this method of accessing my services would no longer work.

## Troubleshooting

### Step 1 — Verify the Docker containers

Before making any configuration changes, I wanted to verify that Traefik and my application containers were still running.

```bash
docker ps
```

This command lists all running Docker containers.

Although it does not guarantee that an application is functioning correctly, it provides a good starting point for troubleshooting.

### Step 2 — Identify the server's local IP address

```bash
ip -4 addr show eth0
```

This confirmed the IPv4 address assigned to my Raspberry Pi's Ethernet interface.

My Raspberry Pi's local IP address was `192.168.50.199`.

### Step 3 — Test Traefik without relying on DNS

To determine whether the issue was related to DNS or Traefik, I ran the following command:

```bash
curl -kI --resolve vaultwarden.anthonylearchive.com:443:192.168.50.199 https://vaultwarden.anthonylearchive.com
```

This command temporarily bypasses normal DNS resolution and directs the request straight to my Raspberry Pi while retaining the hostname that Traefik expects.

| Parameter | Purpose |
|---|---|
| `curl` | Sends a request to a web server |
| `-k` | Skips HTTPS certificate validation for troubleshooting |
| `-I` | Requests HTTP response headers |
| `--resolve` | Manually maps a hostname and port to an IP address |
| `443` | The HTTPS port |
| `192.168.50.199` | My Raspberry Pi's local IP address |

**Note:** The `-k` parameter was used for diagnostic purposes only. It should not be used as a permanent workaround for certificate issues.

### Step 4 — Review the HTTP response

The command returned the following:

```text
HTTP/2 200
```

This confirmed that Traefik successfully routed the request to Vaultwarden and that the application responded.

Other possible responses include:

| Response | Potential meaning |
|---|---|
| HTTP 200 | Successful request |
| HTTP 401 | Authentication required |
| HTTP 404 | Possible routing or resource issue |
| HTTP 502 | Possible backend application issue |
| Connection refused | Possible listener or service issue |

## Root Cause

Based on my troubleshooting, the issue was related to DNS resolution rather than a failure of Traefik or Vaultwarden.

Removing my public DNS records left my devices without a working DNS mapping for my service hostnames.

Traefik could still route requests correctly, provided that the request reached the server with the expected hostname.

## Temporary Solution — Windows Hosts File

### Step 1 — Open the hosts file

I opened Notepad as an administrator and navigated to the following directory:

```text
C:\Windows\System32\drivers\etc\
```

Since the hosts file does not have a file extension, I changed the file type filter in Notepad to **All Files**.

I then opened the `hosts` file.

### Step 2 — Add a local hostname mapping

At the bottom of the file, I added the following entry:

```text
192.168.50.199 vaultwarden.anthonylearchive.com
```

![winhost](/Screenshots/migration/winhost.png)

This tells my Windows computer to resolve the specified domain name directly to my Raspberry Pi's private IP address.

### Step 3 — Flush the DNS cache

After saving the file, I opened PowerShell and ran:

```powershell
ipconfig /flushdns
```

This clears the Windows DNS resolver cache.

## Verification

After completing these steps, I was able to access Vaultwarden using its original domain name again from my Windows computer.

My temporary configuration now works as follows:

```text
Windows Computer
       ↓
Local Hosts File
       ↓
192.168.50.199
       ↓
Traefik
       ↓
Vaultwarden
```

I did not need to restore public DNS records, reopen router ports, or redeploy any Docker containers.

## Limitations

Although this solution worked, it only applies to the Windows computer on which I modified the hosts file.

Other devices, such as my MacBook and iPhone, do not automatically receive these hostname mappings.

This is not a practical long-term solution because I use multiple devices to access my homelab.

## Planned Permanent Solution

My next goal is to implement a centralized local DNS server using Pi-hole.

Instead of manually editing the hosts file on every computer, I plan to configure my ASUS router to distribute the local DNS server address through DHCP.

### Implementation Checklist

- [ ] Reserve a permanent IP address for the Raspberry Pi.
- [ ] Deploy Pi-hole.
- [ ] Configure local DNS records for my applications.
- [ ] Test DNS resolution from one device.
- [ ] Configure DHCP to distribute the local DNS server address.
- [ ] Verify access from multiple devices.
- [ ] Remove the temporary Windows hosts file entry.
- [ ] Verify trusted HTTPS certificates.
- [ ] Consider deploying a secondary DNS server for redundancy.

## What I Learned

- DNS resolution and reverse proxy routing are two separate functions.
- Traefik does not automatically resolve domain names to IP addresses.
- Removing DNS records does not, by itself, prevent someone from connecting directly to a publicly exposed server.
- A running Docker container does not necessarily mean the application is functioning correctly.
- The `curl --resolve` option is useful for isolating DNS-related issues.
- The Windows hosts file can be used as a temporary local DNS override.
- Centralized DNS is more scalable than maintaining individual hosts files across multiple devices.

This troubleshooting experience helped me better understand how DNS, IP addressing, reverse proxies, and application availability work together within my homelab.