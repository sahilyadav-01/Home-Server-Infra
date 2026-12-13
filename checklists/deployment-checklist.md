[🏠 Home](../README.md) · [🌐 Network Topology](../docs/01-network-topology.md) · [💾 Storage](../docs/02-storage-layout.md) · [🛡️ Sophos Firewall](../docs/03-sophos-firewall.md) · **✅ Checklist**

---

# 4. ✅ Step-by-Step Execution Plan

```mermaid
flowchart LR
    P0["0 · Prep"] --> P1["1 · Hypervisor"] --> P2["2 · Bridges"] --> P3["3 · Sophos VM"] --> P4["4 · VLANs"] --> P5["5 · Aruba 1930"] --> P6["6 · D-Link"] --> P7["7 · NAS & VMs"] --> P8["8 · Hardening"]
```

> [!CAUTION]
> **Follow this order precisely.** Deviating may lock you out of the network or leave your infrastructure exposed. Each phase builds on the previous one.

---

## Phase 0 — Preparation *(Before You Touch Anything)*

- [ ] **0.1** Download all required ISOs and save to a USB drive:
  - Proxmox VE ISO (or ESXi)
  - Sophos XG Firewall ISO *(register for Home license first)*
  - Any other VM ISOs (TrueNAS, Ubuntu Server, etc.)
- [ ] **0.2** Document your ISP settings:
  - Modem model, login credentials
  - WAN IP type (DHCP, PPPoE, static)
  - DNS servers
- [ ] **0.3** Label your physical NICs:
  - Note which port is `NIC 1` (WAN) and which is `NIC 2` (LAN) with masking tape
- [ ] **0.4** Set ISP modem to **bridge mode** *(or note its subnet if keeping NAT — double-NAT is not recommended)*
- [ ] **0.5** Keep a **separate laptop** connected directly to the ISP modem (or via mobile hotspot) for troubleshooting internet access during setup

---

## Phase 1 — Install Hypervisor

- [ ] **1.1** Boot the host from the Proxmox USB installer
- [ ] **1.2** During installation:
  - Install OS to the **2 TB SSD** *(it will use ~8–15 GB)*
  - Set management IP: `10.0.10.2/24` *(temporary — on raw NIC 2 or `vmbr1`)*
  - Set gateway: leave blank for now *(Sophos will be the gateway)*
  - Set DNS: `8.8.8.8` temporarily
- [ ] **1.3** Reboot and verify Proxmox web UI is accessible at `https://10.0.10.2:8006` from a laptop plugged directly into NIC 2 *(or via a temporary direct cable)*
- [ ] **1.4** Configure storage pools:
  - Create **ZFS pool** on remaining SSD space → name it `ssd-vms`
  - Create **Directory storage** on 4 TB HDD → name it `hdd-bulk`

---

## Phase 2 — Configure Network Bridges on Hypervisor

- [ ] **2.1** Create `vmbr0` — bridge `NIC 1` (WAN), no IP address
- [ ] **2.2** Create `vmbr1` — bridge `NIC 2` (LAN), enable VLAN-aware
- [ ] **2.3** Assign Proxmox management IP to VLAN 10:
  - Set `vmbr1` IP to `10.0.10.2/24` with VLAN tag `10`
  - Or create `vmbr1.10` as a sub-interface
- [ ] **2.4** Apply networking changes and **reconnect** *(note: you may need to be on VLAN 10 to reconnect — plug laptop into Aruba on an access port tagged VLAN 10)*

---

## Phase 3 — Deploy Sophos XG Virtual Firewall

- [ ] **3.1** Upload Sophos ISO to Proxmox storage
- [ ] **3.2** Create the Sophos VM:
  - `4 cores`, `4–6 GB RAM`, `40 GB` disk on `ssd-vms`
  - `NIC 1` → `vmbr0` (WAN), `NIC 2` → `vmbr1` (LAN)
  - Both NICs: `VirtIO` model
- [ ] **3.3** Boot VM, complete Sophos CLI-based initial setup:
  - Default access: `https://172.16.16.16:4444` *(connect a temp NIC to the LAN bridge)*
  - Set admin password
  - Assign Port 1 → `WAN` zone, DHCP/PPPoE from ISP
  - Assign Port 2 → `LAN` zone, IP `10.0.10.1/24`
- [ ] **3.4** Verify internet access through Sophos:
  - From Sophos CLI: `ping 8.8.8.8`
  - From Proxmox host: set gateway to `10.0.10.1`, then `ping 8.8.8.8`

