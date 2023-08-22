Antenna Genius Discovery protocol broadcasts the device information on the local area network (LAN) via UDP on port 9007 with the following string format:
```
AG ip=%u.%u.%u.%u port=%u v=%u.%u.%u serial=%s name=%s ports=%u antennas=%u mode=%s uptime=%u
```

UDP broadcasted message is formatted as a string that starts with 'AG' followed by multiple property=value pairs separated by white space.

```
ip        // LAN IP address for client connection(s)
port      // TCP port for client connection(s)
v         // Firmware version installed
serial    // Unique serial number generated based on network adapter MAC address (last six hex numbers)
name      // User-defined network name
ports     // Number of radio ports available
antennas  // Number of antenna ports available
mode      // AG stack operating mode [master|slave]
uptime    // Number of seconds since the last power-on
```

UDP packet with above information is broadcasted on local area network every 1 second.