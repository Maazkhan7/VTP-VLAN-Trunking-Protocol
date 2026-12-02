<div align="center">

# 🔁 VTP: VLAN Trunking Protocol

### Server · Client · Transparent + Router-on-a-Stick + DHCP · Switching Series · Lab 6 · Cisco Packet Tracer

![Cisco](https://img.shields.io/badge/Cisco-IOS-1BA0D7?style=for-the-badge&logo=cisco&logoColor=white)
![Packet Tracer](https://img.shields.io/badge/Packet%20Tracer-Lab-049fd9?style=for-the-badge)
![VTP](https://img.shields.io/badge/VTP-Version%202-red?style=for-the-badge)
![Modes](https://img.shields.io/badge/Modes-Server%20%7C%20Client%20%7C%20Transparent-orange?style=for-the-badge)
![DHCP](https://img.shields.io/badge/DHCP-On%20Router-purple?style=for-the-badge)
![Level](https://img.shields.io/badge/Level-CCNA-green?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Verified-success?style=for-the-badge)

*Create a VLAN once. Let the network learn it.*

</div>

---

## 📑 Table of Contents
1. [Overview](#-overview)
2. [Topology](#-topology)
3. [Addressing and VLAN Tables](#-addressing-and-vlan-tables)
4. [VTP Theory](#-vtp-theory)
5. [Configuration](#-configuration)
6. [Verification: Stage by Stage](#-verification-stage-by-stage)
7. [Side-by-Side Comparison](#-side-by-side-comparison)
8. [DHCP Result and Why](#-dhcp-result-and-why)
9. [Key Takeaways](#-key-takeaways)
10. [Troubleshooting Notes](#-troubleshooting-notes)
11. [Next Labs](#-next-labs-in-the-switching-series)
12. [Author](#-author)

---

## 🎯 Overview

**VTP (VLAN Trunking Protocol)** is a Cisco protocol that copies the VLAN database from one switch to others in the same **VTP domain**, over trunk links. You create VLANs on one switch, and the rest learn them.

This lab uses all three VTP modes at once, plus a router that routes between VLANs and acts as the DHCP server.

| Item | Detail |
|---|---|
| Switches | Three Cisco 2950-24: **SW-A, SW-B, SW-C** |
| Router | Cisco 1941 **Router0**, router-on-a-stick with subinterfaces, also the **DHCP server** |
| VTP domain | `cisco` |
| VTP password | `cisco` (on all three) |
| VTP version | **2** |
| SW-B | VTP **server** |
| SW-A | VTP **client** |
| SW-C | VTP **transparent** |

---

## 🗺 Topology

```
                          ┌──────────────────────────────┐
                          │ Router0 (1941)               │
                          │ ROUTER USED AS DHCP SERVER   │
                          │  Gi0/0.10  192.168.1.1       │
                          │  Gi0/0.20  100.100.100.1     │
                          │  Gi0/0.30  192.168.3.1       │
                          │  Gi0/0.40  192.168.4.1       │
                          └───────────────┬──────────────┘
                                          │ trunk
 ┌──────────────┐   ═══ TRUNK ═══   ┌──────┴───────┐   ═══ TRUNK ═══   ┌──────────────┐
 │    SW-A      │◄─────────────────►│     SW-B     │◄─────────────────►│     SW-C     │
 │ MODE CLIENT  │                   │ MODE SERVER  │                   │ MODE TRANSPARENT│
 └─┬──┬──┬──┬───┘                   └─┬─────────┬──┘                   └──┬────────┬──┘
  PC0 PC1 PC2 PC3                    PC4       PC5                       PC6      PC7
 VLAN VLAN VLAN VLAN                VLAN 10   VLAN 20                   VLAN 30  VLAN 40
  10   10   20   20                192.168.1.0 100.100.100.0            192.168.3.0 192.168.4.0
```

---

## 📋 Addressing and VLAN Tables

### VLANs

| VLAN | Name | Network | Router gateway (subinterface) | Created on |
|---|---|---|---|---|
| 10 | SALE | 192.168.1.0/24 | Gi0/0.10 = 192.168.1.1 | **SW-B (server)** → learned by SW-A |
| 20 | HR | 100.100.100.0/24 | Gi0/0.20 = 100.100.100.1 | **SW-B (server)** → learned by SW-A |
| 30 | CISCO | 192.168.3.0/24 | Gi0/0.30 = 192.168.3.1 | **SW-C (local only)** |
| 40 | MS | 192.168.4.0/24 | Gi0/0.40 = 192.168.4.1 | **SW-C (local only)** |

### PCs

| PC | Switch | VLAN |
|---|---|---|
| PC0, PC1 | SW-A (client) | 10 |
| PC2, PC3 | SW-A (client) | 20 |
| PC4 | SW-B (server) | 10 |
| PC5 | SW-B (server) | 20 |
| PC6 | SW-C (transparent) | 30 |
| PC7 | SW-C (transparent) | 40 |

---

## 📚 VTP Theory

### The three modes

| | **Server** (SW-B) | **Client** (SW-A) | **Transparent** (SW-C) |
|---|---|---|---|
| Create / edit / delete VLANs | ✅ Yes | ❌ No | ✅ Yes, **locally only** |
| Sends its own updates | ✅ | ❌ | ❌ |
| **Learns** VLANs from others | ✅ | ✅ | ❌ **No** |
| **Forwards** others' updates | ✅ | ✅ | ✅ Yes (passes them through) |
| Stores VLANs | Yes | Yes | Yes (its own) |
| Config revision | Counts up | Copies the server | Always **0** |

### What must match

| Setting | Why |
|---|---|
| **Domain name** | Switches only accept updates from their own domain |
| **Password** | Used to compute the MD5 digest. A mismatch rejects the update |
| **Version** | Version 2 enabled on the server spreads to the clients |
| **Trunk links** | VTP only travels over trunks |

### The configuration revision number

| Rule | Meaning |
|---|---|
| Increases by 1 on every VLAN change | It measures how new the database is |
| **Highest revision wins** | A switch with a **higher** revision overwrites the others' VLANs |
| Danger | Plugging in a switch with a higher revision can **wipe out the VLANs** of the whole domain |

---

## ⚙️ Configuration

### Trunks (all switches, on the inter-switch and router-facing ports)

```
SWx(config)# interface <trunk port>
SWx(config-if)# switchport mode trunk
```
> A 2950 supports only 802.1Q, so no `switchport trunk encapsulation` command is needed.

### SW-B: VTP server and the VLANs

```
SW-B(config)# vtp mode server
SW-B(config)# vtp domain cisco
SW-B(config)# vtp version 2
SW-B(config)# vtp password cisco

SW-B(config)# vlan 10
SW-B(config-vlan)# name SALE
SW-B(config)# vlan 20
SW-B(config-vlan)# name HR
```

### SW-A: VTP client

```
SW-A(config)# vtp mode client
SW-A(config)# vtp password cisco
```
> No VLANs are created here. The domain name and the VLANs are **learned** from SW-B.

### SW-C: VTP transparent, with local VLANs

```
SW-C(config)# vtp mode transparent
SW-C(config)# vtp domain cisco
SW-C(config)# vtp password cisco

SW-C(config)# vlan 30
SW-C(config-vlan)# name CISCO
SW-C(config)# vlan 40
SW-C(config-vlan)# name MS
```

### Router0: router-on-a-stick

```
R1(config)# interface gigabitEthernet 0/0
R1(config-if)# no ip address
R1(config-if)# no shutdown

R1(config)# interface gigabitEthernet 0/0.10
R1(config-subif)# encapsulation dot1Q 10
R1(config-subif)# ip address 192.168.1.1 255.255.255.0

R1(config)# interface gigabitEthernet 0/0.20
R1(config-subif)# encapsulation dot1Q 20
R1(config-subif)# ip address 100.100.100.1 255.255.255.0

(.30 and .40 follow the same pattern: 192.168.3.1 and 192.168.4.1)
```

### DHCP pools on the router (example)
> The DHCP pools are not visible in the screenshots. Replace this block with your own.

```
R1(config)# ip dhcp excluded-address 192.168.1.1 192.168.1.10
R1(config)# ip dhcp pool VLAN10
R1(dhcp-config)# network 192.168.1.0 255.255.255.0
R1(dhcp-config)# default-router 192.168.1.1

(repeat for VLAN 20, 30 and 40 with their own networks)
```

> The access ports for the PCs must be placed in their VLANs with `switchport mode access` and `switchport access vlan <id>`.

### Config breakdown

| Command | Purpose |
|---|---|
| `vtp mode server / client / transparent` | Chooses the role of the switch |
| `vtp domain cisco` | The VTP domain (must match) |
| `vtp version 2` | VTP v2 (set on the server, learned by the clients) |
| `vtp password cisco` | Authentication for VTP updates |
| `encapsulation dot1Q 10` | Router subinterface for VLAN 10 |

---

## ✅ Verification: Stage by Stage

### 🔧 Stage 1: SW-B (server): password and the VLANs

```
SW-B(config)# vtp password cisco
Setting device VLAN database password to cisco

SW-B(config)# VLan 10
SW-B(config-vlan)# name SALE
SW-B(config)# VLan 20
SW-B(config-vlan)# NAme HR
SW-B(config-vlan)# exit
SW-B(config)# do wr
Building configuration...
[OK]
```

**Annotation:** VLAN 10 (SALE) and VLAN 20 (HR) are created **only here**, on the server.

---

### 🟢 Stage 2: SW-A (client) learned them automatically

```
SW-A# show vlan

VLAN Name      Status    Ports
---- --------- --------- ---------------------------------
1    default   active    Fa0/1 to Fa0/23
10   SALE      active
20   HR        active
1002 fddi-default active
1003 token-ring-default active
1004 fddinet-default active
1005 trnet-default active
```

**Annotations**
- **VLAN 10 SALE and VLAN 20 HR appear on SW-A.** Nobody typed them there.
- This is VTP: the VLAN database was **copied from the server** over the trunk.
- At this point the PC ports are still in VLAN 1. VTP creates the VLANs but does **not** assign ports to them.

---

### 🔴 Stage 3: SW-C (transparent): VLANs 10 and 20 did NOT arrive

```
SW-C(config)# vtp domain cisco
Domain name already set to cisco.
SW-C(config)# vtp password cisco
Setting device VLAN database password to cisco

SW-C# show vlan

VLAN Name      Status    Ports
---- --------- --------- ---------------------------------
1    default   active    Fa0/1 to Fa0/23
1002 fddi-default active
1003 token-ring-default active
1004 fddinet-default active
1005 trnet-default active
```

**Annotation:** Only the default VLANs. A transparent switch **does not apply** the server's updates.

---

### 🟡 Stage 4: SW-C creates its own local VLANs

```
SW-C# show vlan

VLAN Name      Status    Ports
---- --------- --------- ---------------------------------
1    default   active    Fa0/1 to Fa0/23
30   CISCO     active
40   MS        active
1002 fddi-default active
...
```

**Annotation:** VLANs **30 (CISCO) and 40 (MS)** exist **only on SW-C**. They are not advertised to the other switches, and SW-C still has no VLAN 10 or 20.

---

### 📊 Stage 5: VTP status on SW-B (server)

```
SW-B# show vtp status
VTP Version                     : 2
Configuration Revision          : 5
Maximum VLANs supported locally : 255
Number of existing VLANs        : 7
VTP Operating Mode              : Server
VTP Domain Name                 : cisco
VTP Pruning Mode                : Disabled
VTP V2 Mode                     : Enabled
VTP Traps Generation            : Disabled
MD5 digest                      : 0x7E 0xC4 0x92 0xDD 0x91 0x0F 0xD3 0x03
Configuration last modified by 0.0.0.0 at 3-1-93 00:21:44
Local updater ID is 0.0.0.0 (no valid interface found)
```

---

### 📊 Stage 6: VTP status on SW-A (client)

```
SW-A# show vtp status
VTP Version                     : 2
Configuration Revision          : 5
Maximum VLANs supported locally : 255
Number of existing VLANs        : 7
VTP Operating Mode              : Client
VTP Domain Name                 : cisco
VTP Pruning Mode                : Disabled
VTP V2 Mode                     : Enabled
VTP Traps Generation            : Disabled
MD5 digest                      : 0x7E 0xC4 0x92 0xDD 0x91 0x0F 0xD3 0x03
Configuration last modified by 0.0.0.0 at 3-1-93 00:21:44
```

**Annotations**
- **Revision 5 on both** SW-B and SW-A.
- **The MD5 digest is identical** (`0x7E 0xC4 0x92 0xDD 0x91 0x0F 0xD3 0x03`) on both switches, so their VLAN databases match exactly.
- The **same "last modified" time** shows that SW-A took its copy from SW-B.
- SW-A runs **VTP v2** although it was only told to be a client: the version is learned from the server.

---

### 📊 Stage 7: VTP status on SW-C (transparent)

```
SW-C# show vtp status
VTP Version                     : 2
Configuration Revision          : 0
Maximum VLANs supported locally : 255
Number of existing VLANs        : 7
VTP Operating Mode              : Transparent
VTP Domain Name                 : cisco
VTP Pruning Mode                : Disabled
VTP V2 Mode                     : Enabled
VTP Traps Generation            : Disabled
MD5 digest                      : 0x94 0x00 0x0C 0xB2 0xDE 0xEB 0xAA 0xDC
Configuration last modified by 0.0.0.0 at 3-1-93 00:11:04
```

**Annotations**
- **Operating Mode: Transparent**, with **Revision 0**. A transparent switch never counts revisions.
- The **MD5 digest is different** from SW-A and SW-B, so SW-C's database is not the same.
- 7 VLANs here are VLAN 1, 30, 40 and 1002 to 1005, while on the other two they are VLAN 1, 10, 20 and 1002 to 1005. The **count** matches, but the **contents** are different.

---

## 🔍 Side-by-Side Comparison

| | SW-B | SW-A | SW-C |
|---|---|---|---|
| **VTP mode** | **Server** | **Client** | **Transparent** |
| Domain | cisco | cisco | cisco |
| VTP version | 2 | 2 | 2 |
| **Config revision** | **5** | **5** | **0** |
| Number of VLANs | 7 | 7 | 7 |
| MD5 digest | `0x7E 0xC4 0x92 …` | `0x7E 0xC4 0x92 …` (**same**) | `0x94 0x00 0x0C …` (**different**) |
| VLANs present | 1, **10, 20**, 1002 to 1005 | 1, **10, 20**, 1002 to 1005 | 1, **30, 40**, 1002 to 1005 |
| Who created the VLANs | Itself | **Learned from SW-B** | Itself (local) |

---

## 📡 DHCP Result and Why

**What you observed**

| PCs | Switch | VLAN | Got an IP from the router? |
|---|---|---|---|
| PC0, PC1, PC2, PC3 | SW-A (client) | 10 and 20 | ✅ Yes |
| PC4, PC5 | SW-B (server) | 10 and 20 | ✅ Yes |
| PC6, PC7 | SW-C (transparent) | 30 and 40 | ❌ No |

> 📸 Add screenshots of the IP configuration on one PC from each group.

**Most likely reason**

```
 PC6 ──DHCP discover (VLAN 30)──► SW-C ──trunk──► SW-B ──► Router
                                                    │
                          SW-B has NO VLAN 30 in its database ✖
                          → frames for VLAN 30 are dropped here
```

| Step | What happens |
|---|---|
| 1 | VLANs 30 and 40 were created **only on SW-C** (transparent), so they are **not advertised** |
| 2 | SW-B (server) and SW-A (client) **do not have VLANs 30 and 40** in their databases |
| 3 | A switch **drops frames for a VLAN it doesn't know**, so SW-B cannot pass them on to the router |
| 4 | The router never receives the DHCP requests from VLAN 30 and 40, so those PCs get no address |

**What this shows**
- ✅ VTP **server and client** share VLANs, so their PCs work through the router.
- ✅ A **transparent** switch's VLANs stay **local**, which is exactly its purpose.
- ⚠️ If those VLANs must reach the router, they also have to **exist on the switch that connects to the router** (and be allowed on the trunks).

**Optional fix (follow-up test)**

```
SW-B(config)# vlan 30
SW-B(config-vlan)# name CISCO
SW-B(config)# vlan 40
SW-B(config-vlan)# name MS
```
> With VLANs 30 and 40 on the server, they also reach SW-A, and SW-C's PCs should receive addresses from the router. Check that the router has DHCP pools for those networks.

---

## 💡 Key Takeaways

| # | Takeaway |
|---|---|
| 1 | **VTP** copies the VLAN database over trunks inside one **domain** |
| 2 | **Server** creates VLANs, **client** learns them, **transparent** ignores updates but forwards them |
| 3 | **Domain name and password** must match |
| 4 | **Revision number:** the highest wins, so adding a switch with a higher number can overwrite everything |
| 5 | Identical **MD5 digests** prove two switches hold the same database |
| 6 | A **transparent** switch keeps **local** VLANs and its revision stays **0** |
| 7 | VTP creates VLANs but does **not** assign ports to them |
| 8 | A VLAN must exist on the switch **connected to the router**, or its traffic (including DHCP) is dropped |

---

## 🛠 Troubleshooting Notes

| Symptom | Check |
|---|---|
| Client doesn't learn VLANs | Is the link a **trunk**? Same **domain** and **password**? Is the server's revision higher? |
| VLANs don't appear on a transparent switch | Expected: transparent never learns them |
| DHCP not working for a VLAN | Does the VLAN exist on **every switch on the path to the router**? Is it **allowed on the trunks**? Does the router have a pool for it? |
| Revision number is 0 | The switch is **transparent** |
| Whole domain lost its VLANs | A switch with a **higher revision** was added: reset its revision before connecting |
| Can't create VLANs on a switch | It is a **client**, so create VLANs on the server |
| PC in the wrong VLAN | Check `switchport access vlan` on the port |

---

## 🚀 Next Labs in the Switching Series

- [x] Lab 1: 802.1Q trunk and native VLAN mismatch ✅
- [x] Lab 2: Inter-VLAN routing, one router interface per VLAN ✅
- [x] Lab 3: Router-on-a-stick with subinterfaces and an ACL ✅
- [x] Lab 4: SVI inter-VLAN routing on a multilayer switch ✅
- [x] Lab 5: SVI + core router with a routed port and EIGRP ✅
- [x] Lab 6: VTP (server, client, transparent) + router DHCP ✅
- [ ] EtherChannel
- [ ] Spanning tree basics

---

## 👨‍💻 Author

**Maaz Khan**
CCNA-certified Network & NOC Engineer · Lower Dir, KPK, Pakistan

[![LinkedIn](https://img.shields.io/badge/LinkedIn-maazkhanms-0A66C2?style=for-the-badge&logo=linkedin)](https://www.linkedin.com/in/maazkhanms)
[![GitHub](https://img.shields.io/badge/GitHub-maazkhanms-181717?style=for-the-badge&logo=github)](https://github.com/maazkhanms)

⭐ If this lab helped you, give the repo a star!
