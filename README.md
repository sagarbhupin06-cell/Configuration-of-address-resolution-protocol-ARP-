# Configuration-of-address-resolution-protocol-ARP-
## AIM 
Configuration of Address Resolution Protocol (ARP)
ARP (Address Resolution Protocol) is a Layer-2 protocol used to map an IPv4 address to a MAC
address. Proper configuration and understanding of ARP is essential in network setup, troubleshooting,
and security.

## Table of Contents
1. Introduction
2. How ARP Works
3. Viewing ARP Tables
4. Static ARP Configuration
5. Dynamic ARP Entries
6. Clearing ARP Cache
7. ARP in Network Devices (Cisco Example)
8. ARP Issues & Troubleshooting
9. Security Considerations
10. References

## Introduction
ARP is used by devices in a LAN to identify the MAC address of another device using its IP address.
Without ARP, devices cannot communicate within the same network.

## How ARP Works
1. A device checks its ARP cache for an IP–MAC entry.
2. If no entry exists, it broadcasts an ARP Request.
3. The device owning the IP sends an ARP Reply with its MAC address.
4. The sender stores this in the ARP table.

## Viewing ARP Tables
- Windows: arp -a
- Linux: ip neigh or arp -n
- Cisco: show arp
## Static ARP Configuration
- Windows: arp -s
- Linux: ip neigh add lladdr dev nud permanent
- Cisco: arp ARPA
## Dynamic ARP Entries
Dynamic ARP entries are learned automatically and expire after timeout.
## Clearing ARP Cache
- Windows: netsh interface ip delete arpcache
- Linux: ip neigh flush all
- Cisco: clear ip arp
## ARP in Network Devices (Cisco)
- interface GigabitEthernet0/1
- arp timeout 1200
- arp 192.168.1.50 0011.2233.4455 ARPA
## ARP Issues & Troubleshooting
- IP conflicts
- Incorrect static ARP entries
- ARP table overflow
- Devices not responding to ARP requests
## Security Considerations
## ARP vulnerabilities:
- ARP Spoofing / Poisoning
- MITM attacks
## Mitigation:
- Dynamic ARP Inspection
- Static ARP for critical hosts
- Port security
- Encrypted protocols
## References
- RFC 826 – ARP
- Cisco ARP Documentation
- Linux iproute2 Manual
