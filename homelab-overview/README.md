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

On top of the default network there are **three VLANs**, split by role and trust:

| Segment | What lives there | Why |
|---|---|---|
| Default (management) | All UniFi infrastructure: gateway, switches, APs, cameras, UPS | Keeps network management apart from everything that uses the network |
| Personal / work | Daily-use personal and work computers | The most trusted devices, kept away from consoles and IoT |
| Gaming | All consoles and gaming devices | Online gaming often needs open NAT. A **DMZ is configured for this VLAN but stays disabled** unless a specific game or session needs it, so the exposure is temporary and limited to devices that hold no personal data |
| IoT | Smart-home and other IoT devices | Low-trust devices with closed firmware, isolated from personal data |

> Real subnets, VLAN IDs and firewall rules aren't published.

## Remote access: VPN instead of port forwarding

Instead of opening a port for each service (Plex, Immich, file shares), all remote access goes through a **WireGuard VPN hosted on the gateway**:

- The gateway is the WireGuard server. Each device that needs remote access (phones, laptops, the travel router) is **registered as a client with its own key pair**.
- A registered client builds an encrypted tunnel home and then reaches services as if it were on the LAN.
- The only thing listening on the internet is the WireGuard endpoint itself. **There are no per-service port forwards**, and WireGuard doesn't respond to unauthenticated packets, so the open port doesn't advertise itself to scanners.
- Access can be removed per device by revoking that client's key, without affecting anyone else.

The trade-off: every remote user needs a WireGuard client set up on their device. For a household, that's a fair price for not exposing services publicly.

## Self-hosted services

| Service | Host | How it runs |
|---|---|---|
| **Home Assistant** | Mini PC (Ubuntu) | Home automation hub. Started on Home Assistant OS, then moved to Ubuntu for more control over the host |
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
| Mini PC | Ubuntu | Home Assistant + MagicMirror² |
| Mini PC | Windows 11 | Plex |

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

Autonomy is **tiered and explicit**. I define the areas where Claude may act on its own (e.g. read-only review, diagnostics) and the areas that need my approval first (e.g. configuration changes). The boundaries are revised as workflows mature: I widen them where a task has proven reliable, and adjust the protocols and directives when something needs tightening. Related write-up: [Running a family trip like an incident](../ics-multi-agent-trip-planning/), on structuring AI agents with clear authority limits.

## Gaming and retro integration

Consoles from four decades are networked where they support it and adapted to modern displays where they don't:

- **Current:** PS5, Xbox Series X, Nintendo Switch 2, Switch OLED, Switch, Steam Deck
- **Older / retro:** PS3, Wii U, Wii, N64, SNES

They live on the gaming VLAN, isolated from personal devices.

## Lessons and related write-ups

- [ThinkPad T480 dual-battery investigation](../thinkpad-t480-dual-battery/): ruling out OS, firmware and hardware in order.
- Dock and dual-monitor troubleshooting *(write-up planned)*: a second 144 Hz display stuck at 720p turned out to be the dock link running out of bandwidth, not a display or port problem.

## Backups: known gap

There is **no automated backup system yet**, and that's the lab's biggest open risk. As a stopgap, I made a **manual one-off backup of the Immich photo library** (Dec 2026), which covers the most irreplaceable data until a proper system is in place. Options under consideration:

- **UniFi UNAS 2:** fits the existing stack and rack, with centralised storage and scheduled backups.
- **Lower-cost route:** a dedicated backup drive inside one of the PCs, copied regularly to an external drive and/or optical media (DVD/Blu-ray) for an offline copy.

Whichever route I take, the target is **3-2-1**: three copies, on two kinds of storage, with one kept off-site or offline.

## Roadmap

- [ ] **Backups:** choose UNAS 2 vs. internal drive + external/optical, then cover Immich, Home Assistant and Plex metadata (3-2-1)
- [ ] Isolated lab VLAN for the Kali VM and vulnerable practice targets
- [ ] Network diagram exported from the UniFi topology view
