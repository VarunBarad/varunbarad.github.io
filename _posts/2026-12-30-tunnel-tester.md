---
tags:
  - post
layout: post
title: "Is my Cloudflare Tunnel slowing down my NAS?"
summary: "I was not sure if accessing my local NAS over a Cloudflare Tunnel from my local network still went over the Internet or if it somehow figured out the local connection"
date: 2026-12-31T00:44:00+0530
categories:
  - "miscellaneous"
  - "programming"
  - "project"
---

> This is coming to my mind just before I am hitting publish on post. But another way could be to try and see if a VPN service like Tailscale can help me achieve my goals here. That is for later, for now read about this adventure.

I have a NAS at my home which I connect to using a Cloudflare tunnel when I am outside the home. But I use the local NAS IP to connect directly over the local network when at home, since my home internet connection has barely more than abysmal download/upload speeds.

I wanted to see if I can continue using the tunnel connection when at home without being bottle-necked by my internet connection's speed. Having it go through the same address would help me with not having to switch. Also, having it go through the CF tunnel always ensures that I get HTTPS even when at home. Granted that the encryption part of it is not that necessary since I am on trusted network, it is useful to keep the browser happily operating in a secure context.

I built (I asked an LLM to build it) a small utility (called [tunnel-tester](https://github.com/VarunBarad/tunnel-tester)) which I can host on my NAS to test my upload/download speeds and connection between my browser and the NAS. Then I used that to test the transfer speeds in different scenarios.

## What it does

Tunnel tester is a single web page, served by a tiny Node server that runs in a container on the NAS. You open it in a browser and press one button. It then measures:

- **Ping** to the NAS.
- **Download** speed from the NAS to the browser.
- **Upload** speed from the browser to the NAS.
- **Internet upload** speed from the browser to `speed.cloudflare.com`, with the NAS not involved at all.
- **Routing datacenter** in case of connecting through Cloudflare Tunnel.

## What I found

I ran the test five times each for four different scenarios:

1. Connecting directly to NAS over local network, no Cloudflare Warp connection
2. Connecting to NAS over Cloudflare Tunnel, no Cloudflare Warp connection
3. Connecting directly to NAS over local network via Cloudflare Warp
4. Connecting to NAS over Cloudflare Tunnel via Cloudflare Warp

As expected, when accessing through Cloudflare tunnel our request goes through the Internet and comes back to our network from outside. Which makes my home's internet connection speed the bottleneck.

I was thinking that maybe using the Cloudflare Warp connection would change things because then both ends of the connection are controlled by Cloudflare software. Thus, they might be able to find the direct path. But alas, all it got me was a closer Cloudflare Data center (Mumbai instead of Singapore). All the testing data is included below.

| Ping (in ms) | Download from NAS (in Mbps) | Upload to NAS (in Mbps) | Internet upload, no NAS (in Mbps) |
|---:|---:|---:|---:|
| 3 | 538 | 576 | 4.5 |
| 3 | 535 | 675 | 4.8 |
| 4 | 593 | 705 | 4.8 |
| 3 | 606 | 703 | 4.9 |
| 3 | 601 | 622 | 4.8 |
[Table 1: Connecting directly to NAS, no Cloudflare Warp involved]

| Ping (in ms) | Download from NAS (in Mbps) | Upload to NAS (in Mbps) | Internet upload, no NAS (in Mbps) | Routed via |
|---:|---:|---:|---:|:---:|
| 192 | 4.6 | 2.7 | 4.2 | SIN |
| 175 | 4.7 | 2.9 | 4.4 | SIN |
| 176 | 4.1 | 2.2 | 4.2 | SIN |
| 273 | 5.1 | 1.3 | 4.7 | SIN |
| 188 | 2.6 | 2.2 | 4.3 | SIN |
[Table 2: Connecting to NAS over the Cloudflare tunnel, no Cloudflare Warp involved]

| Ping (in ms) | Download from NAS (in Mbps) | Upload to NAS (in Mbps) | Internet upload, no NAS (in Mbps) | Routed via |
|---:|---:|---:|---:|:---:|
| 85 | 4.7 | 1.6 | 4.3 | BOM |
| 88 | 4.4 | 2.6 | 4.4 | BOM |
| 85 | 4.7 | 2.1 | 4.1 | BOM |
| 90 | 4.4 | 2.5 | 4.3 | BOM |
| 90 | 4.3 | 2.7 | 4.0 | BOM |
[Table 3: Connecting to NAS over the Cloudflare tunnel via Cloudflare Warp]

| Ping (in ms) | Download from NAS (in Mbps) | Upload to NAS (in Mbps) | Internet upload, no NAS (in Mbps) |
|---:|---:|---:|---:|
| 3 | 627 | 704 | 4.4 |
| 4 | 657 | 713 | 4.4 |
| 3 | 623 | 691 | 4.4 |
| 3 | 640 | 658 | 4.4 |
| 4 | 651 | 656 | 4.3 |
[Table 4: Connecting directly to NAS via Cloudflare Warp]

## What else/more I can do

The tunnel and warp combination was not enough to automatically take the local shortcut. There are some other shenanigans I can do to make this work, but these are for some other time.

1. A local DNS override that points the hostname to the NAS's IP address. You can do it either via your computer's "hosts" file or at your router level. But if any place in your DNS chain is configured to bypass that DNS provider then it won't help you.
2. A reverse proxy on the NAS (Caddy, nginx or similar) that serves that hostname on the ports for services you need to use with your NAS. Serving HTTPS on port 443 would also require a valid certificate. I prefer to use Caddy for this, there is also nginx and some other popular options.