> [!TIP]
> At this point, Sophos is acting as your entire network's firewall and router. All traffic flows: **Devices → Aruba → NIC 2 → Sophos VM → NIC 1 → ISP Modem**.

---

## Phase 4 — Configure VLANs on Sophos

- [ ] **4.1** Create VLAN sub-interfaces on Sophos Port 2 *(see [Section 3.2C](../docs/03-sophos-firewall.md#c-lan-interfaces-vlan-sub-interfaces))*
- [ ] **4.2** Enable DHCP servers on each VLAN subnet
- [ ] **4.3** Create the firewall rules *(see [Section 3.2D](../docs/03-sophos-firewall.md#d-essential-firewall-rules))*
- [ ] **4.4** Test: plug a device into a VLAN 40 access port → confirm DHCP lease in `10.0.40.x` range and internet access

---

## Phase 5 — Configure HPE Aruba 1930 Switch

- [ ] **5.1** Factory reset the Aruba switch if previously used
- [ ] **5.2** Connect to its default management IP *(check manual — often `192.168.1.1` or via Aruba Instant On app)*
- [ ] **5.3** Create VLANs: `10`, `20`, `30`, `40` with matching names
- [ ] **5.4** Configure port assignments:

| Port(s) | Mode | VLAN(s) | Purpose |
| :---: | :---: | :--- | :--- |
| **`1`** | **Trunk** | `10, 20, 30, 40` (tagged), `1` (native) | Uplink to Hypervisor NIC 2 |
| **`2–8`** | Access | `10` (untagged) | Management devices |
| **`9–24`** | Access | `20` (untagged) | Server NICs, if any physical servers |
| **`25–40`** | Access | `40` (untagged) | Trusted workstations, PCs |
| **`41–47`** | Access | `30` (untagged) | IoT devices, cameras |
| **`48`** | **Access** | `30` (untagged) | Uplink to D-Link (IoT segment) |

- [ ] **5.5** Set switch management VLAN to **VLAN 10**, IP `10.0.10.3/24`, gateway `10.0.10.1`
- [ ] **5.6** Verify switch management UI is accessible from a VLAN 10 device

---

## Phase 6 — Connect D-Link Switch

- [ ] **6.1** Cable D-Link uplink to Aruba **Port 48** *(configured as access port on VLAN 30)*
- [ ] **6.2** All 8 D-Link ports now operate on VLAN 30 (IoT/Guest)
- [ ] **6.3** Test: plug an IoT device into the D-Link → verify it gets `10.0.30.x` DHCP → confirm internet access but **no access** to `10.0.20.x` or `10.0.40.x` subnets

---

## Phase 7 — Deploy Remaining VMs

- [ ] **7.1** Create a **NAS VM** (TrueNAS Scale or OpenMediaVault):
  - Pass through the 4 TB HDD via raw disk mapping
  - Network: `vmbr1`, VLAN tag `20`, IP `10.0.20.10`
  - Configure SMB/NFS shares
- [ ] **7.2** Create additional server VMs as needed:
  - Assign all to `vmbr1` with VLAN tag `20`
  - Static IPs in `10.0.20.x` range
- [ ] **7.3** Create a backup schedule:
  - Proxmox Backup: snapshot VMs nightly to `hdd-bulk` storage
  - NAS Backup: `rsync` critical data off-site weekly

---

## Phase 8 — Security Hardening & Validation

- [ ] **8.1** Restrict Proxmox admin UI access to VLAN 10 only *(host firewall rules)*
- [ ] **8.2** Restrict Sophos admin UI to VLAN 10 only *(Device Access settings)*
- [ ] **8.3** Restrict Aruba switch management to VLAN 10 only
- [ ] **8.4** Disable Sophos WAN ping response *(hardening)*
- [ ] **8.5** Enable Sophos IPS on LAN-to-WAN traffic
- [ ] **8.6** Run validation tests:

| Test | Expected Result |
| :--- | :---: |
| VLAN 40 device → Internet | ✅ Works |
| VLAN 40 device → VLAN 20 server | ✅ Works |
| VLAN 30 device → Internet | ✅ Works *(filtered)* |
| VLAN 30 device → VLAN 20 server | ❌ Blocked |
| VLAN 30 device → VLAN 40 device | ❌ Blocked |
| VLAN 20 server → VLAN 40 | ❌ Blocked |
| External port scan on WAN IP | ❌ All ports stealth/closed |

- [ ] **8.7** Document all IPs, VLANs, and passwords in a secure password manager (e.g., Bitwarden)

---

<div align="center">

⬅️ [Virtual Sophos Firewall](../docs/03-sophos-firewall.md) · [🏠 Back to README](../README.md)

</div>
