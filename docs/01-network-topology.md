# 1. Network Topology & Architecture

## 1.1 Physical Cabling Diagram

```
                        ┌─────────────┐
                        │  ISP Modem   │
                        │  (Bridge Mode)│
                        └──────┬───────┘
                               │ Ethernet (WAN)
                               ▼
                  ┌────────────────────────┐
                  │    HYPERVISOR HOST      │
                  │  ┌──────────────────┐  │
                  │  │  NIC 1 (WAN)     │◄─┘  (Dedicated to Sophos WAN)
                  │  └──────────────────┘  │
                  │  ┌──────────────────┐  │
                  │  │  NIC 2 (LAN)     │──┼───► Trunk to Aruba Switch
                  │  └──────────────────┘  │
                  │                        │
                  │  ┌──────────────────┐  │
                  │  │  Sophos XG VM    │  │     (Virtual Firewall)
                  │  │  vNIC0 → NIC 1   │  │
                  │  │  vNIC1 → NIC 2   │  │
                  │  └──────────────────┘  │
                  │                        │
                  │  ┌──────────────────┐  │
                  │  │  Other VMs       │  │     (Connected via vSwitch/bridge)
                  │  └──────────────────┘  │
                  └────────────────────────┘
                               │
                               │ 802.1Q Trunk (all VLANs tagged)
                               ▼
                  ┌────────────────────────┐
                  │  HPE Aruba 1930        │
                  │  48-Port Managed Switch│
                  │                        │
                  │  Port 1:  Trunk ← Host │
                  │  Port 2-24: Access     │     (Servers, Workstations, APs)
                  │  Port 25-47: Access    │
                  │  Port 48: Trunk → DLink│
                  └───────────┬────────────┘
                              │ Uplink (Trunk or Access — see below)
                              ▼
                  ┌────────────────────────┐
                  │  D-Link 8-Port Switch  │
                  │  (Unmanaged Gigabit)   │
                  │                        │
                  │  Ports 1-8: End devices│   (IoT, Guest, or Desk expansion)
                  └────────────────────────┘
```

## 1.2 Role of Each Switch

| Switch | Role | Why |
|--------|------|-----|
| **HPE Aruba 1930 (48-port)** | **Core / Distribution Switch** | Supports VLANs, 802.1Q trunking, QoS, IGMP snooping, port mirroring, and management ACLs. This is the backbone of your network. Every VLAN-aware connection terminates here. |
| **D-Link 8-Port (Unmanaged)** | **Edge / Dumb Extension** | Use for a single-VLAN segment where you need extra ports (e.g., a desk cluster or an IoT closet). Since it's unmanaged, it **cannot** separate VLANs — assign it to **one VLAN only** via the Aruba uplink port as an **access port**. |

> [!IMPORTANT]
> Because the D-Link is unmanaged, **do not trunk multiple VLANs to it**. Set the Aruba uplink port to the D-Link as an **access port** on whichever single VLAN you want those 8 ports to serve (recommended: VLAN 30 — IoT/Guest, or VLAN 20 — Servers, depending on your use case).

## 1.3 VLAN Design

| VLAN ID | Name | Purpose | Subnet | Gateway (Sophos) |
|---------|------|---------|--------|-------------------|
| **1** | Native/Default | Switch management only (restrict access) | `10.0.1.0/24` | `10.0.1.1` |
| **10** | Management | Hypervisor IPMI/iLO, switch management UI, Sophos admin | `10.0.10.0/24` | `10.0.10.1` |
| **20** | Servers | All production VMs (web servers, databases, NAS, Traccar, etc.) | `10.0.20.0/24` | `10.0.20.1` |
| **30** | IoT / Guest | Smart home devices, cameras, guest Wi-Fi | `10.0.30.0/24` | `10.0.30.1` |
| **40** | Trusted LAN | Personal workstations, laptops | `10.0.40.0/24` | `10.0.40.1` |

### VLAN Firewall Policy Matrix

| Source → Dest | Management (10) | Servers (20) | IoT/Guest (30) | Trusted LAN (40) | WAN |
|---------------|:-:|:-:|:-:|:-:|:-:|
| **Management (10)** | ✅ | ✅ | ✅ | ✅ | ✅ |
| **Servers (20)** | ❌ | ✅ | ❌ | ❌ | ✅ (selective) |
| **IoT/Guest (30)** | ❌ | ❌ | ✅ | ❌ | ✅ (filtered) |
| **Trusted LAN (40)** | ✅ (limited) | ✅ | ❌ | ✅ | ✅ |

> [!TIP]
> Only the **Management VLAN** should have full access to everything. IoT/Guest should be completely isolated — internet only, no lateral movement.

---

**Next:** [Storage Layout Strategy](02-storage-layout.md) · [Back to README](../README.md)
