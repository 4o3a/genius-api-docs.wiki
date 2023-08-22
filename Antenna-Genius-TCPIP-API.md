### Antenna Genius TCP/IP API
The Antenna Genius (AG) TCP/IP API performs the following functions:

1. Issuing [commands](/) to the AG
2. Querying the AG for status
3. Asynchronously receiving [status information](/) from the AG
4. Locating AG devices via the [discovery protocol](Antenna-Genius-Discovery-protocol)

The command API is accessed using a TCP/IP socket connection to port 9007 of the AG. To locate AG devices on the local network, use the [discovery protocol](Antenna-Genius-Discovery-protocol)