\# Enterprise Campus Network Simulation (VLANs, Inter-VLAN Routing, ACL \& NAT)



A hands-on Cisco Packet Tracer network project simulating an enterprise environment with segmented departments, dynamic IP allocation, traffic filtering via an Extended ACL, and outbound internet simulation using NAT Overload (PAT).



\## Network Topology



!\[Network Topology](ScreenShots/topology.png)



\## Addressing Table



| Department / Role | VLAN ID | Subnet | Default Gateway | Assigned Hosts / Interface |

| :--- | :---: | :--- | :--- | :--- |

| Finance | VLAN 30 | `192.168.30.0/24` | `192.168.30.1` | `PC0 - PC4` |

| HR | VLAN 10 | `192.168.10.0/24` | `192.168.10.1` | `PC5 - PC9` |

| IT | VLAN 20 | `192.168.20.0/24` | `192.168.20.1` | `PC10 - PC14` |

| WAN Link (`Router4` <-> `ISP\_Router`) | - | `203.0.113.0/30` | - | `Gi0/1` (`203.0.113.2`) <-> `Gi0/0/1` (`203.0.113.1`) |

| Simulated Internet Target | - | `8.8.8.8/32` | - | `ISP\_Router` `Loopback0` |



\## Key Features Implemented

\- \*\*VLAN Segmentation \& Trunking:\*\* Separated Finance, HR, and IT traffic on `Switch0` with an 802.1Q trunk link to `Router4`.

\- \*\*Router-on-a-Stick (Inter-VLAN Routing):\*\* Configured subinterfaces on `Router4` (`Gi0/0.10`, `Gi0/0.20`, `Gi0/0.30`) to route traffic between VLANs.

\- \*\*DHCP Pools:\*\* Automated IP address and default gateway assignment for all 15 endpoints (`PC0–PC14`).

\- \*\*Security Policy (Extended ACL):\*\* Applied `BLOCK\_HR\_TO\_FINANCE` inbound on the HR subinterface (`Gi0/0.10`) to block `192.168.10.0/24` from reaching `192.168.30.0/24` while allowing other traffic (`permit ip any any`).

\- \*\*NAT Overload (PAT):\*\* Configured default routing and `ip nat inside source list 1 interface GigabitEthernet0/1 overload` so internal subnets reach `8.8.8.8`.



\## Verification \& Screenshots



\### 1. Dynamic IP Assignment (DHCP)

Verified automatic IP address and default gateway assignment on client endpoints via `ipconfig`:



!\[DHCP Verification](ScreenShots/dhcp-ipconfig.png)



\### 2. Extended ACL Enforcement

Verified that HR hosts (`192.168.10.x`) are blocked from reaching Finance (`192.168.30.x`) while IT (`192.168.20.x`) remains reachable:



!\[ACL Verification](ScreenShots/acl-test.png)



\### 3. NAT Overload (PAT) Translations

Verified outbound ICMP translation from internal private addresses (`192.168.10.x`) to the public WAN IP (`203.0.113.2`) reaching `8.8.8.8`:



!\[NAT Translations](ScreenShots/nat-translations.png)



\## Troubleshooting Highlights

\- \*\*CLI Privilege Modes:\*\* Resolved initial configuration command rejections (`% Invalid input detected`) by transitioning from User EXEC (`Router>`) to Privileged EXEC (`Router#`) and Global Configuration (`Router(config)#`) modes.

\- \*\*DHCP \& ARP Behavior:\*\* Diagnosed initial `100% ping loss` caused by uninitialized DHCP clients (`0.0.0.0`), verified dynamic IP leasing via `ipconfig`, and confirmed inter-VLAN reachability (accounting for first-packet ARP resolution timeout).



\## Repository Structure

\- `enterprise-vlan-acl-nat.pkt` — Cisco Packet Tracer project file

\- `ScreenShots/` — Topology, `ipconfig`, ACL test, and `show ip nat translations` captures

\- `README.md` — Project documentation

