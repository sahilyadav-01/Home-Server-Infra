[🏠 Home](../README.md) · [🌐 Network Topology](01-network-topology.md) · [💾 Storage](02-storage-layout.md) · **🛡️ Sophos Firewall** · [✅ Checklist](../checklists/deployment-checklist.md)

---

# 3. 🛡️ Virtual Sophos Firewall Configuration

## 3.1 NIC-to-VM Assignment

Your hypervisor host needs **at minimum 2 physical NICs**:

| Physical NIC | vSwitch / Bridge | Sophos vNIC | Purpose |
| :--- | :--- | :--- | :--- |
| **NIC 1** (e.g., `eno1`) | `vmbr0` (WAN bridge, **no IP on host**) | `Port 1 (WAN)` | Receives ISP connection directly. No other VM should be on this bridge. |
| **NIC 2** (e.g., `eno2`) | `vmbr1` (LAN bridge, **trunk to Aruba**) | `Port 2 (LAN)` | Carries all internal VLAN traffic. Other VMs also connect to this bridge. |

```mermaid
flowchart LR
    NIC1["NIC 1 (eno1)"] --> VMBR0["vmbr0 (No Host IP)"] --> P1["Sophos Port 1 (WAN)"]
    NIC2["NIC 2 (eno2)"] <--> VMBR1["vmbr1 (VLAN-Aware Trunk)"] <--> P2["Sophos Port 2 (LAN)"]
    VMS["Other VMs (VLAN 20)"] <--> VMBR1
```

### Proxmox Bridge Configuration & VM Specs

| Sophos VM Hardware Setting | Value |
| :--- | :--- |
| **CPU** | `2–4 cores` |
| **RAM** | `4–6 GB` |
| **Disk** | `40 GB` (on `ssd-vms` SSD storage) |
| **NIC 1** | `vmbr0` (WAN), Model: `VirtIO` |
| **NIC 2** | `vmbr1` (LAN), Model: `VirtIO` |
| **Boot** | Sophos XG ISO, then configure |

<details>
<summary>📄 <strong>Proxmox <code>/etc/network/interfaces</code> Example</strong> (also saved at <a href="../configs/proxmox/interfaces.example">configs/proxmox/interfaces.example</a>)</summary>

```bash
# /etc/network/interfaces (on Proxmox host)

# WAN Bridge — dedicated to Sophos WAN
auto vmbr0
iface vmbr0 inet manual
    bridge-ports eno1
    bridge-stp off
    bridge-fd 0
    # NO IP address here — Sophos handles WAN

# LAN Bridge — trunk carrying all VLANs
auto vmbr1
iface vmbr1 inet manual
    bridge-ports eno2
    bridge-stp off
    bridge-fd 0
    bridge-vlan-aware yes
    # Host management IP (VLAN 10)
    # Configure via vmbr1.10 sub-interface if needed
```

</details>

---

## 3.2 Sophos Initial Configuration Checklist

Once the Sophos VM boots, access the web admin at `https://172.16.16.16:4444`:

### A. Basic System Setup

1. **Set admin password** — Change from default immediately
2. **Set hostname & timezone** — e.g., `fw01.home.lab`, your local timezone
3. **Register & activate license** — Sophos XG Home Edition (free, up to 4 cores)
4. **Update firmware** — Apply the latest patches before configuring rules

### B. WAN Interface

1. Navigate to **Network → Interfaces → Port 1**
2. Set **Zone: `WAN`**
3. Configure IP assignment:
   - **DHCP** if your ISP modem assigns IPs
   - **PPPoE** if your ISP requires it
   - **Static** if you have a fixed IP
4. Enable **Ping** *(for testing only — disable later in Phase 8)*

### C. LAN Interfaces (VLAN Sub-Interfaces)

Create a sub-interface for each VLAN on **Port 2**:

| Sub-Interface | VLAN ID | Zone | IP Address | DHCP Server |
| :--- | :---: | :--- | :--- | :--- |
| `Port2.10` | `10` | `LAN` | `10.0.10.1/24` | Optional *(for mgmt devices)* |
| `Port2.20` | `20` | `DMZ` | `10.0.20.1/24` | Yes — pool `10.0.20.100-200` |
| `Port2.30` | `30` | `IoT_Guest`* | `10.0.30.1/24` | Yes — pool `10.0.30.100-200` |
| `Port2.40` | `40` | `LAN` | `10.0.40.1/24` | Yes — pool `10.0.40.100-200` |

> [!NOTE]
> *Create a custom zone named **`IoT_Guest`** under **Network → Zones** for VLAN 30.

### D. Essential Firewall Rules

Configure under **Rules and Policies → Firewall Rules** (evaluated top-to-bottom):

| Order | Rule Name | Source Zone | Dest Zone | Action | Services & NAT / Notes |
| :---: | :--- | :--- | :--- | :---: | :--- |
| **1** | **Trusted LAN → WAN** | `LAN (VLAN 40)` | `WAN` | 🟢 **ALLOW** | `Any` · NAT: Masquerade (SNAT) |
| **2** | **Servers → WAN** | `DMZ (VLAN 20)` | `WAN` | 🟢 **ALLOW** | `HTTP, HTTPS, DNS, NTP, SMTP` · NAT: Masquerade |
| **3** | **IoT/Guest → WAN** | `IoT_Guest (VLAN 30)` | `WAN` | 🟢 **ALLOW** | `HTTP, HTTPS, DNS` · NAT: Masquerade · Web Filter: `Default` |
| **4** | **Trusted LAN → Servers** | `LAN (VLAN 40)` | `DMZ (VLAN 20)` | 🟢 **ALLOW** | `Any` |
| **5** | **Block All Inter-VLAN** | `Any` | `Any` | 🔴 **DROP** | Log: Enabled · Position: **LAST (catch-all)** |
| **6** | **Mgmt → Sophos Admin** | `LAN (VLAN 10)` | `Local (Sophos)` | 🟢 **ALLOW** | `HTTPS (4444), SSH (22)` |

### E. Additional Security Hardening

| Setting | Location | Action |
| :--- | :--- | :--- |
| **DNS Protection** | `Network Services → DNS` | Enable DNS proxy, block known malware domains |
| **IPS** | `Protect → Intrusion Prevention` | Enable with `"LAN to WAN"` policy, balanced mode |
| **Web Filtering** | `Protect → Web → Policies` | Apply content filter to `IoT/Guest` zone |
| **Admin ACL** | `Administration → Device Access` | Restrict admin UI access to **VLAN 10** only |
| **HTTPS Scanning** | `Protect → Web → HTTPS Scanning` | Enable for content inspection *(optional, add CA cert to clients)* |
| **Logging** | `System Services → Log Settings` | Enable firewall logging, set syslog to a server VM for retention |
| **NTP** | `Administration → Time` | Sync to `pool.ntp.org` |

---

<div align="center">

⬅️ [Storage Layout Strategy](02-storage-layout.md) · **Next:** [✅ Step-by-Step Deployment Checklist →](../checklists/deployment-checklist.md)

</div>
