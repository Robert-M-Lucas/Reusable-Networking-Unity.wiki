# Packet Handling
Received packets follow a hierarchy for handling. First it is checked if the UID can be handled by default packet handlers and only then does it check the custom hierarchy to see if it can be handled there.

## Packet Handler
A packet handler could look like this:
```C#
using System;
using System.Collections;
using System.Collections.Generic;

public class SampleServerPacketHandler : PacketHandlerParent
{
    public override Dictionary<int, Action<Packet>> UIDtoAction {get;} = new Dictionary<int, Action<Packet>> {
        {100, (Packet p) => HandlePacketWithUIDOneHundred(p)} // {UID, Function}
    };

    public SampleServerPacketHandler(){
        UIDtoAction.Add(100, (Packet p) => HandlePacketWithUIDThreeHundred(p));
    }

    public static void HandlePacketWithUIDOneHundred(Packet packet) {
        SampleTestPacket sampleTestPacket = new SampleTestPacket(packet); // This packet is defined in Packets.txt
        ServerLogger.ServerLog(sampleTestPacket.ArgFour);
    }

    public void HandlePacketWithUIDThreeHundred(Packet packet) {
        SampleTestPacket sampleTestPacket = new SampleTestPacket(packet); // This packet is defined in Packets.txt
        ServerLogger.ServerLog(sampleTestPacket.ArgFour);
    }
}
```

- Packet Handlers must inherit from `PacketHandlerParent` and must implement a `Dictionary<int, Action<Packet>> UIDtoAction {get;}`
- The key of the dictionary is the UID to handle and the key is the function to run when this packet is recieved
- Non static functions can be added to the dictionary in the constructor
- The functions receive a `Packet` argument which contains data about the recieved packet. This can be passed into the constructor of a packet type to decode the data (See Packet Object for more information about what data it carries).

## Adding a Packet Handler to the hierachy
The handler above could be added to the Server hierarchy using this code
```C#
Server.getInstance().hierachy.Hierachy.Add(new SampleServerPacketHandler());
```
- `hierachy.Hierachy` is a list, you can work with it as such adding and removing packet handlers
- In this example Server could be replaced with Client to do the same thing for a client (look in Server and Client for more information on how to get their instances)