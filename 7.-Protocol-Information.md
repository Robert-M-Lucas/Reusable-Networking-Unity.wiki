# Protocol Information
While the inner workings of this library don't have to be known to use it, it might still be helpful.

## Packet sections
- [4 bytes] Packet length - Describes how long the entire packet is
- [4 bytes] UID - Describes what type of packet this is
- [4 bytes] RID - Unique identifier of this packet if receive confirmation is required. If not, this is 0
- [4 bytes] Data Part 1 Length - Describes how long the first piece of data is
- [x bytes] Data Part 1
- [4 bytes] Data Part 2 Length - Describes how long the first piece of data is
- [x bytes] Data Part 2
- Last two are repeated for all data objects

