# Packet Types
Packets have a UID (Unique ID). The UID determines how the packet is handled and how its data is interpreted (see Packet Handling). Packets also have an RID (Response ID - see Protocol Information for more details) however this isn't a part of a packet type, this is unique every time the packet is sent.

## Auto Packet Type Generating
This library comes with an automatic packet type generator. In `Package\PacketGenerator` there is a file called `Packets.txt`.

All lines that don't have a `\` are comments.

The lines that are used to generate packets are formatted as follows (`\` separated):
- UID
- Packet Name (`Packet` will be added onto the end of this name for the class name
- Packet Attribute (e.g. x_pos, this can also include a default value such as x_pos=0.23)
- Packet Attribute Type (e.g. double)

The packet attributes with default values **must** come last

Currently supported types:
- string
- int
- double

## Usage
Look in Packet Handling for information on how these types can be used