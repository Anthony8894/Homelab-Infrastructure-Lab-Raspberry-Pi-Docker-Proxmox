# How I’m moving my homelab off the public internet

[1/1/2027]

I liked being able to open my Docker apps from anywhere. The problem was that giving myself a way in also gave everyone else a way to try. My goal is to keep my GitHub Pages site public and use Tailscale when I need to reach my Pi from outside my home network. I’m keeping the same domain for now.

## 1. How it worked before

When I opened an app like Homepage, Namecheap DNS gave my browser my home IP address. My ASUS router forwarded the request to my Raspberry Pi. Traefik read the app name in the request and sent it to the right Docker container.

```text
Browser → ASUS router → Traefik on pi-main → Docker app
          ports 80/443
```

![Old Namecheap DNS records before I removed the homelab entries](images/01-old-namecheap-dns.webp)

*Before cleanup. The named app records pointed to my home IP. The `@` records were for my public website, so I kept those.*

## 2. What I shut off

- I removed the two router rules that forwarded ports 80 and 443 to Traefik. The old public app links stopped opening when I tried them. I could still SSH into the Pi from home.
- I deleted the seven known DNS records for my homelab apps. DNS is the address book. Closing the port forwards is what shut off that route through the router. I still need to check for other routes.
- I turned on two-factor authentication on my Namecheap account using an authenticator app. Probably should’ve done that when I signed up. My bad.

![Namecheap two-factor authentication enabled with an authenticator app](images/02-namecheap-2fa.webp)

## 3. Why Cloudflare came up

My old Let’s Encrypt check used port 443 to prove I controlled the app names. After I closed that port on the router, I needed a different check if I wanted to keep HTTPS on those names. I tried a DNS check instead. The idea is that Traefik adds a temporary record in Cloudflare, and Let’s Encrypt reads it to verify the name. That check can work with the router ports closed.

I moved DNS hosting to Cloudflare by entering Cloudflare’s nameservers under **Custom DNS** in Namecheap. Namecheap still handles my domain registration, and GitHub Pages still hosts my website. I kept the website records and set them to **DNS only** in Cloudflare.

![Cloudflare nameservers entered in Namecheap under Custom DNS](images/03-cloudflare-nameservers.webp)

*This shows where I entered the nameservers. I checked the website separately after the switch and it still opened.*

## 4. Where I left off

I backed up Traefik’s configuration, switched it to the DNS check, and saved the Cloudflare API token in a separate file. Cloudflare still returned **Invalid access token**. Traefik also logged that some apps use an old certificate setup name (`letsencrypt`) while the new setup is named `myresolver`. The public website works. Trusted HTTPS for the private app names is still unfinished.

- [ ] Test Tailscale from outside my home network using one app first.
- [ ] Check UPnP and any remaining router rules. Verify the apps can’t be reached from the public internet.
- [ ] Set up MFA for my Tailscale sign-in.
- [ ] Come back to Cloudflare and Traefik certificates if I keep using my custom app names.

The main thing I learned is that shutting off public access and getting my old app names working privately are two different jobs. I could’ve done the first one, tested it, and tackled the names and certificates later.
