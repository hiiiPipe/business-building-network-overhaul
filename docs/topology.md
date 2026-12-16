# Network topology and VLANs

## Topology

The network spans two buildings connected by multimode fiber.

![Network topology](images/diagrams/network-topology.png)

The diagram was made in [draw.io](https://draw.io).

## VLAN segmentation

| VLAN ID | Name | Network |
| --- | --- | --- |
| 1 | Default | `192.168.2.1/24` |
| 2 | VoIP Gateway | Grandstream GXW4224 |
| 5 | Administration | `192.168.5.1/24` |
| 10 | Stuff | `192.168.10.1/24` |
| 15 | Servers | `192.168.15.1/24` |
| 20 | Security | `192.168.20.1/24` |
| 25 | Guest | `192.168.25.1/24` |