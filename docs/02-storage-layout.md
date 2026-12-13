# 2. Storage Layout Strategy

## 2.1 Drive Allocation

```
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

## 2.2 Best Practices

| Principle | Implementation |
|-----------|---------------|
| **OS on SSD** | Hypervisor boot partition on SSD for fast startup and responsiveness |
| **Hot VMs on SSD** | All actively-running VMs (Sophos, web servers, databases) get their virtual disks on the SSD for low-latency I/O |
| **Cold storage on HDD** | Backups, media, ISOs, and infrequently-accessed bulk data live on the HDD |
| **Separate backup target** | Dedicate a partition on the HDD exclusively for VM backups — never mix backups with active data |
| **Use LVM / ZFS** | On Proxmox, use **ZFS** on the SSD for snapshots & compression. Use **ext4** or **XFS** on the HDD for straightforward NAS storage |
| **NAS VM** | Create a dedicated NAS VM (TrueNAS Scale or OpenMediaVault) with the HDD passed through via **PCI passthrough** or **raw disk mapping** for best performance |

> [!WARNING]
> With only one copy of each drive, you have **zero redundancy**. Implement an off-site backup strategy (e.g., weekly rsync to a cloud provider or external USB drive rotation) to protect against drive failure.

---

**Previous:** [Network Topology & Architecture](01-network-topology.md) · **Next:** [Virtual Sophos Firewall Configuration](03-sophos-firewall.md) · [Back to README](../README.md)
