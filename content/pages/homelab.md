---
title: "Homelab"
aliases:
  - /homelab/
date: 2026-12-01
draft: false
---

## What is a homelab anyway?
A homelab is a server setup you have at home. Generally you use it to host some services, store files and to play with. My current homelab is split between two machines, both living in the same rack. It used to be just the one, but I grew out of that system's RAM and with prices being what they are these days, it was cheaper to just get a second system instead of upgrading two 8 gig sticks to two 16 gig ones. It wasn't even close. 

## Romulus
This is my main system, rather pompously named after the brother who founded Rome, according to myth. This system was built with power usage in mind. Power is expensive and this thing is expected to run 24/7. 

### Specs
- Intel Celeron N5105
- 16 GB RAM
- Intel UHD Graphics (integrated)
- 3x 16 TB Seagate HDD in a ZFS storage pool, RAIDZ1. This holds my _stuff_.
- 1x 512 GB Intenso SSD as SLOG (ZFS Intent Log) for that pool. It speeds up sync writes.
- 2x 500 GB WD Blue SN570 NVMe in a ZFS mirror. These hold the OS and all VM/container disks.
- 1x 250 GB Samsung 850 EVO SSD. Storage for backups.
- 1x 128 GB SK hynix SATA SSD. For play.

Had I known prices we're going to soar like they did, I'd have stuck 32 GB RAM and one more HDD in there.

### Services
This system runs Proxmox VE, with the following services on top:

- *arr suite
- Tidarr & Seerr
- Jellyfin
- Navidrome
- SABnzbd & qBittorrent
- Immich
- RomM
- Pi-hole
- WireGuard
- Nginx Proxy Manager
- Proxmox Backup Server
- Docker, for testing and small services

## Remus
The other brother. This system is used to manage my home. I don't have any serious smart home stuff as I do not trust that stuff at all. All I have is smart lights and plugs to turn stuff off and on. I do have a security camera system I inherited from the guy I bought the house from. I switched from his proprietary Hikvision system to Frigate. Anyway, this was a simple OptiPlex 3050 Micro bought for 100 euros to either serve as a media center near the TV or as a plaything. It ended up better used, though. 

### Specs
- Intel Core i3-7100T
- 8 GB RAM
- Intel HD Graphics 630
- Samsung 980 1TB NVMe. For the OS. I had this lying around, it is overkill.
- Samsung 860 EVO 1TB SATA SSD. To store CCTV footage.

### Services
This system runs Home Assistant OS, with:

- Home Assistant, with ZHA for the Zigbee lights
- ESPHome
- Frigate
- Mosquitto (MQTT), for Frigate

If it wasn't such a hassle, I'd also move the Pi-hole here. It'd make more sense. Alas—like I said—hassle.