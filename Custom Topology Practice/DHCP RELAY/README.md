# DHCP Relay Agent (ip helper-address)

### Objective
Build a self-designed topology where DHCP clients and the DHCP server sit on completely different subnets, separated by a router hop, to reinforce why broadcast-based DHCP requests fail across subnet boundaries and how `ip helper-address` solves it.

### Topology
```
PC1 ---- SW1 ---- R1 ======(serial)====== R2 ---- Server1 (DHCP)
192.168.10.0/24  (relay agent)         192.168.20.0/24
no local DHCP server                    pool serves 192.168.10.0/24 remotely
```

### IP Addressing
| Device | Interface | IP Address |
|---|---|---|
| R1 | Gi0/0 (LAN, client-facing) | 192.168.10.1/24 |
| R1 | Se0/0/0 | 10.0.0.1/30 |
| R2 | Se0/0/0 | 10.0.0.2/30 |
| R2 | Gi0/0 (server-facing) | 192.168.20.1/24 |
| Server1 | — | 192.168.20.2/24, gateway 192.168.20.1 |
| PC1 | — | Obtained via DHCP (leased 192.168.10.3/24) |

### Configuration Summary
```
! R1 - relay agent, configured on the client-facing interface
interface GigabitEthernet0/0
 ip address 192.168.10.1 255.255.255.0
 ip helper-address 192.168.20.2
 no shutdown
!
interface Serial0/0/0
 ip address 10.0.0.1 255.255.255.252
 no shutdown
!
ip route 192.168.20.0 255.255.255.0 10.0.0.2
```

```
! R2
interface Serial0/0/0
 ip address 10.0.0.2 255.255.255.252
 clock rate 64000
 no shutdown
!
interface GigabitEthernet0/0
 ip address 192.168.20.1 255.255.255.0
 no shutdown
!
ip route 192.168.10.0 255.255.255.0 10.0.0.1
```

Server1's DHCP pool (configured via Services > DHCP, not IOS CLI, since this is a Server-PT device):
- Default Gateway: `192.168.10.1`
- Start IP Address: `192.168.10.2`
- Subnet Mask: `255.255.255.0`

### Verification
```
R1#show ip route
...
C    192.168.10.0/24 is directly connected, GigabitEthernet0/0
S    192.168.20.0/24 [1/0] via 10.0.0.2

R2#show ip route
...
S    192.168.10.0/24 [1/0] via 10.0.0.1
C    192.168.20.0/24 is directly connected, GigabitEthernet0/0
```

| Test | Result |
|---|---|
| R1 to R2 static routing | Both directions confirmed via `show ip route` |
| PC1 DHCP lease | Success, leased 192.168.10.3/24 from the remote server |

### Troubleshooting Encountered
PC1 initially failed to obtain an IP address and fell back to an APIPA (169.254.x.x) address, indicating no DHCP response was ever received. Static routing on both R1 and R2 was verified first and confirmed correct in both directions, ruling out a reachability problem between the two routers' subnets.

The actual fault was in Server1's DHCP pool configuration: the Start IP Address field was set to `192.168.20.0` — the server's own local subnet and, further, a network address rather than a usable host address — instead of `192.168.10.0`, the subnet PC1 actually needed a lease from. The pool was technically active and reachable via the relay agent, but had nothing valid to hand out for the requesting subnet. Correcting the Start IP Address to `192.168.10.2` resolved it immediately; PC1 leased `192.168.10.3` on the next renewal.

### Key Observations
- An APIPA address on the client is a useful first signal: it confirms the client never received a valid DHCP Offer at all, which narrows the search to either the relay path or the server's pool configuration rather than a general connectivity issue.
- Verifying routing between the client-side and server-side subnets first was a useful early elimination step — it separated "can the relay agent's unicast packet even physically get there" from "is the server configured correctly once it arrives," rather than troubleshooting both at once.
- A DHCP pool being enabled and reachable does not guarantee it's configured for the correct subnet — the pool's address range has to be manually checked against the actual client subnet, not assumed correct because the service shows as On.

### Skills Demonstrated
- DHCP relay agent configuration (`ip helper-address`) on the client-facing interface
- Static routing between two router-connected subnets
- Server-PT DHCP pool configuration via the Services GUI
- Isolating a DHCP failure by checking routing, relay configuration, and pool configuration as separate, independently verifiable layers

### CCNA Exam Alignment
Per Cisco's official CCNA 200-301 v1.1 blueprint, this lab falls under IP Services (10% weight), objectives 4.3 and 4.6 — explaining the role of DHCP and configuring/verifying DHCP relay agent (client, relay/IP helper, server) behavior.

### Files
- `DHCP_RELAY_Lab.pkt`
