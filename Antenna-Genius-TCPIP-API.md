The Antenna Genius (AG) TCP/IP API performs the following functions:

1. Issuing [commands](/) to the AG
2. Querying the AG for status
3. Asynchronously receiving [status information](/) from the AG
4. Locating AG devices via the [discovery protocol](Antenna-Genius-Discovery-protocol)

The command API is accessed using a TCP/IP socket connection to port 9007 of the AG. To locate AG devices on the local network, use the [discovery protocol](Antenna-Genius-Discovery-protocol)

## TCP/IP Command Protocol
### Command Prologue
Upon connecting to the client port, Antenna Genius will provide the firmware version installed, followed by the 'AG' identifier, and optional 'AUTH' phrase if the client connection is initiated from WAN. This information is provided each time the client connects to the Antenna Genius.

```
V<d.e.a.b> AG [AUTH]

V          = indicates version information
<d.e.a.b>  = major version number in decimal '.' minor version number in decimal '.' a '.' b
AG         = indicates the type of the device (Antenna Genius = AG)
AUTH       = if the client connection is initiated from WAN, the client must authenticate via [auth command](Antenna-Genius-TCPIP-auth)
```