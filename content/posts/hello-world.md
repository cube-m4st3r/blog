+++
title = "Hello World: What's Running in My Homelab"
date = 2026-12-17T13:00:00+01:00
draft = false
tags = ["homelab", "self-hosting", "intro"]
description = "A quick tour of my homelab, why I'm starting this blog, and three things that broke this week."
ShowToc = true
weight = 1
+++

Hi, I'm Benjamin 👋

By day I work as a data engineer, mostly with Splunk, Ansible and CI/CD pipelines. By night (and on way too many weekends) I run a homelab that keeps getting bigger.

I got into this field without a formal IT apprenticeship, so most of what I know I learned the hard way: by building things, breaking them, and figuring out why.

## Why this blog?

Three reasons:

- **Writing forces me to actually understand things.** If I can't explain it, I don't really get it yet.
- **Future me needs notes.** Half of my debugging sessions end with "I've fixed this before, haven't I?"
- **Maybe it helps someone else.** If you're staring at the same weird error at 1 a.m., I hope you find a post here that saves you an hour.

I'll write about my homelab, self-hosting, automation, and general lessons from work. No company secrets, just the stuff I wish someone had told me earlier.

## A quick tour of the lab

Here's roughly what's running right now. Each part will probably get its own post at some point.

### The foundation

Everything starts on a **Proxmox** host. Most services run in containers on a dedicated services VM. I'm currently moving from Docker to **rootless Podman with Quadlets**, which turns containers into normal systemd services. It's cleaner, safer, and I've already learned a lot from it (see below 😅).

### DNS and internal HTTPS

- **Technitium DNS** handles my internal zone and blocks ads network-wide. It also blocks a few apps that like to eat my free time. (e.g. TikTok & Instagram)
- An internal **Caddy** reverse proxy gets a wildcard certificate through a Cloudflare DNS challenge. Every internal service gets a real HTTPS URL, and none of them need to be reachable from the internet.
- **Tailscale** connects my machines privately, wherever they are.

### Getting things to the outside world

- **Web services** go out through a **Cloudflare Tunnel**, with **Authentik** in front for single sign-on.
- **Game servers** are a different story. I host a modded Minecraft server for my friends, managed with **AMP**. Players connect through a small VPS running **Pangolin**, which tunnels the raw TCP and UDP traffic back home. A **Velocity** proxy in front even handles proximity voice chat. The best part: no open ports on my home router.

### Security

**CrowdSec** watches the logs of everything that faces the internet. I run one central API at home, with agents on the exposed machines. Bad IPs get blocked in two places: by a firewall bouncer on the VPS, and directly at Cloudflare's edge through a Worker bouncer. On top of that, the community blocklist keeps thousands of known bad actors out before they even try.

### Backups and monitoring

- **Zerobyte** (a nice web UI for restic) backs up every machine through a read-only SFTP user. Databases get dumped by a cron job first, so the backup never copies a database mid-write.
- **Healthchecks** watches those cron jobs. Every job pings it when it's done. If a ping doesn't arrive, I get an alert. Silence is the alarm.
- **Uptime Kuma** checks everything internal & external: machines, DNS, web services, the Minecraft server and the databases.
- **UptimeRobot** checks a few key services from the outside. If my whole homelab goes down, Uptime Kuma goes down with it, so something outside has to notice. Basically, it watches the watcher.

And this blog? It's built with **Hugo** and hosted on **Cloudflare**, not in the lab. That's on purpose, but that's a story for another post.

## Three things that broke this week

No homelab tour is honest without a few failures. Here are my favorites from this week.

### 1. My backup setup broke TLS

To back up my VPS, I gave the backup user read access through Linux ACLs. Everything worked fine, until I restarted Traefik.

Traefik refused to load its certificate file. The ACL made the file look like it had `640` permissions, and Traefik only accepts `600` for that file. No certificate file, no certificates, no HTTPS.

**Lesson:** Some tools check file permissions very strictly. Keep secrets out of broad ACLs, and test a restart after changing permissions, not just the backup.

### 2. A rootless container couldn't reach its own host

My backup container needed to connect to an SFTP server on the same machine. Using the machine's LAN IP gave me `connection reset by peer`, and the SSH logs showed nothing at all.

With rootless Podman's default networking, the container gets a copy of the host's IP address. So connecting to that IP lands back inside the container itself.

**Lesson:** Inside a rootless container, the host is reachable as `host.containers.internal`, not by its own IP.

### 3. Ping: "Operation not permitted"

Uptime Kuma's ping monitors all failed. Running `ping` inside the container failed immediately with `Operation not permitted`.

Newer Podman versions no longer give containers the `NET_RAW` capability by default, and `ping` needs it. The fix was one line in the Quadlet file:

```ini
AddCapability=NET_RAW
```

**Bonus lesson:** Quadlet splits values at spaces. My first attempt at a fix with `Sysctl=... 0 2147483647` stopped the container from starting at all, because the space split the value in two. Always check `journalctl` before guessing again.

## What's next

- **A planned maintenance window** with SSH hardening and upgrades for everything that's been waiting. Yes, I announced it to my friends. Yes, they made fun of me for taking it so seriously.
- **Homelab as code:** I'm working on publishing my setup on GitHub, with Ansible and Podman Quadlets.
- **Deep dives** into the pieces above, starting with whatever breaks next.

If you want to follow along, you can find me on [Bluesky](https://bsky.app/profile/cubem4st3r.bsky.social) or [GitHub](https://github.com/cube-m4st3r). Thanks for reading!
