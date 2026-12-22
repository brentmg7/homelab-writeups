# Homelab Overview

**Status:** Living document, updated as the lab changes.
**Focus:** a segmented home network, self-hosted services, virtualization for security practice, and supporting a mixed-OS household.

## Purpose

- **Learn by running real infrastructure:** networking, VLANs, VPN, self-hosting and multi-OS support on equipment that people in my house rely on every day.
- **Security practice:** a Kali Linux VM for offensive-security labs, plus a segmented network that limits the damage any one device can do.
- **Own my data:** photos and media hosted at home instead of in someone else's cloud.

## Network hardware (UniFi stack)

Core gear lives in an enclosed **9U rack**. Edge switches sit at their points of use.

| Device | Role |
|---|---|
| UniFi Cloud Gateway Max | Gateway, firewall, inter-VLAN routing, WireGuard VPN server |
| USW Pro Max 16 | Core switch |
| USW Pro 8 PoE | PoE distribution (access points, cameras) |
| USW Ultra | Edge switch |
| 3× USW Flex Mini | Edge switches at desks / entertainment areas |
| U7 Pro | Main Wi-Fi 7 access point |
| 2× U7 Pro Wall | In-wall Wi-Fi 7 access points for room coverage |
| 2× G5 Pro | Cameras (UniFi Protect) |
| UniFi 2U UPS | Battery backup for the rack |
| UniFi Travel Router (long-range) | Secure connectivity when away from home |

### Logical layout

```
                 Internet
                    │
          ┌─────────┴──────────┐
          │ Cloud Gateway Max  │  firewall · VLAN routing · WireGuard
          └─────────┬──────────┘
                    │
           ┌────────┴────────┐
           │  USW Pro Max 16 │  core
           └──┬──────┬────┬──┘
              │      │    │
   ┌──────────┘      │    └───────────────┐
   │                 │                    │
USW Pro 8 PoE    USW Ultra          3× Flex Mini
 ├ U7 Pro            │               (desks, TVs,
 ├ 2× U7 Pro Wall    │                consoles)
 └ 2× G5 Pro     edge devices
```

*(Simplified. Exact uplinks and port assignments are left out on purpose.)*

## Network segmentation

On top of the default network there are **three VLANs**, each with a different trust level. Firewall rules allow only the traffic each segment needs:

| Segment | Trust | What lives there |
|---|---|---|
| Default / management | High | Network gear management |
| Trusted | High | Personal computers and phones |
| IoT / media | Low | Smart-home devices, consoles, TVs, printer |
| Cameras / isolated | Lowest | Cameras and devices that should never start connections to the rest of the network |

> Segment names and placement here are generalised. Real subnets, VLAN IDs and firewall rules aren't published.

## Remote access

A **WireGuard VPN server** runs on the gateway. Remote devices connect over the VPN to reach self-hosted services and server data, so **no service ports are exposed directly to the internet**.

## Self-hosted services

| Service | Host | How it runs |
|---|---|---|
| **Home Assistant** | Mini PC | Home automation hub |
| **MagicMirror²** | Same mini PC | Information dashboard |
| **Plex** | Windows 11 mini PC | Native install, media server |
| **Immich** | Custom-built gaming PC | Docker Desktop, self-hosted photo/video library (Google Photos alternative) |

Also on the network: a **Brother MFC** network printer (print/scan) shared across Windows, macOS and Linux clients.

## Compute and operating systems

| Machine | OS | Use |
|---|---|---|
| ThinkPad T480 | Omarchy (Arch-based, Hyprland) | Daily driver, security lab host |
| MacBook Pro (M5) | macOS | Main Mac |
| MacBook Air (M1) | macOS | Portable / secondary |
| HP laptop | Linux Mint | Family daily driver, set up and supported by me |
| Custom gaming PC | Windows 11 | Gaming + Immich host |
| Mini PCs (×2) | Linux / Windows 11 | Service hosts (see above) |

I've run **Ubuntu, Debian, Linux Mint and Omarchy** natively over time, as well as Windows and macOS. Moving a non-technical family member to Linux Mint as a daily driver was a useful exercise in choosing a distro for its user and keeping support easy.

## Virtualization and security lab

- **VirtualBox** on the T480, with **Kali Linux** as the main VM for security practice.
- **Windows 11** in a VM as needed (testing, Windows-only tools).
- **Snapshot discipline:** a clean-install snapshot to roll back to after labs. Snapshots are taken **with the VM powered off**, after live snapshots wedged the VM.

**Next on the roadmap:** move the Kali VM from bridged networking (sitting on the home network) to an isolated lab segment, so attack tooling and practice targets can't reach household devices.

## AI-assisted administration

I've set up Claude (Anthropic's AI assistant) as an admin aid:

- **Network review:** with access to the UniFi network configuration, it identifies misconfigurations, weaknesses and possible hardening.
- **Windows SSH:** OpenSSH on the Windows hosts, so the assistant can run diagnostics remotely from Linux.

I keep a person in the loop for every change. Related write-up: [Running a family trip like an incident](../ics-multi-agent-trip-planning/), on structuring AI agents with clear authority limits.

## Gaming and retro integration

Consoles from four decades are networked where they support it and adapted to modern displays where they don't:

- **Current:** PS5, Xbox Series X, Nintendo Switch 2, Switch OLED, Switch, Steam Deck
- **Older / retro:** PS3, Wii U, Wii, N64, SNES

They live on the low-trust segment, isolated from personal devices and servers.

## Lessons and related write-ups

- [ThinkPad T480 dual-battery investigation](../thinkpad-t480-dual-battery/): ruling out OS, firmware and hardware in order.
- Dock and dual-monitor troubleshooting *(write-up planned)*: a second 144 Hz display stuck at 720p turned out to be the dock link running out of bandwidth, not a display or port problem.

## Roadmap

- [ ] Isolated lab VLAN for the Kali VM and vulnerable practice targets
- [ ] Documented backup strategy for Immich and Home Assistant (3-2-1)
- [ ] Network diagram exported from the UniFi topology view
