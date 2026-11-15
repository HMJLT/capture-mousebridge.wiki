# UDP Protocol

The desktop UDP transport sends fixed 16-byte datagrams to port 4210. The ESP32 firmware accepts the same layout in STA and AP modes.

| Offset | Length | Meaning |
| --- | --- | --- |
| 0 | 1 | Device: `0x01` keyboard, `0x02` mouse, `0x03` control |
| 1 | 1 | Keyboard modifiers or control command |
| 2..7 | 6 | HID usages for keyboard rollover |
| 8..9 | 2 | Mouse dx, little-endian int16 |
| 10..11 | 2 | Mouse dy, little-endian int16 |
| 12 | 1 | Mouse button mask |
| 13 | 1 | Wheel int8 |
| 14..15 | 2 | Little-endian sequence number |

Control commands are `1` ping, `4` set interval, `5` release all, and `6` status. Repeated non-zero sequence numbers are ignored. The firmware releases all HID state after two seconds without input.
