# secure-campus-vlan-acl-enforcement

Secure Multi-VLAN Campus Network & Granular Extended ACL Enforcement 

Project Overview
This project showcases the design and implementation of a secure campus network infrastructure inside Cisco Packet Tracer. Utilizing a **Router-on-a-Stick (ROAS)** gateway configuration, the network segments four separate corporate divisions. Granular security boundaries are established and enforced using complex **Extended Access Control Lists (ACLs)** to strictly control inter-departmental traffic flows.
Campus Network Topology Map
The physical and logical layout follows a hierarchical design optimized for departmental isolation and high-speed switching paths.

HR Subnet (VLAN 10): `192.168.10.0/24`
Finance Subnet (VLAN 20): `192.168.20.0/24`
IT Subnet (VLAN 30): `192.168.3.0/24`
Operations/Management Subnet (VLAN 40): `192.168.40.0/24`

Core Engineering Implementations
1. Advanced Router-on-a-Stick Gateway
Configured logical sub-interfaces on the core Cisco 1941 Router's `GigabitEthernet0/0` physical interface. Each sub-interface handles 802.1Q tagging and acts as the default gateway for its respective network segment.


2. Localized Multi-Pool DHCP Addressing
Deployed automated network addressing frameworks directly from the core gateway, provisioning independent pools (`HR`, `IT`, `FINANCE`) with customized gateway maps, while reserving lower-bound IP spaces (`.1` through `.10`) for localized management.

3. Granular Extended Access Control Lists (ACLs)
To enforce a zero-trust network structure, **Extended ACLs** were written and bound inbound (`in`) to specific sub-interfaces. Unlike standard access lists, these rules look at both the source and exact destination IP addresses:

```cisco
! --- Access List 100 (Applied to Finance Interface) ---
access-list 100 deny ip 192.168.20.0 0.0.0.255 192.168.10.0 0.0.0.255  (Blocks Finance from touching HR)
access-list 100 deny ip 192.168.20.0 0.0.0.255 192.168.40.0 0.0.0.255  (Blocks Finance from touching Ops)
access-list 100 permit ip any any                                      (Allows all other outbound traffic)

! --- Access List 101 (Applied to IT Interface) ---
access-list 101 deny ip 192.168.30.0 0.0.0.255 192.168.20.0 0.0.0.255  (Isolates IT assets from Finance)
access-list 101 permit ip any any

! --- Access List 102 (Applied to Operations Interface) ---
access-list 102 permit ip 192.168.10.0 0.0.0.255 192.168.40.0 0.0.0.255 (Permits targeted data returns)

4. Switch Trunk Bundling & Inter-Switch Paths
Configured local access and distribution switches (`Catalyst 2960`) to transport multiple database streams over the same physical links. Inter-switch trunking was activated on ports `FastEthernet0/22`, `0/23`, and `0/24` to pass VLAN IDs securely up the infrastructure pipeline.

Verification & Functional Validation
To ensure routing integrity and prove that valid communication channels are active while security policies are strictly enforced, a test sequence was verified from an internal workstation endpoint.

The terminal output confirms an end-to-end multi-hop connectivity run to destination host `192.168.10.2` with **0% packet loss**, proving the baseline routing paths work flawlessly.

Hardware & Protocols Deployed
Infrastructure Software: Cisco Packet Tracer Engine
Core Systems Configuration: Cisco 1941 ISR Router, Cisco Catalyst 2960 Switch Blocks
Protocols & Configurations: IEEE 802.1Q (dot1q) Encapsulation, Extended Access Control Lists (Network Layer Filtering), Router-on-a-Stick Inter-VLAN Routing, Cisco IOS DHCP Multi-Scope Architecture
<img width="588" height="344" alt="ping" src="https://github.com/user-attachments/assets/f822154d-396f-40c4-bd58-a769c065f3cb" />
<img width="596" height="540" alt="running config router" src="https://github.com/user-attachments/assets/35c01fd1-fa0b-4ec4-8431-dc759deb6e20" />
<img width="780" height="535" alt="Mac address" src="https://github.com/user-attachments/assets/b51b00d5-62d9-40f4-a170-a89e394f3668" />
<img width="455" height="545" alt="runngconfig" src="https://github.com/user-attachments/assets/9cafc08f-9ead-45bf-95a2-b2ed735c6f2d" />
<img width="654" height="530" alt="routr" src="https://github.com/user-attachments/assets/166e39e3-6bdd-4738-866c-16013b9548a3" />
<img width="654" height="530" alt="routr" src="https://github.com/user-attachments/assets/e64fa62a-dc1b-4492-a588-21f631bf5f57" />
<img width="837" height="469" alt="router" src="https://github.com/user-attachments/assets/b61278ad-ab9f-4eaf-91c7-6e21a4e1c265" />
<img width="1187" height="457" alt="Capture" src="https://github.com/user-attachments/assets/eb4dd9d3-8012-4dc0-8c95-24bf05f32dcc" />
