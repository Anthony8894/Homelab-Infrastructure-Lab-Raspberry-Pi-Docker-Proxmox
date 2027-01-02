# Traefik Reverse Proxy and Private Access

## Overview

Traefik is a reverse proxy that I run on my main Raspberry Pi (`pi-main`). It routes requests to different Docker containers based on the hostname requested.

Instead of remembering an IP address and port number for every application, I can access my services using individual subdomains. Traefik also handles HTTPS connections and TLS certificates.

## Infrastructure

| Component | Purpose |
| --- | --- |
| Raspberry Pi (pi-main) | Hosts Traefik and Docker services |
| Docker Compose | Defines and manages containers |
| Namecheap | Manages public DNS records |
| ASUS router | Forwards incoming connections to pi-main |
| Traefik | Routes requests to the appropriate container |
| Let's Encrypt | Provides TLS certificates for HTTPS |

## How the reverse proxy is set up

The diagram represents my previously configured public access architecture.

```mermaid
flowchart TD
    Client["Client browser"]
    DNS["Namecheap DNS"]
    Router["ASUS router"]
    subgraph Pi["pi-main — Raspberry Pi"]
        Traefik["Traefik reverse proxy"]
        subgraph Network["Docker network: proxy"]
            VW["Vaultwarden"]
            GF["Grafana"]
            HP["Homepage"]
        end
        Traefik --> VW
        Traefik --> GF
        Traefik --> HP
    end
    Client -. DNS lookup .-> DNS
    DNS -. Public IP address .-> Client
    Client -->|HTTP / HTTPS| Router
    Router -->|TCP 80 / 443| Traefik
```

For example, when I visit `vaultwarden.anthonylearchive.com`:

1. DNS resolves the hostname to my home's public IP address.
2. My ASUS router forwards the incoming connection to the Raspberry Pi.
3. Traefik handles the HTTPS connection and matches the requested hostname to a routing rule.
4. Traefik forwards the request to the Vaultwarden container through the Docker network.

Other applications, such as Grafana, Homepage, Dozzle and Uptime Kuma, can use the same reverse proxy with their own hostnames.

Traefik is installed and routing successfully. The public DNS records and port forwarding rules represent the documented original setup and still need to be verified before making changes.

## Docker networking and routing

Traefik and its backend containers use a shared Docker network named `proxy`.

Docker labels tell Traefik which hostname belongs to an application and which internal container port it should use. The application does not need its own publicly forwarded port.

This is a simplified example of how an application could be configured through Docker Compose. It is not an export of my live configuration.

```yaml
services:
  example:
    image: nginx
    networks:
      - proxy
    labels:
      - "traefik.enable=true"
      - "traefik.http.routers.example.rule=Host(`example.anthonylearchive.com`)"
      - "traefik.http.routers.example.entrypoints=websecure"
      - "traefik.http.routers.example.tls.certresolver=myresolver"
      - "traefik.http.services.example.loadbalancer.server.port=80"

networks:
  proxy:
    external: true
```

| Configuration | Purpose |
| --- | --- |
| Host rule | Matches the requested hostname |
| Entry point | Determines where Traefik accepts connections |
| Certificate resolver | Manages TLS certificates |
| Backend port | Identifies the port inside the application container |
| Proxy network | Allows Traefik to communicate with the container |

## Planned improvement — private access

I plan to change my website's domain and separate the public website from my private homelab services. Applications such as Vaultwarden and Grafana should only be accessible through my local network or authorized Tailscale connections.

```mermaid
flowchart TD
    Public["Internet users"] --> Website["Public website"]
    Devices["Authorized personal devices"] --> VPN["Tailscale"]
    LAN["Home network"] --> Private["Private access"]
    VPN --> Private
    Private --> Services["Homelab services"]
```

Traefik can remain installed for internal routing. The final private HTTPS and DNS configuration will be documented after implementation and testing.

**Status:** Planned. Public access has not yet been confirmed as removed. 12/29/2026


## Previous Implementations

- [Initial Traefik Reverse Proxy Setup](../../Raspberry-pi/Docs/06-Reverse_Proxy.md)
- [Public Reverse Proxy Implementation](../../Raspberry-pi/Docs/07-Public_Reverse_Proxy.md)

These documents cover the original installation, configuration, troubleshooting, and previous public access architecture of my homelab and services.
