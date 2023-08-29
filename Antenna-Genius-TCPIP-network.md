### GET
Get device network configuration
```
C<seq_number>|network get
```
Example:
```
C34|network get
```
See [Response Format](Antenna-Genius-TCPIP-API#response-format) for details on the format of the response messages from the radio

Response Example:
```
R34|0|network dhcp=1 address=192.168.1.39 netmask=255.255.255.0 gateway=192.168.1.1 auth=213456
```
| Parameter | Value|
|---|---|
|dhcp|DHCP enabled (0 or 1)|
|address|Primary IP address|
|netmask|Network mask|
|gateway|Default gateway|
|auth|WAN auth password|
### SET