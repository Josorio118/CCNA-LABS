# NAT/PAT, HSRP & OSPF — Multi-Device Enterprise Topology (Keith Barker Lab, Self-Built)

### Objective
Recreate the topology and objectives from Keith Barker's "PT Lab NAT/PAT and Troubleshooting" video from scratch, built independently in Packet Tracer without opening or copying his downloadable `.pkt` file. The lab combines redundant multilayer switching (HSRP), single-area OSPF, and NAT/PAT on the edge router. Per the stated lab objectives: the Web/DNS server must be left with no default gateway, and NAT/PAT must be implemented on the edge router so PC1 can resolve and reach the server at thekeithbarker.com.

### Topology
```
PC1 ---- Access SW ---- MLS1 (HSRP Active, priority 105) ----\
                    \                                          Edge SW ---- Edge Router ---- Server (Web/DNS)
                     \---- MLS2 (HSRP Standby, default 100) --/         23.1.2.0/24 (outside)   no default gateway
                       Vlan10: 10.10.0.0/24 (virtual IP .3)
                       Vlan20: 10.20.0.0/24
```
MLS1 and MLS2 both trunk to the access switch and the edge switch, forming a physical loop; STP blocks one redundant link automatically to prevent a loop, with the specific blocked port varying based on each build's own root bridge election.

### IP Addressing
| Device | Interface | IP Address | Notes |
|---|---|---|---|
| Edge Router | Gi0/0 | 23.1.2.1/24 | Outside, NAT |
| Edge Router | Gi0/1 | 10.20.0.1/24 | Inside, NAT |
| MLS1 | Vlan10 | 10.10.0.11/24 | HSRP priority 105, preempt |
| MLS1 | Vlan20 | 10.20.0.11/24 | — |
| MLS2 | Vlan10 | 10.10.0.22/24 | HSRP default priority (100) |
| MLS2 | Vlan20 | 10.20.0.22/24 | — |
| HSRP Group 1 | Vlan10 | 10.10.0.3 | Virtual IP, version 2 |
| PC1 | — | 10.10.0.10/24 | Gateway: 10.10.0.3 (virtual IP) |
| Server (Web/DNS) | — | 23.1.2.2/24 | No default gateway, per lab objective |

### Configuration Summary
```
! Edge Router
interface GigabitEthernet0/0
 ip address 23.1.2.1 255.255.255.0
 ip nat outside
!
interface GigabitEthernet0/1
 ip address 10.20.0.1 255.255.255.0
 ip nat inside
!
router ospf 1
 log-adjacency-changes
 network 10.0.0.0 0.255.255.255 area 0
 default-information originate
!
ip route 0.0.0.0 0.0.0.0 23.1.2.254
```

```
! MLS1 and MLS2 (both, differing only by IP and priority)
ip routing
!
interface Vlan10
 ip address 10.10.0.11 255.255.255.0   ! .22 on MLS2
 standby version 2
 standby 1 ip 10.10.0.3
 standby 1 priority 105                ! omitted on MLS2, defaults to 100
 standby 1 preempt                     ! MLS1 only
!
interface Vlan20
 ip address 10.20.0.11 255.255.255.0   ! .22 on MLS2
!
router ospf 1
 log-adjacency-changes
 network 10.0.0.0 0.255.255.255 area 0
```

DNS service configured on the Web/DNS server: A record mapping `thekeithbarker.com` to the server's own IP (23.1.2.2).

### Verification
```
C:\>ping 23.1.2.2
Reply from 23.1.2.2: bytes=32 time<1ms TTL=126  (x4, 0% loss)

C:\>ping thekeithbarker.com
Pinging 23.1.2.2 with 32 bytes of data:
Reply from 23.1.2.2: bytes=32 time<1ms TTL=126  (x4, 0% loss)

edge-router#show ip nat translations
Pro  Inside global      Inside local       Outside local  Outside global
udp  23.1.2.1:1026      10.10.0.10:1026    23.1.2.2:53    23.1.2.2:53
```

| Test | Result |
|---|---|
| PC1 → internal gateway (10.20.0.1) | Success |
| PC1 → 23.1.2.1 (edge router outside interface) | Failed initially, then success after fix |
| PC1 → 23.1.2.2 (DNS server IP, direct) | Success |
| nslookup thekeithbarker.com | Failed initially, then success after fix |
| ping thekeithbarker.com | Success, resolved and replied |

### Troubleshooting Encountered
Three separate faults surfaced during the build, each isolated and resolved independently before moving to the next:

**1. HSRP version mismatch between MLS1 and MLS2**
After configuring HSRP on both multilayer switches, the console flooded with `%IP-4-DUPADDR: Duplicate address 10.10.0.3 on Vlan10` messages. MLS2 had `standby version 2` configured; MLS1 did not, leaving it on the default version 1. The two switches never recognized each other as HSRP peers and each independently claimed the virtual IP. Adding `standby version 2` to MLS1 to match MLS2 resolved the conflict immediately.

**2. No route to the outside subnet from internal devices**
PC1 could reach its internal gateway but got "Destination host unreachable" from MLS1 when pinging the edge router's outside interface (23.1.2.1). The 23.1.2.0/24 subnet was intentionally excluded from the OSPF network statement (correct, since it's the outside/WAN segment), but this meant internal devices had no route out of the interior network at all. Adding `default-information originate` under `router ospf 1` on the edge router resolved this, propagating a default route to MLS1 and MLS2.

**3. Missing DNS A record**
Even after the routing fix, `nslookup thekeithbarker.com` timed out, while a direct ping to the DNS server's IP (23.1.2.2) succeeded. `show ip nat translations` confirmed PC1's DNS query was leaving successfully and getting translated, which narrowed the problem to the server side rather than the path. The Web/DNS server had never been configured with an actual DNS record for the domain. Adding an A record mapping thekeithbarker.com to the server's own IP resolved it, and both nslookup and ping by domain name succeeded afterward.

### Key Observations
- A DUPADDR conflict on an HSRP virtual IP is a strong signal to check version and group number agreement between peers before checking anything else, since the two most common causes (version mismatch, differing group numbers) both produce this exact symptom.
- Deliberately excluding a subnet from an OSPF network statement (correct for keeping the outside/WAN segment out of the interior routing domain) has a side effect that's easy to overlook: internal devices then need an explicit default route to reach that excluded subnet at all, typically via `default-information originate` on the boundary router.
- A working NAT translation table entry only confirms a packet successfully left the network and was translated; it does not confirm anything about how the receiving service is configured to respond. `show ip nat translations` narrowed the DNS failure to the server side specifically, rather than the network path.
- Testing raw IP reachability (ping to an address) before testing name-based reachability (ping/nslookup to a domain) separates network-layer problems from DNS-layer problems immediately, rather than troubleshooting both at once.

### Skills Demonstrated
- Building a redundant multilayer-switch topology with HSRP and single-area OSPF from a written lab description, without referencing the provided solution file
- Diagnosing an HSRP version mismatch from DUPADDR log output
- Understanding the relationship between OSPF network statement scope and the need for default route redistribution
- Configuring and verifying DNS A records on a Packet Tracer server device
- Layered fault isolation across HSRP, OSPF/routing, NAT, and DNS in a single multi-fault build

### CCNA Exam Alignment
Per the CCNA 200-301 v1.1 blueprint, this lab spans several IP Connectivity and IP Services objectives: single-area OSPFv2 configuration (3.4), first-hop redundancy protocol concepts (3.5), and inside source NAT configuration using PAT (4.1).

### Files
- `NAT:PAT.pkt`
