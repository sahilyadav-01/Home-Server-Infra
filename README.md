<div align="center">

# 🏠 Home-Server-Infra
### Secure Homelab Server & Network Setup — Complete Implementation Plan

**Proxmox/ESXi** · **Virtual Sophos XG Firewall** · **HPE Aruba 1930 (48-Port)** · **D-Link 8-Port** · **4 VLANs + Native**

[🌐 Network Topology](docs/01-network-topology.md) · [💾 Storage Layout](docs/02-storage-layout.md) · [🛡️ Sophos Firewall](docs/03-sophos-firewall.md) · [✅ Deployment Checklist](checklists/deployment-checklist.md) · [⚙️ Proxmox Config](configs/proxmox/interfaces.example)

</div>

---

## 🧰 Hardware Inventory

| Component | Specification | Role |
| :--- | :--- | :--- |
| 🖥️ **Hypervisor Host** | Proxmox VE / ESXi with **≥ 2 physical NICs** | Hosts firewall, NAS, and production VMs |
| 🛡️ **Virtual Firewall** | Sophos XG Home Edition (VM) | WAN gateway, inter-VLAN router, IPS & web filter |
| 🔀 **Core Switch** | HPE Aruba Instant On 1930 (48-Port Managed) | 802.1Q VLAN backbone & access ports |
| 🔌 **Edge Switch** | D-Link 8-Port Gigabit (Unmanaged) | Single-VLAN IoT/Guest expansion |
| ⚡ **Fast Storage** | 1× **2 TB SSD** | Hypervisor OS + active/hot VMs (`ssd-vms`) |
| 🗄️ **Bulk Storage** | 1× **4 TB HDD** | NAS shares, media & VM backups (`hdd-bulk`) |

---

## 🗺️ Architecture at a Glance

```mermaid
flowchart LR
    ISP["ISP Modem (Bridge Mode)"] -->|"WAN (NIC 1 / vmbr0)"| FW["Sophos XG VM (Firewall & Router)"]
    FW <-->|"802.1Q Trunk (NIC 2 / vmbr1)"| ARUBA["HPE Aruba 1930 (48-Port Managed)"]
    FW -.->|"vSwitch / vmbr1"| VMS["NAS & Server VMs (VLAN 20)"]
    ARUBA -->|"Access Ports"| LAN["Mgmt (V10) · Servers (V20) · Trusted (V40) · IoT (V30)"]
    ARUBA -->|"Port 48 (Access VLAN 30)"| DLINK["D-Link 8-Port (Unmanaged IoT Edge)"]
```

---

## 📚 Documentation Map

| Guide | Focus Area | Highlights |
| :--- | :--- | :--- |
| [**01 · Network Topology & Architecture**](docs/01-network-topology.md) | Physical & Logical Network | Cabling diagram, switch roles, VLAN subnets, firewall policy matrix |
| [**02 · Storage Layout Strategy**](docs/02-storage-layout.md) | Disks & Redundancy | SSD/HDD partitioning, ZFS vs. ext4/XFS, NAS passthrough, backup strategy |
| [**03 · Virtual Sophos Firewall**](docs/03-sophos-firewall.md) | Router & Security | NIC-to-bridge mapping, VM specs, VLAN sub-interfaces, Rules 1–6, hardening |
| [**04 · Step-by-Step Deployment Checklist**](checklists/deployment-checklist.md) | Execution Runbook | Ordered Phases 0–8, Aruba 48-port mapping table, validation tests |
| [**Proxmox Network Config Template**](configs/proxmox/interfaces.example) | Host Networking | Ready-to-adapt `/etc/network/interfaces` for `vmbr0` & `vmbr1` |

---

## 📍 Quick Reference — IP Address Map

| Device | VLAN | IP Address | Purpose |
| :--- | :---: | :--- | :--- |
| 🌐 **Sophos WAN** | `—` | `DHCP from ISP` | Internet gateway |
| 🛡️ **Sophos VLAN 10 GW** | `10` | `10.0.10.1` | Management gateway |
| 🛡️ **Sophos VLAN 20 GW** | `20` | `10.0.20.1` | Server gateway |
| 🛡️ **Sophos VLAN 30 GW** | `30` | `10.0.30.1` | IoT / Guest gateway |
| 🛡️ **Sophos VLAN 40 GW** | `40` | `10.0.40.1` | Trusted LAN gateway |
| 🖥️ **Proxmox Host** | `10` | `10.0.10.2` | Hypervisor management |
| 🔀 **Aruba Switch** | `10` | `10.0.10.3` | Switch management |
| 💾 **NAS VM** | `20` | `10.0.20.10` | File storage |
| 🔌 **D-Link Switch** | `30` | `N/A (unmanaged)` | IoT edge expansion |

---

<details>
<summary>🚀 <strong>Future Enhancements Roadmap</strong> (click to expand)</summary>

- **ZFS Mirror Redundancy:** Add a second SSD for ZFS mirror (redundancy)
- **Reverse Proxy:** Deploy a reverse proxy VM (Nginx Proxy Manager) on VLAN 20 for exposing services securely
- **Remote VPN:** Set up WireGuard VPN on Sophos for remote access to VLAN 10/20
- **Network-Wide DNS Filter:** Add a Pi-hole or AdGuard Home VM on VLAN 20 as your network-wide DNS filter
- **Port Authentication:** Implement 802.1X port authentication on the Aruba switch for dynamic VLAN assignment

</details>
