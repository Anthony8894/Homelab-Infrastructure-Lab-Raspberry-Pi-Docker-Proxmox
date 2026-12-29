# Wireshark

## Overview

Wireshark is a network protocol analyzer that allows me to capture and inspect network traffic. I am using it in my homelab to better understand how devices communicate and to improve my network troubleshooting skills.

## Lab Environment

I will use Wireshark on my MacBook to analyze traffic between my computer and the services hosted on my Raspberry Pis.

## What I Want to Learn

- Identify source and destination IP addresses and ports.
- Understand the TCP three-way handshake.
- Observe DNS queries and responses.
- Analyze connections to my self-hosted services.

## Useful Display Filters

| Filter | Purpose |
| --- | --- |
| `tcp` | Displays TCP traffic. |
| `dns` | Displays DNS traffic. |
| `tls` | Displays traffic identified as TLS. |
| `tcp.port == 443` | Displays TCP traffic using port 443. |

## First Lab Exercise

Start a packet capture on the MacBook, open a fresh HTTPS connection to a self-hosted service through Traefik, and stop the capture. Identify the connection and look for the TCP and TLS handshakes. Record what I observe.

## Findings

*To be added after completing the lab exercise.*
