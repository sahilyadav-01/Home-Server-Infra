# 🏠 Homelab Infrastructure Guide

**Secure Server & Network Setup — Complete Implementation Plan**

---

## Hardware Inventory

- **Hypervisor Host** (Proxmox/ESXi) with **≥ 2 NICs**
- **Virtual Sophos Firewall** (VM)
- **HPE Aruba Instant On 1930** — 48-Port Managed Switch
- **D-Link 8-Port Gigabit** Unmanaged Switch
- **1× 2 TB SSD** · **1× 4 TB HDD**

---

## Repository Structure

| Section | Document | Contents |
|---------|----------|----------|
| **Network** | [Network Topology & Architecture](docs/01-network-topology.md) | Physical cabling diagram, switch roles, VLAN design, firewall policy matrix |
| **Storage** | [Storage Layout Strategy](docs/02-storage-layout.md) | SSD/HDD drive allocation, ZFS/ext4/NAS best practices, backup warning |
| **Firewall** | [Virtual Sophos Firewall Configuration](docs/03-sophos-firewall.md) | NIC-to-VM mapping, Proxmox bridges, Sophos setup, firewall rules & hardening |
| **Execution** | [Step-by-Step Deployment Checklist](checklists/deployment-checklist.md) | Ordered Phases 0–8 from ISO prep through validation tests |
| **Configs** | [Proxmox Network Interfaces Example](configs/proxmox/interfaces.example) | Sample `/etc/network/interfaces` for `vmbr0` (WAN) and `vmbr1` (VLAN-aware LAN) |

---

## Quick Reference — IP Address Map

| Device | VLAN | IP Address | Purpose |
|--------|------|------------|---------|
| Sophos WAN | — | DHCP from ISP | Internet gateway |
| Sophos VLAN 10 GW | 10 | `10.0.10.1` | Management gateway |
| Sophos VLAN 20 GW | 20 | `10.0.20.1` | Server gateway |
| Sophos VLAN 30 GW | 30 | `10.0.30.1` | IoT/Guest gateway |
| Sophos VLAN 40 GW | 40 | `10.0.40.1` | Trusted LAN gateway |
| Proxmox Host | 10 | `10.0.10.2` | Hypervisor management |
| Aruba Switch | 10 | `10.0.10.3` | Switch management |
| NAS VM | 20 | `10.0.20.10` | File storage |
| D-Link Switch | 30 | N/A (unmanaged) | IoT edge expansion |

---

> [!NOTE]
> **Future Enhancements to Consider:**
> - Add a second SSD for ZFS mirror (redundancy)
> - Deploy a reverse proxy VM (Nginx Proxy Manager) on VLAN 20 for exposing services securely
> - Set up WireGuard VPN on Sophos for remote access to VLAN 10/20
> - Add a Pi-hole or AdGuard Home VM on VLAN 20 as your network-wide DNS filter
> - Implement 802.1X port authentication on the Aruba switch for dynamic VLAN assignment
