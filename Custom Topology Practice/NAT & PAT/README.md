# NAT & PAT — Static and Overload (PAT) in One Topology

### Objective
Build a self-designed topology combining static NAT and PAT (NAT overload) on the same router to reinforce the behavioral and configuration differences between the two: PAT for outbound-only, many-to-one translation shared across an interface's own public IP, and static NAT for a permanent, bidirectional one-to-one mapping that allows an outside host to initiate a connection inbound.

### Topology
```
PC1 (192.168.1.10) ---\
                        SW1 ---- R1 ---- ISP ---- Server2 (8.8.8.8)
Server1 (192.168.1.20) -/      inside  outside   203.0.113.0/30
                                Gi0/1    Gi0/0
                              192.168.1.1  203.0.113.1
```

### IP Addressing
| Device | Interface | IP Address | Role |
|---|---|---|---|
| R1 | Gi0/1 | 192.168.1.1/24 | NAT inside |
| R1 | Gi0/0 | 203.0.113.1/30 | NAT outside |
| PC1 | — | 192.168.1.10/24 | PAT (dynamic, shared) |
| Server1 | — | 192.168.1.20/24 | Static NAT to 203.0.113.5 |
| ISP | Gi0/0 | 203.0.113.2/30 | — |
| ISP | Gi0/1 | 8.8.8.1/24 | — |
| Server2 | — | 8.8.8.8/24 | Simulated public host |

### Configuration Summary
```
! R1
interface GigabitEthernet0/1
 ip address 192.168.1.1 255.255.255.0
 ip nat inside
!
interface GigabitEthernet0/0
 ip address 203.0.113.1 255.255.255.252
 ip nat outside
!
access-list 1 permit 192.168.1.0 0.0.0.255
ip nat inside source list 1 interface GigabitEthernet0/0 overload
ip nat inside source static 192.168.1.20 203.0.113.5
!
ip route 0.0.0.0 0.0.0.0 203.0.113.2
```

```
! ISP
interface GigabitEthernet0/0
 ip address 203.0.113.2 255.255.255.252
!
interface GigabitEthernet0/1
 ip address 8.8.8.1 255.255.255.0
!
ip route 203.0.113.5 255.255.255.255 203.0.113.1
```

### Verification
```
R1#show ip nat translations
Pro  Inside global      Inside local       Outside local  Outside global
icmp 203.0.113.1:1      192.168.1.10:1     8.8.8.8:1      8.8.8.8:1
icmp 203.0.113.1:2      192.168.1.10:2     8.8.8.8:2      8.8.8.8:2
icmp 203.0.113.5:1      192.168.1.20:1     8.8.8.8:1      8.8.8.8:1
icmp 203.0.113.5:2      192.168.1.20:2     8.8.8.8:2      8.8.8.8:2
---  203.0.113.5        192.168.1.20       ---            ---
```

| Test | Result |
|---|---|
| PC1 → 8.8.8.8 (outbound, PAT) | Success, 100% |
| Server2 → 203.0.113.5 (inbound, static NAT) | Success, 100% |
| Dynamic PAT entry appears after PC1 traffic | Confirmed — shares R1's outside IP, port-differentiated |
| Static entry present regardless of traffic | Confirmed — always listed, no port, dedicated public IP |

### Troubleshooting Encountered
Two issues surfaced during this lab, both caught through direct verification rather than assuming the config was correct as typed:

**1. Typo in the static NAT mapping**
The first `show ip nat translations` output showed the inside global address as `3.0.113.5` instead of `203.0.113.5` — a leading-digit typo in the original `ip nat inside source static` command. Since NAT misconfigurations don't throw an error for a malformed-but-syntactically-valid IP, this went unnoticed until the table output was checked character by character rather than just confirmed to have populated a row. Corrected with `no ip nat inside source static ...` followed by re-entering the command with the correct address.

**2. Initial verification pings gave a false read**
The first connectivity tests were run directly from R1 (`ping 8.8.8.8` and `ping 203.0.113.5` from R1's own CLI) rather than from PC1 and Server2. Both succeeded, but this didn't actually test NAT at all — R1 is directly connected to both networks and routes its own traffic natively without ever consulting its own NAT translation table. Re-running the same pings sourced from PC1 and Server2 themselves produced the dynamic PAT and static NAT table entries that confirmed translation was genuinely happening, which the router-sourced pings never would have revealed even if NAT had been broken.

### Key Observations
- `show ip nat translations` should be read for exact address accuracy, not just presence of an entry — a malformed static mapping is accepted by IOS without complaint and will simply never translate correctly for the intended host.
- Traffic sourced from the NAT router itself never exercises that router's own NAT rules, since the router routes its own packets directly rather than treating them as "inside" traffic needing translation. Verification pings must originate from the actual inside/outside end devices to mean anything.
- PAT and static NAT are visually distinguishable in the same translation table: PAT entries share the interface's single public IP and differ only by port; a static entry has no port, is always present, and uses its own dedicated public IP.

### Skills Demonstrated
- Configuring PAT (NAT overload) via the interface method with an ACL
- Configuring static NAT for a permanent, bidirectional one-to-one mapping
- Distinguishing dynamic PAT and static NAT behavior directly from `show ip nat translations` output
- Recognizing when a verification test doesn't actually exercise the feature being tested

### CCNA Exam Alignment
Per the CCNA 200-301 v1.1 blueprint, this lab maps to IP Services (10% weight), Exam Topic 4.1 — configure and verify inside source NAT using static and pools (including PAT/overload).

### Files
- `NAT&PAT Lab.pkt`
