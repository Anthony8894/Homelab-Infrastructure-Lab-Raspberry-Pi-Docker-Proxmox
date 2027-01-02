# Homelab Migration Project

## Overview

1/1/2027

When I first got into homelabbing at the beginning of 2026, I thought it was so cool that I could open my Docker apps from anywhere. As long as I had internet, what could go wrong? I thought turning on a VPN every time I wanted to get to my own server was annoying and unnecessary. Then it clicked that if I could reach those services from the internet, other people could try to reach them too.

So I’m taking it back to square one. I want to use Tailscale when I need to get to my homelab away from home. My website can stay public since it’s hosted separately on GitHub Pages.

As for `anthonylearchive.com`, it’s still a work in progress. I want to turn it into a portfolio where I can share my projects and maybe throw in some food pics and random photos from my life. I’ll keep the current domain until I know the migration is working, then figure out what to rename it.

## What I did

- **Removed the Traefik port forwards.** I deleted the rules for ports 80 and 443 on my ASUS router. I tried my old app links afterward and they stopped opening. I could still SSH into the Raspberry Pi from home.
- **Cleaned up my Namecheap DNS records.** I removed the entries for Grafana, Uptime Kuma, Vaultwarden, and the other apps that pointed to my home IP. I kept the records for my GitHub Pages site.
- **Turned on 2FA for Namecheap.** Probably should’ve done that when I first signed up. My bad!
- **Moved DNS to Cloudflare.** I added my domain to Cloudflare and updated the nameservers in Namecheap. My domain is still registered with Namecheap, and my website still opens.
- **Tried a new way to get HTTPS certificates.** I created a Cloudflare API token so Traefik could use DNS to get certificates with the router ports closed. Cloudflare kept rejecting the token, so I’m leaving that part for later.

## What’s left

- [ ] Test Tailscale from outside my home network.
- [ ] Check UPnP and the remaining router rules, then verify my apps aren’t reachable from the internet.
- [ ] Set up MFA for the account I use to sign in to Tailscale. [Tailscale MFA docs](https://tailscale.com/docs/multifactor-auth)
- [ ] Revisit the HTTPS certificate issue if I decide to keep using my custom app names.

[Read the migration guide for the screenshots and setup details.](migration-guide.md)