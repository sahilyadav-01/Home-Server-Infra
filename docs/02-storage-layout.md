[🏠 Home](../README.md) · [🌐 Network Topology](01-network-topology.md) · **💾 Storage Layout** · [🛡️ Sophos Firewall](03-sophos-firewall.md) · [✅ Checklist](../checklists/deployment-checklist.md)

---

# 2. 💾 Storage Layout Strategy

## 2.1 Drive Allocation

```mermaid
flowchart LR
    subgraph SSD["2 TB SSD (Fast I/O · ZFS ssd-vms)"]
        S1["Partition 1: Hypervisor OS (~64 GB)"]
        S2["Partition 2: VM Storage (~1.9 TB)"]
        S2 --> S2A["Sophos XG VM (~40 GB)"]
        S2 --> S2B["Primary Server VMs (~500 GB)"]
        S2 --> S2C["Database VMs (~200 GB)"]
        S2 --> S2D["Hot VM Headroom (~1.1 TB)"]
    end

    subgraph HDD["4 TB HDD (Bulk · hdd-bulk / NAS)"]
        H1["Partition 1: NAS & File Share (~3.5 TB)"]
        H2["Partition 2: VM Backup Target (~500 GB)"]
        H1 --> H1A["Media · Snapshots · CCTV · ISOs"]
        H2 --> H2A["Scheduled Proxmox Backup Dumps"]
    end
```

### Capacity Breakdown

| Drive | Partition / Pool | Allocation | Share | Contents |
| :--- | :--- | :---: | :--- | :--- |
| ⚡ **2 TB SSD** | **Hypervisor OS** | `~64 GB` | `█░░░░░░░░░` ~3% | Proxmox VE / ESXi boot & system |
| ⚡ **2 TB SSD** | **Sophos XG VM** (`ssd-vms`) | `~40 GB` | `█░░░░░░░░░` ~2% | Firewall virtual disk |
| ⚡ **2 TB SSD** | **Primary Server VMs** (`ssd-vms`) | `~500 GB` | `███░░░░░░░` ~25% | Application & web server VMs |
| ⚡ **2 TB SSD** | **Database VMs** (`ssd-vms`) | `~200 GB` | `█░░░░░░░░░` ~10% | MySQL / PostgreSQL VMs |
| ⚡ **2 TB SSD** | **Hot VM Storage** (`ssd-vms`) | `~1.1 TB` | `██████░░░░` ~60% | Remaining fast VM capacity |
| 🗄️ **4 TB HDD** | **NAS / File Share** | `~3.5 TB` | `█████████░` ~87.5% | Media, VM snapshots, dashcam/CCTV, ISOs & templates |
| 🗄️ **4 TB HDD** | **VM Backup Target** (`hdd-bulk`) | `~500 GB` | `█░░░░░░░░░` ~12.5% | Scheduled backup dumps |

<details>
<summary>📐 <strong>View Original ASCII Storage Diagram</strong></summary>

```text
┌─────────────────────────────────────────────┐
│              2 TB SSD (Fast I/O)            │
├─────────────────────────────────────────────┤
│  Partition 1:  Hypervisor OS        ~64 GB  │
│  Partition 2:  VM Storage (local)  ~1.9 TB  │
│    ├── Sophos XG VM disk           ~40 GB   │
│    ├── Primary Server VMs          ~500 GB  │
│    ├── Database VMs (MySQL/Postgres)~200 GB  │
│    └── Remaining: hot VM storage   ~1.1 TB  │
└─────────────────────────────────────────────┘

┌─────────────────────────────────────────────┐
│              4 TB HDD (Bulk Storage)        │
├─────────────────────────────────────────────┤
│  Partition 1:  NAS / File Share     ~3.5 TB │
│    ├── Media files                           │
│    ├── Backups (VM snapshots)                │
│    ├── Video storage (dashcam, CCTV)         │
│    └── ISO images & templates                │
│  Partition 2:  VM Backup Target     ~500 GB │
│    └── Scheduled backup dumps                │
└─────────────────────────────────────────────┘
```

</details>

---

## 2.2 Storage Best Practices

| Principle | Implementation |
| :--- | :--- |
| **OS on SSD** | Hypervisor boot partition on SSD for fast startup and responsiveness |
| **Hot VMs on SSD** | All actively-running VMs (Sophos, web servers, databases) get their virtual disks on the SSD for low-latency I/O |
| **Cold storage on HDD** | Backups, media, ISOs, and infrequently-accessed bulk data live on the HDD |
| **Separate backup target** | Dedicate a partition on the HDD exclusively for VM backups — never mix backups with active data |
| **Use LVM / ZFS** | On Proxmox, use **ZFS** on the SSD for snapshots & compression. Use **ext4** or **XFS** on the HDD for straightforward NAS storage |
| **NAS VM** | Create a dedicated NAS VM (TrueNAS Scale or OpenMediaVault) with the HDD passed through via **PCI passthrough** or **raw disk mapping** for best performance |

> [!WARNING]
> With only one copy of each drive, you have **zero redundancy**. Implement an off-site backup strategy (e.g., weekly `rsync` to a cloud provider or external USB drive rotation) to protect against drive failure.

---

<div align="center">

⬅️ [Network Topology & Architecture](01-network-topology.md) · **Next:** [🛡️ Virtual Sophos Firewall →](03-sophos-firewall.md)

</div>
