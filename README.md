# OSPF Routing Lab: 7 Routers in Cisco Packet Tracer

A single-area OSPF lab connecting seven Cisco 2911 routers in a serial chain, with dynamic routing across six networks.

![Network topology](topology.png)

## Objectives

- Configure IPv4 addressing on serial interfaces
- Enable OSPF so routers learn remote networks automatically
- Verify neighbor adjacencies and routing tables
- Test end-to-end connectivity with ping

## Topology

```
R4 --- R3 --- R2 --- R5 --- R6 --- R0 --- R1
   .1     .2     .3     .4     .5     .6   (192.168.x.0/24)
```

R0 to R6 stand for Router0 and Router0(1) to Router0(6) in Packet Tracer.

## Addressing Table

| Router | Se0/2/0 | Se0/2/1 |
|---|---|---|
| R4 | 192.168.1.1 | - |
| R3 | 192.168.1.2 | 192.168.2.1 |
| R2 | 192.168.2.2 | 192.168.3.1 |
| R5 | 192.168.3.2 | 192.168.4.1 |
| R6 | 192.168.4.2 | 192.168.5.1 |
| R0 | 192.168.5.2 | 192.168.6.1 |
| R1 | 192.168.6.2 | - |

Subnet mask: 255.255.255.0

## Sample Configuration (R3)

```
enable
configure terminal
interface serial0/2/0
 ip address 192.168.1.2 255.255.255.0
 no shutdown
interface serial0/2/1
 ip address 192.168.2.1 255.255.255.0
 clock rate 64000
 no shutdown
router ospf 1
 network 192.168.1.0 0.0.0.255 area 0
 network 192.168.2.0 0.0.0.255 area 0
end
write memory
```

The other routers follow the same pattern with their own addresses and networks. `clock rate` is set only on the DCE end of each serial link.

## Verification

| Command | Purpose |
|---|---|
| `show ip ospf neighbor` | Check OSPF adjacencies |
| `show ip route` | View routes (OSPF routes are marked `O`) |
| `show running-config` | Review the configuration |
| `show ip interface brief` | Check interface status and IP addresses |

## Result

Ping (ICMP) tests across the network were successful.

## How to Run

1. Install Cisco Packet Tracer.
2. Download `ospf-lab.pkt` from this repository.
3. Open it, wait for OSPF to converge, then run the commands above.

## Author

**Shamaim Fatima**
BS Telecommunication Systems, BZU Multan
