# Networking Notes for Network Engineers
### Practical guide with Cisco Packet Tracer (VLAN, STP, EtherChannel, OSPF, EIGRP, BGP, NAT, DHCP, ACL, HSRP and more)

---

## Table of Contents

1. [Packet Tracer Basics](#1-packet-tracer-basics)
2. [Networking Fundamentals (Quick Revision)](#2-networking-fundamentals-quick-revision)
3. [Cisco IOS CLI Essentials](#3-cisco-ios-cli-essentials)
4. [Lab 1: Basic Device Configuration](#4-lab-1-basic-device-configuration)
5. [Lab 2: VLANs and Trunking](#5-lab-2-vlans-and-trunking)
6. [Lab 3: Inter-VLAN Routing](#6-lab-3-inter-vlan-routing)
7. [Lab 4: STP, EtherChannel, Port Security](#7-lab-4-stp-etherchannel-port-security)
8. [Lab 5: Static and Default Routing](#8-lab-5-static-and-default-routing)
9. [Lab 6: OSPF](#9-lab-6-ospf)
10. [Lab 7: EIGRP](#10-lab-7-eigrp)
11. [Lab 8: BGP (eBGP and iBGP)](#11-lab-8-bgp-ebgp-and-ibgp)
12. [Lab 9: Route Redistribution](#12-lab-9-route-redistribution)
13. [Lab 10: DHCP and DHCP Relay](#13-lab-10-dhcp-and-dhcp-relay)
14. [Lab 11: NAT / PAT](#14-lab-11-nat--pat)
15. [Lab 12: ACLs](#15-lab-12-acls)
16. [Lab 13: HSRP (First Hop Redundancy)](#16-lab-13-hsrp-first-hop-redundancy)
17. [Lab 14: SSH, NTP, Syslog, CDP/LLDP](#17-lab-14-ssh-ntp-syslog-cdplldp)
18. [Lab 15: IPv6 Basics and OSPFv3](#18-lab-15-ipv6-basics-and-ospfv3)
19. [Troubleshooting Methodology](#19-troubleshooting-methodology)
20. [Command Cheat Sheet](#20-command-cheat-sheet)
21. [Practice Projects and Next Steps](#21-practice-projects-and-next-steps)

---

## 1. Packet Tracer Basics

**Cisco Packet Tracer (PT)** is a free network simulator from Cisco Networking Academy. It lets you build topologies, configure real IOS-style CLI, and simulate traffic.

### 1.1 Getting started
1. Create a free account at [skillsforall.com](https://www.skillsforall.com) / Cisco Networking Academy.
2. Download and install Packet Tracer.
3. Sign in and open a blank workspace.

### 1.2 Interface tour
| Area | Purpose |
|---|---|
| Bottom-left palette | Device categories (Routers, Switches, End Devices, Connections) |
| Workspace | Drag devices and draw links |
| Realtime / Simulation toggle (bottom-right) | Realtime = normal; Simulation = packet-by-packet visualization |
| Envelope icon (Add Simple PDU) | Quick ping test between two devices |
| Magnifier / Inspect | View routing tables, ARP tables, etc. from the GUI |

### 1.3 Recommended devices
| Role | Device |
|---|---|
| Router | ISR4331 or 2911 (supports OSPF, EIGRP, BGP) |
| L2 Switch | 2960-24TT |
| L3 Switch | 3560-24PS (supports `ip routing`, SVIs, OSPF, EIGRP) |
| PC / Laptop | Generic PC |
| Server | Server-PT (DHCP, DNS, HTTP, FTP services) |

### 1.4 Cable selection
| Cable | When to use |
|---|---|
| **Copper Straight-Through** | Different device types (PC to Switch, Switch to Router) |
| **Copper Cross-Over** | Same device types (Switch to Switch, Router to Router, PC to Router) |
| **Console (blue)** | PC RS-232 to device Console port (use Terminal app) |
| **Serial DCE/DTE** | Router-to-router WAN links (set clock rate on DCE side) |
| **Automatic Connection (lightning bolt)** | Lets PT pick the cable. Fine for quick labs |

> **Tip:** Newer ISR routers may need serial/HWIC modules added. Power off the device, drag the module in, power on. Otherwise use Gigabit links, which is simpler.

### 1.5 Opening the CLI
Click device, then **CLI** tab. Press Enter at "Press RETURN to get started". Answer `no` to the initial configuration dialog.

### 1.6 Saving work
- In PT: `File > Save` (`.pkt` file).
- On devices: `copy running-config startup-config` (or `write memory`). **If you don't do this, config is lost on device reload.**

---

## 2. Networking Fundamentals (Quick Revision)

### 2.1 OSI vs TCP/IP
| # | OSI Layer | TCP/IP Layer | PDU | Examples |
|---|---|---|---|---|
| 7 | Application | Application | Data | HTTP, DNS, DHCP, SSH, Telnet |
| 6 | Presentation | Application | Data | TLS, JPEG, encryption |
| 5 | Session | Application | Data | NetBIOS, RPC |
| 4 | Transport | Transport | Segment | TCP, UDP |
| 3 | Network | Internet | Packet | IP, ICMP, OSPF, BGP |
| 2 | Data Link | Network Access | Frame | Ethernet, VLAN, STP, ARP |
| 1 | Physical | Network Access | Bits | Cables, hubs, signals |

### 2.2 Common ports
| Port | Protocol | Port | Protocol |
|---|---|---|---|
| 20/21 | FTP | 67/68 | DHCP |
| 22 | SSH | 80 | HTTP |
| 23 | Telnet | 110 | POP3 |
| 25 | SMTP | 123 | NTP |
| 53 | DNS | 161/162 | SNMP |
| 179 | **BGP (TCP)** | 443 | HTTPS |
| 89 | OSPF (IP protocol 89, not a port) | 514 | Syslog (UDP) |

### 2.3 IPv4 addressing and subnetting
| Class | Range | Default mask | Private range |
|---|---|---|---|
| A | 1.0.0.0 to 126.255.255.255 | /8 | 10.0.0.0/8 |
| B | 128.0.0.0 to 191.255.255.255 | /16 | 172.16.0.0/12 |
| C | 192.0.0.0 to 223.255.255.255 | /24 | 192.168.0.0/16 |

**Subnetting formula**
- Hosts per subnet = `2^h - 2` (h = host bits)
- Number of subnets = `2^s` (s = borrowed bits)
- Block size = `256 - interesting octet of mask`

**Quick table**
| CIDR | Mask | Hosts | Block |
|---|---|---|---|
| /24 | 255.255.255.0 | 254 | 256 |
| /25 | 255.255.255.128 | 126 | 128 |
| /26 | 255.255.255.192 | 62 | 64 |
| /27 | 255.255.255.224 | 30 | 32 |
| /28 | 255.255.255.240 | 14 | 16 |
| /29 | 255.255.255.248 | 6 | 8 |
| /30 | 255.255.255.252 | 2 | 4 |

**Example:** Split `192.168.1.0/24` into 4 subnets, so borrow 2 bits and use /26:
- 192.168.1.0/26 (hosts .1 to .62)
- 192.168.1.64/26 (hosts .65 to .126)
- 192.168.1.128/26 (hosts .129 to .190)
- 192.168.1.192/26 (hosts .193 to .254)

### 2.4 Administrative Distance (AD)
| Source | AD |
|---|---|
| Connected | 0 |
| Static | 1 |
| eBGP | 20 |
| EIGRP (internal) | 90 |
| OSPF | 110 |
| RIP | 120 |
| EIGRP (external) | 170 |
| iBGP | 200 |

Lower AD wins when the same prefix is learned from multiple sources. For the same protocol, the lowest metric wins.

---

## 3. Cisco IOS CLI Essentials

### 3.1 Modes
| Mode | Prompt | Enter with |
|---|---|---|
| User EXEC | `Router>` | Default on login |
| Privileged EXEC | `Router#` | `enable` |
| Global Config | `Router(config)#` | `configure terminal` (`conf t`) |
| Interface Config | `Router(config-if)#` | `interface g0/0` |
| Line Config | `Router(config-line)#` | `line vty 0 4` |
| Router Config | `Router(config-router)#` | `router ospf 1` |

### 3.2 Handy tricks
```text
?                 ! context help
Tab               ! autocomplete
conf t            ! abbreviation
do show run       ! run EXEC commands from config mode
no <command>      ! negate/remove
end  (or Ctrl+Z)  ! jump to privileged EXEC
exit              ! go back one level
show run | include ospf   ! filter output (include / begin / section / exclude)
terminal length 0         ! disable paging
```

### 3.3 Show commands you will use constantly
```text
show running-config
show startup-config
show ip interface brief
show interfaces g0/0
show ip route
show vlan brief
show interfaces trunk
show mac address-table
show arp
show cdp neighbors detail
show version
```

---

## 4. Lab 1: Basic Device Configuration

### Topology
```text
[PC0] ---- [Switch0] ---- [Router0] ---- [Switch1] ---- [PC1]
```

### 4.1 Router basic config
```text
Router> enable
Router# configure terminal
Router(config)# hostname R1
R1(config)# no ip domain-lookup            ! stops DNS lookup on typos
R1(config)# enable secret Cisco@123        ! encrypted privileged password
R1(config)# service password-encryption    ! encrypts plaintext passwords
R1(config)# banner motd #Authorized Access Only#

R1(config)# line console 0
R1(config-line)# password cisco
R1(config-line)# login
R1(config-line)# logging synchronous
R1(config-line)# exit

R1(config)# line vty 0 4
R1(config-line)# password cisco
R1(config-line)# login
R1(config-line)# transport input ssh telnet
R1(config-line)# exit

R1(config)# interface g0/0
R1(config-if)# description LAN-A
R1(config-if)# ip address 192.168.1.1 255.255.255.0
R1(config-if)# no shutdown
R1(config-if)# exit

R1(config)# interface g0/1
R1(config-if)# description LAN-B
R1(config-if)# ip address 192.168.2.1 255.255.255.0
R1(config-if)# no shutdown
R1(config-if)# end
R1# copy running-config startup-config
```

### 4.2 PC configuration
Click PC, **Desktop > IP Configuration**, choose Static:
- PC0: IP `192.168.1.10`, Mask `255.255.255.0`, Gateway `192.168.1.1`
- PC1: IP `192.168.2.10`, Mask `255.255.255.0`, Gateway `192.168.2.1`

### 4.3 Verify
```text
R1# show ip interface brief
R1# show ip route
PC> ping 192.168.2.10
```

**Expected:** first ping may time out because of ARP, and the rest succeed.

### 4.4 Switch management IP (SVI)
```text
Switch(config)# hostname SW1
SW1(config)# interface vlan 1
SW1(config-if)# ip address 192.168.1.2 255.255.255.0
SW1(config-if)# no shutdown
SW1(config-if)# exit
SW1(config)# ip default-gateway 192.168.1.1
```

---

## 5. Lab 2: VLANs and Trunking

### Concepts
- **VLAN**: logical broadcast domain at Layer 2. Different VLANs cannot talk without a Layer 3 device.
- **Access port**: carries one VLAN, untagged. Connects to end devices.
- **Trunk port**: carries multiple VLANs, tagged with **802.1Q**. Connects switch to switch or switch to router.
- **Native VLAN**: the VLAN whose frames are sent untagged on a trunk (default VLAN 1). Best practice is to change it to an unused VLAN.

### Topology
```text
 PC1 (VLAN10) --\                          /-- PC3 (VLAN10)
                 [SW1] ===== trunk ===== [SW2]
 PC2 (VLAN20) --/                          \-- PC4 (VLAN20)
```

### Addressing plan
| VLAN | Name | Subnet |
|---|---|---|
| 10 | SALES | 192.168.10.0/24 |
| 20 | HR | 192.168.20.0/24 |
| 99 | NATIVE | (unused) |

### Configuration (do on both SW1 and SW2)
```text
SW1(config)# vlan 10
SW1(config-vlan)# name SALES
SW1(config-vlan)# vlan 20
SW1(config-vlan)# name HR
SW1(config-vlan)# vlan 99
SW1(config-vlan)# name NATIVE
SW1(config-vlan)# exit

! Access ports
SW1(config)# interface range f0/1 - 5
SW1(config-if-range)# switchport mode access
SW1(config-if-range)# switchport access vlan 10
SW1(config-if-range)# exit

SW1(config)# interface range f0/6 - 10
SW1(config-if-range)# switchport mode access
SW1(config-if-range)# switchport access vlan 20
SW1(config-if-range)# exit

! Trunk port
SW1(config)# interface g0/1
SW1(config-if)# switchport mode trunk
SW1(config-if)# switchport trunk native vlan 99
SW1(config-if)# switchport trunk allowed vlan 10,20,99
SW1(config-if)# exit
```

> On PT 2960 switches the trunk may need `switchport trunk encapsulation dot1q` only on 3560/L3 switches (2960 supports only dot1q, so the command is not needed or accepted).

### Verification
```text
SW1# show vlan brief
SW1# show interfaces trunk
SW1# show interfaces f0/1 switchport
```

PC1 (VLAN10, 192.168.10.1) and PC3 (VLAN10, 192.168.10.2) should ping each other. PC1 and PC2 (different VLANs) **cannot** until inter-VLAN routing is set up.

### 5.1 VTP (optional, know the concept)
```text
SW1(config)# vtp mode server
SW1(config)# vtp domain LAB
SW1(config)# vtp password cisco
SW2(config)# vtp mode client
SW2(config)# vtp domain LAB
SW2(config)# vtp password cisco
SW2# show vtp status
```
> **Warning:** In production many engineers prefer `vtp mode transparent` (or off) because a switch with a higher revision number can overwrite the whole VLAN database.

---

## 6. Lab 3: Inter-VLAN Routing

### Method A: Router-on-a-Stick (ROAS)
One physical router interface is split into **sub-interfaces**, one per VLAN.

```text
PCs --- [SW1] ---trunk--- g0/0 [R1]
```

**Switch side:** port to router must be a trunk.
```text
SW1(config)# interface g0/1
SW1(config-if)# switchport mode trunk
```

**Router side:**
```text
R1(config)# interface g0/0
R1(config-if)# no shutdown          ! physical interface up, NO IP address

R1(config)# interface g0/0.10
R1(config-subif)# encapsulation dot1Q 10
R1(config-subif)# ip address 192.168.10.1 255.255.255.0

R1(config)# interface g0/0.20
R1(config-subif)# encapsulation dot1Q 20
R1(config-subif)# ip address 192.168.20.1 255.255.255.0

R1(config)# interface g0/0.99
R1(config-subif)# encapsulation dot1Q 99 native
```

PC gateways: VLAN10 uses `192.168.10.1`, VLAN20 uses `192.168.20.1`.

### Method B: Layer 3 Switch with SVIs (preferred in real networks)
```text
L3SW(config)# ip routing                       ! enables routing on the switch

L3SW(config)# vlan 10
L3SW(config-vlan)# vlan 20
L3SW(config-vlan)# exit

L3SW(config)# interface vlan 10
L3SW(config-if)# ip address 192.168.10.1 255.255.255.0
L3SW(config-if)# no shutdown

L3SW(config)# interface vlan 20
L3SW(config-if)# ip address 192.168.20.1 255.255.255.0
L3SW(config-if)# no shutdown
```

An SVI only comes **up/up** if the VLAN exists and at least one active port is in that VLAN (or on a trunk carrying it).

**Routed port on an L3 switch (uplink to router):**
```text
L3SW(config)# interface g0/1
L3SW(config-if)# no switchport
L3SW(config-if)# ip address 10.0.0.2 255.255.255.252
```

### Verify
```text
R1# show ip route
R1# show ip interface brief
PC1> ping 192.168.20.10
```

---

## 7. Lab 4: STP, EtherChannel, Port Security

### 7.1 Spanning Tree Protocol (STP)
STP prevents Layer 2 loops by blocking redundant links. One **root bridge** is elected (lowest Bridge ID = priority + MAC).

**Port roles:** Root, Designated, Alternate (blocked), Backup.
**Port states (classic STP):** Blocking, Listening, Learning, Forwarding, Disabled. Rapid PVST+ uses Discarding, Learning, Forwarding.

```text
SW1(config)# spanning-tree mode rapid-pvst

! Make SW1 root for VLAN 10 and 20
SW1(config)# spanning-tree vlan 10,20 root primary
! Make SW2 the backup root
SW2(config)# spanning-tree vlan 10,20 root secondary

! Manual priority alternative (multiples of 4096)
SW1(config)# spanning-tree vlan 10 priority 4096

! Edge ports (to PCs)
SW1(config)# interface range f0/1 - 10
SW1(config-if-range)# spanning-tree portfast
SW1(config-if-range)# spanning-tree bpduguard enable
```

**Verify**
```text
SW1# show spanning-tree
SW1# show spanning-tree vlan 10
SW1# show spanning-tree summary
```

**Lab idea:** connect SW1 and SW2 with two cables, run `show spanning-tree` and observe which port is blocked.

### 7.2 EtherChannel (link aggregation)
Bundles multiple physical links into one logical link (more bandwidth + redundancy). Both ends must match speed, duplex, VLAN and trunk settings.

| Protocol | Modes |
|---|---|
| **LACP** (IEEE 802.3ad) | `active` / `passive` |
| **PAgP** (Cisco) | `desirable` / `auto` |
| Static | `on` |

```text
! Configure on BOTH switches
SW1(config)# interface range g0/1 - 2
SW1(config-if-range)# channel-group 1 mode active
SW1(config-if-range)# exit
SW1(config)# interface port-channel 1
SW1(config-if)# switchport mode trunk
SW1(config-if)# switchport trunk allowed vlan 10,20,99
```

```text
SW1# show etherchannel summary     ! look for flags (SU) = Layer2, In use
SW1# show interfaces port-channel 1
```
> Valid pairs: active+active, active+passive, desirable+desirable, desirable+auto. passive+passive and auto+auto never form.

### 7.3 Port Security
```text
SW1(config)# interface f0/1
SW1(config-if)# switchport mode access
SW1(config-if)# switchport port-security
SW1(config-if)# switchport port-security maximum 2
SW1(config-if)# switchport port-security mac-address sticky
SW1(config-if)# switchport port-security violation shutdown   ! or restrict / protect
```
```text
SW1# show port-security
SW1# show port-security interface f0/1
! Recover from err-disabled:
SW1(config-if)# shutdown
SW1(config-if)# no shutdown
```

**Other L2 hardening:** shut unused ports and put them in an unused VLAN, disable DTP with `switchport nonegotiate`, change the native VLAN, enable DHCP snooping and Dynamic ARP Inspection (DAI) where supported.

---

## 8. Lab 5: Static and Default Routing

### Topology
```text
LAN1 192.168.1.0/24 -- [R1] --10.0.0.0/30-- [R2] -- LAN2 192.168.2.0/24
                    g0/0  g0/1         g0/0   g0/1
```

### Interfaces
```text
R1(config)# interface g0/0
R1(config-if)# ip address 192.168.1.1 255.255.255.0
R1(config-if)# no shutdown
R1(config)# interface g0/1
R1(config-if)# ip address 10.0.0.1 255.255.255.252
R1(config-if)# no shutdown

R2(config)# interface g0/0
R2(config-if)# ip address 10.0.0.2 255.255.255.252
R2(config-if)# no shutdown
R2(config)# interface g0/1
R2(config-if)# ip address 192.168.2.1 255.255.255.0
R2(config-if)# no shutdown
```

### Static routes
```text
! Syntax: ip route <network> <mask> <next-hop | exit-interface> [AD]
R1(config)# ip route 192.168.2.0 255.255.255.0 10.0.0.2
R2(config)# ip route 192.168.1.0 255.255.255.0 10.0.0.1
```

### Default route (stub networks)
```text
R1(config)# ip route 0.0.0.0 0.0.0.0 10.0.0.2
```

### Floating static route (backup)
```text
R1(config)# ip route 192.168.2.0 255.255.255.0 10.0.1.2 150   ! AD 150, only used if primary fails
```

### Serial link note
```text
R1(config)# interface s0/0/0
R1(config-if)# ip address 10.0.0.1 255.255.255.252
R1(config-if)# clock rate 64000       ! only on the DCE side
R1(config-if)# no shutdown
```

### Verify
```text
R1# show ip route static
R1# traceroute 192.168.2.10
```
Routes marked `S` = static, `S*` = default, `C` = connected, `L` = local.

---

## 9. Lab 6: OSPF

### Concepts
- **Link-state**, open standard, uses **Dijkstra SPF**, AD **110**, metric is **cost** (reference bandwidth 100 Mbps by default; cost = ref-bw / interface-bw).
- Hello 10s / Dead 40s on broadcast and point-to-point links.
- **Neighbor states:** Down, Init, 2-Way, ExStart, Exchange, Loading, Full.
- **DR/BDR** are elected on broadcast multi-access networks (highest priority, then highest Router ID). DROTHERs stay in 2-Way with each other.
- **Router ID** order: manual `router-id`, then highest loopback IP, then highest active interface IP.
- **Area 0** is the backbone. All other areas must connect to Area 0 (via an ABR).

**LSA types (essentials)**
| Type | Name | Originated by |
|---|---|---|
| 1 | Router LSA | Every router (within area) |
| 2 | Network LSA | DR |
| 3 | Summary LSA | ABR |
| 4 | ASBR Summary | ABR |
| 5 | External LSA | ASBR |

### 9.1 Single-area OSPF
```text
        192.168.1.0/24            10.0.12.0/30              10.0.23.0/30           192.168.3.0/24
 PC1 --- [R1] ------------------------ [R2] ------------------------ [R3] --- PC3
```
Give each router a loopback: R1 = 1.1.1.1, R2 = 2.2.2.2, R3 = 3.3.3.3.

```text
R1(config)# interface loopback 0
R1(config-if)# ip address 1.1.1.1 255.255.255.255

R1(config)# router ospf 1
R1(config-router)# router-id 1.1.1.1
R1(config-router)# network 192.168.1.0 0.0.0.255 area 0
R1(config-router)# network 10.0.12.0 0.0.0.3 area 0
R1(config-router)# network 1.1.1.1 0.0.0.0 area 0
R1(config-router)# passive-interface g0/0          ! no hellos towards LAN
R1(config-router)# auto-cost reference-bandwidth 10000   ! set same on ALL routers
```

**Alternative: enable per interface (cleaner)**
```text
R1(config)# interface g0/1
R1(config-if)# ip ospf 1 area 0
```

Repeat on R2 and R3 with their own networks. Process ID (1) is locally significant, area ID must match between neighbors.

### 9.2 Verification
```text
R1# show ip ospf neighbor
R1# show ip ospf interface brief
R1# show ip ospf database
R1# show ip route ospf
R1# show ip protocols
R1# debug ip ospf adj      ! use sparingly, then "undebug all"
```
OSPF routes appear as `O` (intra-area), `O IA` (inter-area), `O E1/E2` (external).

### 9.3 Tweaks
```text
! Change interface cost
R1(config-if)# ip ospf cost 50
! Influence DR election (0 = never DR)
R1(config-if)# ip ospf priority 100
! Point-to-point behaviour on Ethernet (skips DR/BDR election)
R1(config-if)# ip ospf network point-to-point
! Timers (must match on both ends)
R1(config-if)# ip ospf hello-interval 5
R1(config-if)# ip ospf dead-interval 20
! Originate a default route into OSPF
R1(config-router)# default-information originate
! Authentication (MD5)
R1(config-if)# ip ospf message-digest-key 1 md5 MySecret
R1(config-if)# ip ospf authentication message-digest
```

### 9.4 Multi-area OSPF
```text
             Area 1                    Area 0                    Area 2
 LAN1 --- [R1] ---------- [R2 = ABR] ---------- [R3 = ABR] ---------- [R4] --- LAN2
```
```text
R2(config)# router ospf 1
R2(config-router)# network 10.0.12.0 0.0.0.3 area 1
R2(config-router)# network 10.0.23.0 0.0.0.3 area 0

R3(config)# router ospf 1
R3(config-router)# network 10.0.23.0 0.0.0.3 area 0
R3(config-router)# network 10.0.34.0 0.0.0.3 area 2

! Summarize at the ABR (area 1 routes advertised into backbone)
R2(config-router)# area 1 range 192.168.0.0 255.255.252.0
```
R1 will see Area 2 prefixes as `O IA`. Check with `show ip ospf` (look for "It is an area border router").

### 9.5 Common OSPF neighbor problems
| Symptom | Likely cause |
|---|---|
| Stuck in Init | Hellos only one way (ACL, wrong interface, passive) |
| Stuck in 2-Way | Normal for DROTHER to DROTHER on broadcast |
| Stuck in ExStart/Exchange | MTU mismatch |
| No neighbor | Area, subnet, hello/dead timers, authentication or network type mismatch; duplicate Router IDs |

---

## 10. Lab 7: EIGRP

### Concepts
- Cisco-developed advanced distance-vector (now open for use). AD **90** internal / **170** external.
- Uses **DUAL**; metric is based on bandwidth and delay (classic: K1 and K3 by default).
- **Successor** = best route, **Feasible Successor** = loop-free backup.
- Hello 5s / Hold 15s on fast links.

```text
R1(config)# router eigrp 100
R1(config-router)# eigrp router-id 1.1.1.1
R1(config-router)# network 192.168.1.0 0.0.0.255
R1(config-router)# network 10.0.12.0 0.0.0.3
R1(config-router)# no auto-summary
R1(config-router)# passive-interface g0/0
```
> The AS number (100) **must match** on neighbors.

```text
R1# show ip eigrp neighbors
R1# show ip eigrp topology
R1# show ip route eigrp
R1# show ip protocols
```
Routes appear as `D` (internal) and `D EX` (external).

**Manual summary:**
```text
R1(config-if)# ip summary-address eigrp 100 192.168.0.0 255.255.252.0
```
**Default route into EIGRP:** `ip route 0.0.0.0 0.0.0.0 <next-hop>` then `redistribute static` under `router eigrp`, or use `network 0.0.0.0` on the exit interface.

---

## 11. Lab 8: BGP (eBGP and iBGP)

### Concepts
- **BGP** = path-vector, the routing protocol of the Internet. Runs over **TCP 179**. Neighbors are configured **manually**.
- **AS (Autonomous System):** public ASNs 1 to 64495; private 64512 to 65534 (and 4200000000+ for 32-bit).
- **eBGP:** between different ASes (AD 20). TTL is 1 by default, so neighbors are normally directly connected. **iBGP:** within the same AS (AD 200).
- **iBGP split-horizon rule:** a route learned from an iBGP peer is **not** advertised to another iBGP peer. Fix: full mesh, route reflectors, or confederations.
- **next-hop** is **not** changed for iBGP-learned routes by default, so use `next-hop-self` on the border router.
- BGP only advertises a `network` statement if the **exact prefix exists in the routing table**.

**Best-path selection (memorize WLLA OMNI):**
1. **W**eight (Cisco-proprietary, local to router, higher wins)
2. **L**ocal Preference (higher wins, shared inside AS)
3. **L**ocally originated (network/redistribute/aggregate)
4. **A**S-Path length (shorter wins)
5. **O**rigin (IGP < EGP < Incomplete)
6. **M**ED (lower wins, hint to neighboring AS)
7. e**B**GP over iBGP
8. IGP metric to next hop (lower wins)
9. then older route / lowest Router ID tie-breakers

### 11.1 Lab: eBGP between two ISPs
```text
 AS 65001                                   AS 65002
 LAN 192.168.1.0/24 --[R1]----203.0.113.0/30----[R2]-- LAN 192.168.2.0/24
                    .1                          .2
```

**Interfaces**
```text
R1(config)# interface g0/0
R1(config-if)# ip address 192.168.1.1 255.255.255.0
R1(config-if)# no shutdown
R1(config)# interface g0/1
R1(config-if)# ip address 203.0.113.1 255.255.255.252
R1(config-if)# no shutdown

R2(config)# interface g0/0
R2(config-if)# ip address 192.168.2.1 255.255.255.0
R2(config-if)# no shutdown
R2(config)# interface g0/1
R2(config-if)# ip address 203.0.113.2 255.255.255.252
R2(config-if)# no shutdown
```

**BGP**
```text
R1(config)# router bgp 65001
R1(config-router)# bgp router-id 1.1.1.1
R1(config-router)# neighbor 203.0.113.2 remote-as 65002
R1(config-router)# network 192.168.1.0 mask 255.255.255.0

R2(config)# router bgp 65002
R2(config-router)# bgp router-id 2.2.2.2
R2(config-router)# neighbor 203.0.113.1 remote-as 65001
R2(config-router)# network 192.168.2.0 mask 255.255.255.0
```
The network statement requires the prefix to be in the routing table. A connected LAN is fine. For an aggregate or a prefix that is not directly connected, add a null route:
```text
R1(config)# ip route 10.10.0.0 255.255.0.0 Null0
R1(config-router)# network 10.10.0.0 mask 255.255.0.0
```

**Verify**
```text
R1# show ip bgp summary          ! State/PfxRcd shows a number when Established
R1# show ip bgp
R1# show ip bgp neighbors 203.0.113.2
R1# show ip route bgp            ! routes marked B
R1# clear ip bgp * soft          ! re-process policy without resetting the session
```
In `show ip bgp summary` a **number** under *State/PfxRcd* means the session is Established. Words like `Idle`, `Active` or `Connect` mean it is not.

### 11.2 Lab: iBGP with loopbacks inside AS 65001
```text
              AS 65001                         AS 65002
 [R1] -------- [R3] ============================ [R2]
 (iBGP via loopbacks)     eBGP 203.0.113.0/30
```
Run an IGP (OSPF) inside the AS so loopbacks are reachable, then:
```text
R1(config)# router bgp 65001
R1(config-router)# neighbor 3.3.3.3 remote-as 65001
R1(config-router)# neighbor 3.3.3.3 update-source loopback 0

R3(config)# router bgp 65001
R3(config-router)# neighbor 1.1.1.1 remote-as 65001
R3(config-router)# neighbor 1.1.1.1 update-source loopback 0
R3(config-router)# neighbor 1.1.1.1 next-hop-self       ! so R1 can reach eBGP routes
R3(config-router)# neighbor 203.0.113.2 remote-as 65002
```
**eBGP via loopbacks** also needs `neighbor x.x.x.x ebgp-multihop 2` plus static routes to the peer loopback.

### 11.3 Influencing paths with route-maps
**Local Preference (outbound choice inside your AS)**
```text
R1(config)# route-map SET-LP permit 10
R1(config-route-map)# set local-preference 200
R1(config)# router bgp 65001
R1(config-router)# neighbor 203.0.113.2 route-map SET-LP in
```

**AS-Path prepending (make a path less attractive to others)**
```text
R1(config)# route-map PREPEND permit 10
R1(config-route-map)# set as-path prepend 65001 65001 65001
R1(config)# router bgp 65001
R1(config-router)# neighbor 203.0.113.2 route-map PREPEND out
```

**Prefix filtering**
```text
R1(config)# ip prefix-list ALLOW-LAN seq 5 permit 192.168.1.0/24
R1(config)# route-map OUT-FILTER permit 10
R1(config-route-map)# match ip address prefix-list ALLOW-LAN
R1(config)# router bgp 65001
R1(config-router)# neighbor 203.0.113.2 route-map OUT-FILTER out
```
After applying policy: `clear ip bgp * soft` (add `in` or `out` as required).

**Authentication**
```text
R1(config-router)# neighbor 203.0.113.2 password MyBGPpass
```

### 11.4 Common BGP troubleshooting
| Symptom | Check |
|---|---|
| Session stuck in Active/Idle | IP reachability, correct `remote-as`, ACLs blocking TCP 179, `update-source`, multihop for non-direct eBGP |
| Established but prefix not advertised | Is the exact prefix (mask included) in the routing table? Missing `network`? Outbound filter? |
| iBGP route not usable | Next hop unreachable, so use `next-hop-self` or advertise the link into the IGP |
| Prefix learned but not installed | Better AD route exists (e.g. IGP), or next hop is unreachable |

---

## 12. Lab 9: Route Redistribution

Used to share routes between routing domains (e.g. OSPF to EIGRP, static to OSPF, OSPF to BGP).

```text
! OSPF -> EIGRP (EIGRP needs a metric: bandwidth delay reliability load mtu)
R2(config)# router eigrp 100
R2(config-router)# redistribute ospf 1 metric 10000 100 255 1 1500

! EIGRP -> OSPF
R2(config)# router ospf 1
R2(config-router)# redistribute eigrp 100 subnets metric 20 metric-type 1

! Static -> OSPF
R2(config-router)# redistribute static subnets

! Connected -> BGP
R2(config)# router bgp 65001
R2(config-router)# redistribute connected
```
> Always include `subnets` for OSPF (otherwise only classful networks are redistributed). Prefer **route-maps** to control which prefixes are redistributed, and beware of routing loops when doing two-way redistribution at multiple points.

---

## 13. Lab 10: DHCP and DHCP Relay

### DORA process
**D**iscover, **O**ffer, **R**equest, **A**cknowledge.

### 13.1 Router as DHCP server
```text
R1(config)# ip dhcp excluded-address 192.168.10.1 192.168.10.20
R1(config)# ip dhcp pool VLAN10
R1(dhcp-config)# network 192.168.10.0 255.255.255.0
R1(dhcp-config)# default-router 192.168.10.1
R1(dhcp-config)# dns-server 8.8.8.8
R1(dhcp-config)# lease 3
R1(dhcp-config)# exit
```
On the PC set **IP Configuration > DHCP**.

```text
R1# show ip dhcp binding
R1# show ip dhcp pool
R1# show ip dhcp conflict
```

### 13.2 DHCP relay (server on a different subnet)
```text
R1(config)# interface g0/0.10        ! interface facing the clients
R1(config-subif)# ip helper-address 10.0.0.100    ! DHCP server IP
```
On the Packet Tracer **Server-PT**: Services > DHCP > configure pool (default gateway, DNS, start IP, mask) and set service **On**.

### 13.3 DHCP snooping (security)
```text
SW1(config)# ip dhcp snooping
SW1(config)# ip dhcp snooping vlan 10,20
SW1(config)# interface g0/1           ! uplink to legit DHCP server
SW1(config-if)# ip dhcp snooping trust
```

---

## 14. Lab 11: NAT / PAT

### Terms
- **Inside local**: private address of an internal host. **Inside global**: its public address.
- **Static NAT**: 1-to-1. **Dynamic NAT**: pool. **PAT (overload)**: many to one using ports.

### Topology
```text
 LAN 192.168.1.0/24 -- g0/0 [R1] g0/1 -- 203.0.113.1/30 ---- [ISP 203.0.113.2]
```

### PAT using the interface IP
```text
R1(config)# access-list 1 permit 192.168.1.0 0.0.0.255

R1(config)# interface g0/0
R1(config-if)# ip nat inside
R1(config)# interface g0/1
R1(config-if)# ip nat outside

R1(config)# ip nat inside source list 1 interface g0/1 overload
R1(config)# ip route 0.0.0.0 0.0.0.0 203.0.113.2
```

### Static NAT (publish an internal server)
```text
R1(config)# ip nat inside source static 192.168.1.50 203.0.113.10
```

### Dynamic NAT with a pool
```text
R1(config)# ip nat pool PUBLIC 203.0.113.20 203.0.113.30 netmask 255.255.255.0
R1(config)# ip nat inside source list 1 pool PUBLIC
```

### Verify
```text
R1# show ip nat translations
R1# show ip nat statistics
R1# clear ip nat translation *
R1# debug ip nat
```

---

## 15. Lab 12: ACLs

### Rules
- Processed **top-down**, first match wins, **implicit deny any** at the end.
- **Standard** (1 to 99): match source only, place **close to destination**.
- **Extended** (100 to 199): match source, destination, protocol, port, place **close to source**.
- Apply with `ip access-group <acl> in|out` on an interface. Use `access-class` on VTY lines.

### 15.1 Standard ACL
```text
R1(config)# access-list 10 deny 192.168.20.0 0.0.0.255
R1(config)# access-list 10 permit any
R1(config)# interface g0/1
R1(config-if)# ip access-group 10 out
```

### 15.2 Extended named ACL
```text
R1(config)# ip access-list extended BLOCK-HR-TO-SALES
R1(config-ext-nacl)# deny ip 192.168.20.0 0.0.0.255 192.168.10.0 0.0.0.255
R1(config-ext-nacl)# permit tcp any host 10.0.0.100 eq 80
R1(config-ext-nacl)# permit icmp any any
R1(config-ext-nacl)# permit ip any any
R1(config)# interface g0/0.20
R1(config-subif)# ip access-group BLOCK-HR-TO-SALES in
```

### 15.3 Restrict remote management
```text
R1(config)# access-list 5 permit 192.168.10.0 0.0.0.255
R1(config)# line vty 0 4
R1(config-line)# access-class 5 in
```

### Verify
```text
R1# show access-lists
R1# show ip interface g0/0.20 | include access list
```
Hit counters appear next to each line, and they are great for troubleshooting.

---

## 16. Lab 13: HSRP (First Hop Redundancy)

Two routers share a **virtual IP** that hosts use as the default gateway. The **Active** router forwards, the **Standby** takes over on failure.

```text
                 [R1 .2] ---+
 PCs (GW .1) ---[SW]        +--- WAN
                 [R2 .3] ---+
 Virtual IP: 192.168.1.1
```

```text
R1(config)# interface g0/0
R1(config-if)# ip address 192.168.1.2 255.255.255.0
R1(config-if)# standby version 2
R1(config-if)# standby 1 ip 192.168.1.1
R1(config-if)# standby 1 priority 110       ! default 100, higher wins
R1(config-if)# standby 1 preempt
R1(config-if)# standby 1 track g0/1 20      ! decrement priority by 20 if WAN link fails

R2(config)# interface g0/0
R2(config-if)# ip address 192.168.1.3 255.255.255.0
R2(config-if)# standby version 2
R2(config-if)# standby 1 ip 192.168.1.1
R2(config-if)# standby 1 preempt
```
PC default gateway = `192.168.1.1`.

```text
R1# show standby brief
R1# show standby
```
Test: ping continuously from a PC, shut `g0/0` on R1, and watch R2 become Active. Related protocols: **VRRP** (standard) and **GLBP** (load balancing, Cisco).

---

## 17. Lab 14: SSH, NTP, Syslog, CDP/LLDP

### 17.1 Secure remote access with SSH
```text
R1(config)# hostname R1
R1(config)# ip domain-name lab.local
R1(config)# username admin privilege 15 secret Admin@123
R1(config)# crypto key generate rsa modulus 2048
R1(config)# ip ssh version 2
R1(config)# line vty 0 4
R1(config-line)# transport input ssh
R1(config-line)# login local
R1(config-line)# exec-timeout 5 0
```
From a PC: **Desktop > Command Prompt**: `ssh -l admin 192.168.1.1`

```text
R1# show ip ssh
R1# show ssh
```

### 17.2 NTP
```text
R1(config)# ntp server 10.0.0.100        ! PT Server can act as NTP server
R1# show ntp status
R1# show clock
```
For a lab with no source: `R1(config)# ntp master 3`.

### 17.3 Syslog
```text
R1(config)# logging host 10.0.0.100
R1(config)# logging trap informational
R1(config)# service timestamps log datetime msec
```
Enable **Services > SYSLOG** on the PT Server.

### 17.4 CDP and LLDP
```text
R1# show cdp neighbors
R1# show cdp neighbors detail     ! shows neighbor IP and IOS version
R1(config)# no cdp run            ! disable globally (security)
R1(config)# lldp run              ! open standard alternative
R1# show lldp neighbors
```

### 17.4b SNMP (basic)
```text
R1(config)# snmp-server community READONLY ro
R1(config)# snmp-server location LAB
```

---

## 18. Lab 15: IPv6 Basics and OSPFv3

### Quick facts
- 128-bit addresses, hex, written in 8 groups: `2001:0db8:0000:0000:0000:0000:0000:0001` shortens to `2001:db8::1`.
- Types: **Global unicast** `2000::/3`, **Link-local** `FE80::/10`, **Unique local** `FC00::/7`, **Multicast** `FF00::/8`. There is **no broadcast**.
- Neighbor Discovery (NDP) replaces ARP. SLAAC allows hosts to self-configure addresses.

### Configuration
```text
R1(config)# ipv6 unicast-routing
R1(config)# interface g0/0
R1(config-if)# ipv6 address 2001:db8:1::1/64
R1(config-if)# ipv6 address fe80::1 link-local
R1(config-if)# no shutdown

R1(config)# ipv6 route 2001:db8:2::/64 2001:db8:12::2
R1(config)# ipv6 route ::/0 2001:db8:12::2
```

### OSPFv3
```text
R1(config)# ipv6 router ospf 1
R1(config-rtr)# router-id 1.1.1.1
R1(config)# interface g0/0
R1(config-if)# ipv6 ospf 1 area 0
```

### Verify
```text
R1# show ipv6 interface brief
R1# show ipv6 route
R1# show ipv6 ospf neighbor
R1# show ipv6 neighbors
PC> ping 2001:db8:2::10
```

---

## 19. Troubleshooting Methodology

### Layered approach (bottom-up)
| Layer | Checks | Commands |
|---|---|---|
| 1 Physical | Cable type, link lights, speed/duplex, shutdown | `show ip interface brief`, `show interfaces` |
| 2 Data Link | VLAN membership, trunk status, STP, MAC table, port-security | `show vlan brief`, `show interfaces trunk`, `show mac address-table`, `show spanning-tree` |
| 3 Network | IP/mask/gateway, routing table, neighbors, ACL, NAT | `show ip route`, `ping`, `traceroute`, `show ip ospf neighbor`, `show ip bgp summary` |
| 4+ Transport/App | ACLs, services, ports, DNS | `show access-lists`, test HTTP/DNS from PT Desktop > Web Browser |

### Typical "ping fails" checklist
1. Is the interface `up/up`? Is the PC's IP/mask/gateway correct?
2. Can PC ping its **default gateway**? If not, it is a Layer 1/2 issue (VLAN, trunk, port).
3. Can the router ping the **next hop**? If not, check addressing and links.
4. Is there a **route** to the destination **and a return route** back to the source? (One-way routing is the most common mistake.)
5. Is an **ACL** or **NAT** interfering?
6. Use **Simulation mode** in PT, filter by ICMP/ARP, and see exactly where the packet drops.

### Meaning of interface states
| Status / Protocol | Meaning |
|---|---|
| up / up | Working |
| up / down | Layer 2 problem (encapsulation, clocking, keepalives, no neighbor) |
| down / down | Physical (cable, other end shut) |
| administratively down / down | Interface was shut, so use `no shutdown` |

### Ping outputs
| Symbol | Meaning |
|---|---|
| `!` | Success |
| `.` | Timeout |
| `U` | Destination unreachable (no route) |

---

## 20. Command Cheat Sheet

### General
```text
enable | conf t | end | exit | do show run
copy run start | write memory | erase startup-config | reload
show version | show running-config | show flash:
```

### Interfaces and L2
```text
show ip interface brief         show interfaces status
show vlan brief                 show interfaces trunk
show mac address-table          show spanning-tree
show etherchannel summary       show port-security
show cdp neighbors              show lldp neighbors
```

### Routing
```text
show ip route [static|ospf|eigrp|bgp]
show ip protocols
show ip ospf neighbor | interface brief | database
show ip eigrp neighbors | topology
show ip bgp | show ip bgp summary | show ip bgp neighbors
show ipv6 route
```

### Services
```text
show ip dhcp binding | show ip nat translations | show access-lists
show standby brief | show ntp status | show logging
```

### Reset a router/switch in PT
```text
erase startup-config
delete vlan.dat      ! switches
reload
```

### Wildcard mask quick reference
| Subnet mask | Wildcard |
|---|---|
| 255.255.255.0 | 0.0.0.255 |
| 255.255.255.252 | 0.0.0.3 |
| 255.255.255.0 for a host | 0.0.0.0 (or `host x.x.x.x`) |
Wildcard = 255.255.255.255 minus the subnet mask.

---

## 21. Practice Projects and Next Steps

### Capstone lab ideas (build in PT)
1. **Small enterprise campus:** 3 VLANs (Sales, HR, Servers), L3 switch SVIs, DHCP, STP root placement, EtherChannel between switches, port security on access ports.
2. **Multi-site WAN:** 3 branch routers + HQ running OSPF multi-area, default route to an ISP, NAT/PAT at HQ, ACLs to protect the server VLAN.
3. **ISP simulation with BGP:** 3 ASes (customer, ISP-A, ISP-B). Multi-home the customer, set local-pref for primary/backup, prepend AS-path on the backup link, filter with prefix-lists.
4. **Redundant gateway:** two routers with HSRP, track the WAN interface, verify failover with continuous ping.
5. **Dual-stack lab:** add IPv6 addressing and OSPFv3 to Project 1.

### Study path
| Stage | Focus | Certification |
|---|---|---|
| Foundation | Subnetting, VLANs, STP, static routing, OSPF, ACL, NAT | **CCNA (200-301)** |
| Professional | BGP in depth, MPLS, QoS, SD-WAN, automation | **CCNP Enterprise (ENCOR + concentration)** |
| Automation | Python, Netmiko, NETCONF/RESTCONF, Ansible | **DevNet Associate** |

### Tools to go beyond Packet Tracer
- **GNS3 / EVE-NG / Cisco CML**: run real IOS images (full BGP features, MPLS, etc.)
- **Wireshark**: packet-level analysis
- **Netmiko / Ansible**: config automation
- **Cisco Networking Academy** and **Skills for All**: free official courses

### Good habits
- Document IP plans before configuring (a table of device, interface, IP, VLAN).
- Use descriptive `description` on interfaces and consistent hostnames.
- Save configs often (`copy run start`) and keep backups.
- Change **one thing at a time** and verify with `show` commands.
- Always check the **return path** when ping fails.

---
*Notes prepared for hands-on practice in Cisco Packet Tracer. Some advanced features (full BGP policy, MPLS, some L3 switch functions) behave differently or are limited in PT, so validate them on GNS3, EVE-NG or CML for deeper study.*
