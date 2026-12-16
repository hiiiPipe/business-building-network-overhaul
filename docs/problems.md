# Problems and solutions

Problems encountered during the project, with the cause and the fix for each.

## Problem 1: Mismatch of LAN wiring standard

!!! failure "Problem"
    The network sockets in the building were connected according to the **T568A** standard, while the patch panel used the **T568B** standard.

**Why it was a problem**

- **Incomplete Gigabit Ethernet:** mismatched wiring dropped the speed from 1 Gbps to 100 Mbps.
- **Physical mismatch:** signal pairs were not mapped correctly, leading to performance loss.

!!! success "Solution"
    - Changed the wiring standard from T568A to T568B on all sockets.
    - Checked the speed with `iperf` and UniFi Controller after the intervention.

![Speed test](images/screenshots/speed-test.png)

## Problem 2: Too long UTP cable and damage

!!! failure "Problem"
    Two buildings were connected by a **160 m** UTP cable running under a main road. The link had very low speed (below 10 Mbps), cables damaged by asphalting (broken pairs, corrosion) and a UTP cable converted to 4 RJ11 telephone connectors.

**Why it was a problem**

- **Ethernet limitation:** the maximum recommended length of a UTP cable is **100 m**.
- **EMI interference:** the cables under the road were exposed to electromagnetic interference.

!!! success "Solution"
    - Replaced UTP with **multimode fiber** (MMF) between the buildings.
    - Used Ubiquiti fiber media converters to convert electrical to optical signals.

![Old installation, building 1](images/screenshots/building1-old.jpg)

## Problem 3: Poor VoIP integration between buildings

!!! failure "Problem"
    The VoIP gateway in Building 2 was unable to communicate with the PBX in Building 1.

**Why it was a problem**

- **Lack of VLAN segregation:** VoIP traffic was mixed with general network traffic.
- **Missing routing rules:** rules for VoIP protocols (SIP/RTP) did not exist.

!!! success "Solution"
    - Isolated VoIP traffic on VLAN 2.
    - Configured the UniFi switch to block communication between the VoIP gateway VLAN and other VLANs.

## Problem 4: Subnet conflict with VoIP modem

!!! failure "Problem"
    The VoIP modem used the same subnet (`192.168.2.1/24`) as some business computers, which caused duplicate IP addresses and unavailable network resources.

**Why it was a problem**

- **Lack of port isolation:** VoIP devices and computers shared the same broadcast domain.
- **UniFi default settings:** inter-VLAN routing allowed unauthorized communication.

!!! success "Solution"
    1. Enabled **Port Isolation** on the UniFi switch port for the VoIP gateway.
    2. Added firewall rules blocking traffic between the VoIP VLAN and business VLANs.

## Problem 5: Static DNS problems

!!! failure "Problem"
    Computers with manually set DNS addresses (e.g. `8.8.8.8`) had no access to internal resources.

**Why it was a problem**

- DNS servers could not resolve internal domains, so local services were unavailable.
- Users thought the Internet "went down".

!!! success "Solution"
    - Set local DNS servers (e.g. `192.168.5.1`) on all static devices.
    - Showed users how to use DHCP instead of manual settings.
