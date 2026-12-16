# Business Building Network Overhaul

Implementation of a segmented network with VLANs, Wi-Fi network and VoIP telephony in a hospital environment.

![Network topology](images/diagrams/network-topology.png)

## Used technologies

| Area | Technologies |
| --- | --- |
| Equipment | Ubiquiti EFG, Ubiquiti UniFi Switch, Ubiquiti U6 Access Point, Grandstream VoIP gateway, Cisco PoE Switch |
| Software | UniFi Controller, VLAN 802.1Q |
| Protocols | DHCP, Static IP, VoIP (SIP) |

## Results at a glance

- **42 devices** isolated in **7 VLANs**
- **80% of problems** were caused by bad cabling
- 160 m damaged UTP link between buildings replaced with multimode fiber

## Key learnings

- How to use VLAN tagging for traffic isolation.
- Setup and optimization of the Wi-Fi network in an enterprise environment.
- Integration of the VoIP system with the existing network infrastructure.
- Physical infrastructure is critical.
- VLAN segregation reduces complexity.

## Future improvements

- Implementation of RADIUS authentication for Wi-Fi users.
- Adding network monitoring (e.g. Zabbix + Grafana).
