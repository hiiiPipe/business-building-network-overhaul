# Wi-Fi, VoIP and cabling

## Wi-Fi network

| SSID | VLAN | Purpose |
| --- | --- | --- |
| Office-Users | 10 | staff devices |
| Office-Guests | 25 | guests, isolated from internal network |

Access points: Ubiquiti U6.

![Wi-Fi in UniFi Controller](images/screenshots/wifi.png)

## VoIP telephony

- Isolated VLAN for the Grandstream gateway.
- Static IP addresses for all VoIP devices.

## Patch panel and sockets

Sockets and patch panels are organized by offices, with labels for easier management.

![Patch panel, building 1](images/screenshots/building1-patchpanel.jpg)

![Patch panel, building 2](images/screenshots/building2-patchpanel.jpg)

![Cable mapping](images/screenshots/cable-mapping.png)
