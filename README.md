<img width="1132" height="556" alt="topology" src="https://github.com/user-attachments/assets/8dc66b81-1d42-4f84-b824-6f5b98771eaf" />
# 🏥 MedConnect — Integrated Smart Hospital Network

**Secure Medical Network Infrastructure Design & Implementation using Cisco Packet Tracer**

![Status](https://img.shields.io/badge/status-completed-brightgreen)
![Tool](https://img.shields.io/badge/tool-Cisco%20Packet%20Tracer-1BA0D7)
![Course](https://img.shields.io/badge/course-CSE--3201-blue)

> A fully simulated, multi-zone hospital campus network built for the *Data Communication and Networking* course — featuring VLAN segmentation, OSPF dynamic routing, SSHv2 hardened management, ACL-based security zones, centralized hospital services, and a bonus simulated Internet-access + corporate e-mail segment.

---

## 📖 Overview

Modern healthcare systems demand a secure, fast, and highly resilient network to protect patient data, coordinate real-time emergency diagnostics, run telehealth services, and connect core departments to remote clinics.

**MedConnect** simulates exactly that: a hospital campus network with six isolated department VLANs, a centralized server farm, a remote community clinic linked over WAN, and — going beyond the original scope — a simulated public Internet segment (Facebook / YouTube / official website) plus a working internal corporate e-mail system, all reachable from every VLAN.

---

## 📊 At a Glance

| | | | | |
|---|---|---|---|---|
| **3** Routers | **9** Switches | **6** VLANs | **10** Servers | **18+** End Devices |

---

## 🗺️ Network Topology

The complete topology — MedConnect campus (VLANs 10–60 across MLS-1/MLS-2 and six access switches, R2↔R3 remote clinic link) plus the Internet-access simulation segment on R1-ISP.

> 📌 *Add the topology screenshot here, e.g.* `docs/topology.png`
> ```md
> ![MedConnect Topology](docs/topology.png)<img width="566" height="278" alt="image" src="https://github.com/user-attachments/assets/087683a8-7233-4784-a391-9ddfeeff7d33" />

> ```

**Design highlight:** every access switch trunks all six VLANs up to its multilayer switch, while MLS-1 and MLS-2 exchange Server-Farm (VLAN 50) traffic over a dedicated inter-switch trunk — keeping department traffic isolated while still giving every zone reachability to shared hospital services.

---

## 🎯 Objectives

- Design a secure, multi-zone hospital enterprise network infrastructure
- Implement VLANs to guarantee strict department isolation and traffic management
- Configure DHCP server pools for automated internal IP assignment (Guest Wi-Fi zone)
- Configure DNS server entries for local intranet healthcare domain resolution
- Host a Web server for the secure patient appointment / telehealth portal
- Host a Database server (EHR) for electronic health records
- Host an Email server for internal medical staff communication
- Implement dynamic routing (OSPF) for inter-branch and medical facility communication
- Implement static/default routing on the edge layer for outbound Internet access
- Configure secure device management using **SSHv2** (Telnet disabled)
- Implement **ACLs** to defend against unauthorized lateral access
- **Bonus:** extend the topology with a simulated public Internet segment (Facebook, YouTube, official MedConnect website) reachable from every VLAN

---

## 🏢 Network Zones & Departments

| VLAN | Department / Zone | Subnet | Mask |
|---|---|---|---|
| 10 | ICU & Emergency | `10.0.10.0/24` | `255.255.255.0` |
| 20 | Medical Staff | `10.0.20.0/24` | `255.255.255.0` |
| 30 | Administration & Billing | `10.0.30.0/24` | `255.255.255.0` |
| 40 | Guest Wi-Fi Zone | `10.0.40.0/24` | `255.255.255.0` |
| 50 | Hospital Server Farm | `10.0.50.0/24` | `255.255.255.0` |
| 60 | Remote Community Clinic | `10.0.60.0/24` | `255.255.255.0` |

---

## 🖧 Devices

### Routers
| Router | Role |
|---|---|
| R1-ISP | Public edge router; also hosts the Internet simulation segment |
| R2-Main Hospital Core | Central routing hub for the entire campus |
| R3-Remote Clinic | Connectivity endpoint for the community clinic |

### Switches
- **2 ×** Multilayer (Layer 3) Switches — `MLS-1`, `MLS-2` (inter-VLAN routing / distribution)
- **6 ×** Layer 2 Access Switches — `SW-1` to `SW-6` (one per department)
- **1 ×** Layer 2 Switch — `Switch0` (Internet simulation segment, attached to R1)

### Servers — Central Server Farm (VLAN 50)
| Server | IP | Gateway |
|---|---|---|
| DHCP Server | `10.0.50.10` | `10.0.50.1` |
| DNS Server | `10.0.50.20` | `10.0.50.1` |
| Web Server (Telehealth) | `10.0.50.30` | `10.0.50.1` |
| Email Server | `10.0.50.40` | `10.0.50.1` |
| FTP Server (Imaging) | `10.0.50.50` | `10.0.50.1` |
| EHR Database Server | `10.0.50.60` | `10.0.50.1` |

### Servers — Internet Simulation Segment (bonus, on R1)
| Server | IP | Gateway |
|---|---|---|
| External DNS Server | `198.51.100.10` | `198.51.100.1` |
| Facebook (simulated) | `198.51.100.20` | `198.51.100.1` |
| YouTube (simulated) | `198.51.100.30` | `198.51.100.1` |
| MedConnect Website (simulated) | `198.51.100.40` | `198.51.100.1` |
| PC0 (test client on R1) | `172.16.1.10` | `172.16.1.1` |

---

## 🌐 IP Addressing Plan

### Layer 3 SVI / Gateways (MLS-1 / MLS-2)
| VLAN | SVI / Gateway | Context |
|---|---|---|
| 10 | `10.0.10.1` | ICU & Emergency |
| 20 | `10.0.20.1` | Medical Staff |
| 30 | `10.0.30.1` | Admin & Billing |
| 40 | `10.0.40.1` | Guest Wi-Fi |
| 50 | `10.0.50.1` | Server Farm |
| 60 | `10.0.60.1` | Remote Clinic |

### Inter-Router / Inter-Switch Links
| Link | Network | Notes |
|---|---|---|
| R1 ↔ R2 | `203.0.113.0/30` | Serial, edge to core |
| R2 ↔ R3 | `192.168.12.0/30` | Serial, core to remote clinic |
| R2 ↔ MLS-1 | `192.168.100.0/30` | Routed Gigabit link |
| R1 ↔ ISP Cloud | `209.165.200.224/29` | Public-facing edge |
| R1 ↔ Switch0 (Internet sim) | `198.51.100.0/24` | Facebook/YouTube/MedConnect |
| R1 ↔ PC0 | `172.16.1.0/24` | Direct test client |

### End-Device (PC) Matrix
| Device | VLAN | IP Range | Gateway |
|---|---|---|---|
| PC-ICU1/2/3 | 10 | `10.0.10.11 – .13` | `10.0.10.1` |
| PC-MED1/2/3 | 20 | `10.0.20.11 – .13` | `10.0.20.1` |
| PC-ADM1/2/3 | 30 | `10.0.30.11 – .13` | `10.0.30.1` |
| PC-GST1/2 (DHCP) | 40 | `10.0.40.11 – .12` | `10.0.40.1` |
| PC-RMC1/2/3 | 60 | `10.0.60.11 – .13` | `10.0.60.1` |

---

## 🔀 Routing

### OSPF Area 0
Deployed across R2, R3, MLS-1, and MLS-2 for automatic convergence across all internal VLANs and the remote clinic.

```bash
R2(config)# router ospf 10
R2(config-router)# network 10.0.10.0   0.0.0.255 area 0
R2(config-router)# network 10.0.20.0   0.0.0.255 area 0
R2(config-router)# network 10.0.30.0   0.0.0.255 area 0
R2(config-router)# network 10.0.40.0   0.0.0.255 area 0
R2(config-router)# network 10.0.50.0   0.0.0.255 area 0
R2(config-router)# network 192.168.12.0  0.0.0.3 area 0
R2(config-router)# network 192.168.100.0 0.0.0.3 area 0
```

```bash
MLS-1(config)# router ospf 1
MLS-1(config-router)# network 10.0.10.0 0.0.0.255 area 0
MLS-1(config-router)# network 10.0.20.0 0.0.0.255 area 0
MLS-1(config-router)# network 10.0.30.0 0.0.0.255 area 0
MLS-1(config-router)# network 10.0.40.0 0.0.0.255 area 0
MLS-1(config-router)# network 10.0.50.0 0.0.0.255 area 0
MLS-1(config-router)# network 192.168.100.0 0.0.0.3 area 0
```

### Static Default Route (Edge Layer)
```bash
R2(config)# ip route 0.0.0.0 0.0.0.0 203.0.113.1
```

### Static Routing + Redistribution for the Internet Simulation Segment
```bash
R2(config)# ip route 172.16.1.0   255.255.255.0 203.0.113.1
R2(config)# ip route 198.51.100.0 255.255.255.0 203.0.113.1
R2(config)# router ospf 10
R2(config-router)# redistribute static subnets

R1(config)# ip route 10.0.0.0 255.0.0.0 203.0.113.2
```

---

## 🔐 Device Management & Security

### SSHv2 (Telnet disabled)
```bash
Router(config)# hostname R2-MainCore
R2-MainCore(config)# ip domain-name medconnect.com
R2-MainCore(config)# crypto key generate rsa
How many bits in the modulus [512]: 1024
R2-MainCore(config)# ip ssh version 2
R2-MainCore(config)# username medadmin privilege 15 secret MedPassSecure2026
R2-MainCore(config)# line vty 0 4
R2-MainCore(config-line)# login local
R2-MainCore(config-line)# transport input ssh
```

### VLAN & Trunk Configuration
```bash
MLS-1(config)# vlan 10
MLS-1(config-vlan)# name ICU
   ... (VLAN 20 MEDICAL, 30 ADMIN, 40 GUEST, 50 SERVERS, 60 CLINIC)

MLS-1(config)# interface range fa0/1 - 6
MLS-1(config-if-range)# switchport trunk encapsulation dot1q
MLS-1(config-if-range)# switchport mode trunk
MLS-1(config-if-range)# switchport trunk allowed vlan 10,20,30,40,50,60

SW-1(config)# interface range fa0/1 - 3
SW-1(config-if-range)# switchport mode access
SW-1(config-if-range)# switchport access vlan 10
SW-1(config-if-range)# spanning-tree portfast
SW-1(config-if-range)# spanning-tree bpduguard enable
```
> ⚠️ On 3560-series multilayer switches, `switchport mode trunk` is rejected while encapsulation is `Auto`. Set it explicitly first: `switchport trunk encapsulation dot1q`.

### DHCP Pool (Guest Wi-Fi — VLAN 40)
```
Pool:     GUEST
Network:  10.0.40.0
Mask:     255.255.255.0
Gateway:  10.0.40.1
DNS:      10.0.50.20
```

### Access Control Lists (ACLs)

| Rule | Policy |
|---|---|
| **Guest Isolation** | VLAN 40 (Guest Wi-Fi) can reach the Internet but not internal medical/admin subnets |
| **EHR Shielding** | Only VLAN 20 (Medical Staff) and VLAN 60 (Remote Clinic) may reach the EHR DB (`10.0.50.60`) |
| **Cross-Department Boundary** | VLAN 30 (Admin) is blocked from reaching VLAN 10 (ICU & Emergency) |
| **Infrastructure Defense** | Unauthorized cross-VLAN management traffic is explicitly denied |

```bash
ip access-list extended BLOCK_GUEST
 deny ip 10.0.40.0 0.0.0.255 10.0.10.0 0.0.0.255
 deny ip 10.0.40.0 0.0.0.255 10.0.20.0 0.0.0.255
 deny ip 10.0.40.0 0.0.0.255 10.0.30.0 0.0.0.255
 permit ip any any

ip access-list extended EHR_ACCESS
 permit ip 10.0.20.0 0.0.0.255 host 10.0.50.60
 permit ip 10.0.60.0 0.0.0.255 host 10.0.50.60
 deny   ip any host 10.0.50.60
 permit ip any any

ip access-list extended ADMIN_BLOCK_ICU
 deny   ip 10.0.30.0 0.0.0.255 10.0.10.0 0.0.0.255
 permit ip any any

interface vlan 40
 ip access-group BLOCK_GUEST in
interface vlan 20
 ip access-group EHR_ACCESS in
interface vlan 30
 ip access-group ADMIN_BLOCK_ICU in
interface vlan 60
 ip access-group EHR_ACCESS in
```

---

## 🌍 Bonus: Internet Access Simulation (via R1)

A simulated public-Internet segment was added on a previously unused R1 interface, letting every hospital VLAN browse simulated Facebook, YouTube, and the official MedConnect website by real domain name — plus a fully working internal e-mail system.

### DNS Records (External DNS — `198.51.100.10`)
| Record | Type | Resolves To |
|---|---|---|
| `www.facebook.com` | A | `198.51.100.20` |
| `www.youtube.com` | A | `198.51.100.30` |
| `www.medconnect.com` | A | `198.51.100.40` |
| `mail.medconnect.com` | A | `10.0.50.40` |

### Corporate Email Accounts (`medconnect.com`)
| Role | Email | Username |
|---|---|---|
| Chief Medical Director | `director@medconnect.com` | `director` |
| Patient Financial Invoicing Desk | `billing@medconnect.com` | `billing` |
| Emergency Room Fast Response Hub | `er_staff@medconnect.com` | `er_staff` |
| Infrastructure Systems Admin | `it_admin@medconnect.com` | `it_admin` |
| Remote Area Clinic Supervisor | `clinic_nurse@medconnect.com` | `clinic_nurse` |

Each PC's mail client points to `10.0.50.40` for incoming/outgoing mail, authenticating with the account username (not the full e-mail address) — test e-mails were successfully exchanged across VLANs.

---

## 🛠️ Implementation & Troubleshooting Log

Real issues hit (and fixed) while bringing the network online:

| Issue | Root Cause | Fix |
|---|---|---|
| BPDU/PVID errors on an access switch trunk | Uplink port to MLS was still access mode (VLAN 1) on one side | Matched trunk mode + allowed VLAN list on both ends |
| Port went `err-disabled` after enabling `bpduguard` | Trunk uplink port was accidentally caught in an access-mode `interface range` | Excluded uplink from the range; `shutdown` / `no shutdown` to recover |
| No OSPF route for VLAN 50 reaching R2 | `192.168.100.0/30` missing from MLS-1's OSPF `network` statements | Added the missing statement |
| MLS-1 ↔ MLS-2 VLAN 50 traffic failed | Uplink ports still in VLAN 1 (access), not trunking | Set `encapsulation dot1q` + `switchport mode trunk` with full VLAN list |
| Ping to new `198.51.100.0/24` segment failed | R2 had no return route to the new subnets | Added static routes on R2 + `redistribute static subnets` in OSPF |
| DNS/Email/Web servers unreachable despite correct IP | Server's own Default Gateway was blank / `0.0.0.0` | Set the correct gateway on each server |
| "SMTP authentication failure" on email client | Mail account didn't exist on the server, or credentials mismatched | Created matching user accounts for every mailbox used |

---

## ✅ Testing Checklist

- [x] PCs receive correct IP via DHCP (Guest VLAN 40)
- [x] Each PC can ping its own VLAN gateway (SVI)
- [x] Inter-VLAN routing works for allowed paths (per ACL policy)
- [x] Guest VLAN (40) cannot reach internal admin/medical subnets
- [x] Only VLAN 20 & VLAN 60 can reach the EHR Database Server
- [x] DNS resolution works for internal + simulated external domains
- [x] Web, Email, FTP, and DB servers reachable from permitted VLANs
- [x] SSH access works on routers/L3 switches (Telnet disabled)
- [x] OSPF neighbors form correctly (R2–R3, R2–MLS-1–MLS-2)
- [x] Internet simulation (Facebook/YouTube/MedConnect) loads from every VLAN
- [x] Corporate e-mail sent & received across VLANs

---

## 📌 Expected Outcomes

- Secure, segmented network across all specialized medical zones
- Automated client provisioning in the Guest zone via DHCP
- Fast internal name resolution for telehealth/hospital services via DNS
- Fault-tolerant inter-branch connectivity via OSPF Area 0
- Strict shielding of the EHR database from unauthorized devices via ACLs
- A realistic, working simulation of external Internet access and corporate e-mail

---

## 🧰 Tech Stack

- **Cisco Packet Tracer** — network simulation
- **OSPF** (Area 0) — dynamic routing
- **SSHv2** — secure device management
- **VLANs + 802.1Q Trunking** — Layer 2 segmentation
- **ACLs** — Layer 3 security policy
- **DHCP / DNS / HTTP / SMTP-POP3 / FTP** — hospital application services

---

## 📄 Full Report

The complete implementation report (with all CLI configs, addressing tables, and the topology diagram) is included in this repo: [`MedConnect_Project_Report.pdf`](./MedConnect_Project_Report.pdf)

---

## 👤 Author

**MD ALI HOSSAIN RAUNOK**
ID: 232071063 · Section: A · Batch: 33 · Semester: 6th
Course: Data Communication and Networking (CSE-3201)

---

## 📜 License

This project was built for academic purposes as part of a university networking lab course. Feel free to fork and adapt for your own learning.
