GPIO ports on the OneControl can be configured to be inputs. On the SWTbahn Standard platform, GPIO port 39 (`0x27`) on OneControl2 is configured as an active-high input to receive the lantern clock synchronisation signal from OneControl1. Every time the input changes from high to low, OneControl2 sends an `MSG_LC_STAT` feedback to the host computer. When the clock synchronisation wire is disconnected from port 39, no feedback is received.

This feedback is interpreted by libbidib as a peripheral that has not been configured because a peripheral mapping cannot be found for port 39. The following error is reported in syslog:
```
libbidib: No peripheral on port 0x27 0x00 configured for node address 0x04 0x00 0x00 0x00
```