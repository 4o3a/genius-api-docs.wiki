### LIST
This command is used to list the available FlexRadio devices connected to a LAN.

```
C<seq_number>|flex list
```
Example:
```
C77|flex list
```

The command will return the list of discovered radios in multiple responses with the same <seq_number>, containing a message with radio information prior to returning the OK status.

See [Response Format](Antenna-Genius-TCPIP-API#response-format) for details on the format of the response messages from the radio

Response Example:
```
R77|0|flex model=FLEX-6700 serial=1514-3143-6700-7544 nickname=Ranko callsign=4O3A
R77|0|
```
| Parameter | Value|
|---|---|
|model|FlexRadio model|
|serial|Serial number - used to bind to the AG device|
|nickname|Radio nickname|
|callsign|Configured callsign|

### GET

### SET