# proxmox-homelab

A self-built, self-hosted infrastructure stack running on a refurbished Dell Precision T7610 with Proxmox VE — the lab that backs every other project in this GitHub profile.

## Why this exists

Every application I ship gets deployed here first: DNS filtering, media serving, reverse proxying, and application VMs. Running real services on real hardware is the fastest way to learn networking, virtualization, and Linux administration — and every outage becomes a story about diagnosis, not theory.

## Hardware

- Dell Precision T7610 (dual Xeon E5-2600v2, 64GB ECC RAM) running Proxmox VE
- TP-Link router at 192.168.1.1, Proxmox host at 192.168.1.50

## What runs here

| ID | Type | Service | Address | Role |
|----|------|---------|---------|------|
| CT 100 | LXC | Pi-hole | 192.168.1.60 | Network-wide DNS filtering / ad blocking |
| CT 101 | LXC | Jellyfin | 192.168.1.61 | Media server |
| CT 102 | LXC | Caddy | 192.168.1.62 | Reverse proxy + TLS termination |
| VM 110 | KVM | Docker media stack | — | Retired media workload, preserved as backup + config reference |
| VM 120 | KVM | Cheeseboard VTT | :3010 (via CT 102) | Full-stack app, public via DuckDNS + Caddy |
| VM 130 | KVM | Windows Server (stopped) | — | Staged for AD/GPO practice |
| VM 140 | KVM | Nextcloud | — | Self-hosted file sync/storage |
| CT 200 | LXC | (archived app) | — | Held capacity for future projects |

Network path for public traffic: DuckDNS -> Caddy (CT 102) -> VM 120.

## Skills demonstrated

- Virtualization: LXC containers vs. full VMs, resource allocation, snapshots/backups
- Networking: DNS/DHCP, host routing, reverse proxying, public exposure via dynamic DNS
- Linux administration: systemd services, package management, user/permission management
- Operations: backup discipline (tarball archives of retired workloads), restore drills

## Lessons learned

- LXC containers are cheap enough to dedicate per-service; reserve KVM for things that need a real kernel
- A single reverse proxy entrypoint (Caddy) makes TLS and public hosting trivial once it exists
- Backups of whole CTs as tarballs cost almost nothing and made a hardware migration painless

## Roadmap

- [ ] Windows Server VM: Active Directory, Group Policy, DNS/DHCP roles (enterprise homelab parity)
- [ ] PowerShell automation tasks against the domain

## Configs

The `configs/` directory holds the real Proxmox definitions scraped from the live host (LXC container configs, VM configs, and the host network `interfaces` file). SSH keys and personally identifying strings have been redacted from these copies — the live server is untouched. It's here so the infrastructure story is verifiable, not just claimed.
