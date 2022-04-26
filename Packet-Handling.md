# Packet Handling
Received packets follow a hierarchy for handling. First it is checked if the UID can be handled by default packet handlers and only then does it check the custom hierarchy to see if it can be handled there.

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

    public static void HandlePacketWithUIDOneHundred(Packet packet) {
        SampleTestPacket sampleTestPacket = new SampleTestPacket(packet); // This packet is defined in Packets.txt
        ServerLogger.ServerLog(sampleTestPacket.ArgFour);
    }
}
```