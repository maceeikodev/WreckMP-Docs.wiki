# Introduction

The core of multiplayer is, you guessed it, networking! You've probably heard the term "sync something", but what does it really mean to sync something? Sync is short form of "synchronization", so basically syncing something means sending data to synchronize the game for all players in the session. 

But now arises the question, how does one do that? Imagine a simple scenario, with Alice and Bob. 
- They are playing WreckMP together and both of them are looking at a red cube. 
- Now, Alice presses a key on her keyboard, which causes the cube to turn green. (Unpredictable change in the environment - has to be synced) 
- This is an unpredictable change, therefore Bob's game has no idea that Alice turned the cube green, and still displays the cube red on Bob's screen. (Usually referred to as desync)
- Alice's game now has to tell Bob's game that the cube changed color. (A network event is sent from Alice to Bob)
- Bob's game understands what Alice's game is saying and changes the cube color to green. (Successful sync)

What you've just read was a simple example of what is a sync good for. In case you're still confused about when is a sync needed, remember this: **Unpredictable changes in the environment are the only thing that has to be synced through network events.** So now that you've got a basic understanding about syncing and network events, let's take a look on how to do this in WreckMP.

# Implementation
Thanks to the new API, you can "create" game events in singleplayer too. It won't be very useful, as sending them won't do anything and the callback will never be called, but you don't have to worry whether WreckMP is loaded when creating and sending the event, that is all taken care of by the new API.
If you want to check whether WreckMP is loaded regardless, you can do so like this:
```cs
using WreckAPI;

bool wreckMPLoaded = WreckMPGlobals.IsMultiplayerSession;
```

## Creating a game event

Network events in WreckMP are handled with [GameEvent](https://github.com/maceeikodev/WreckMP_Ref/wiki/gameevent). Simply create an instance of [GameEvent](https://github.com/maceeikodev/WreckMP_Ref/wiki/gameevent) and your new event is ready to be sent and received. It is recommended to construct all game events you will need at the game load, to minimize problems.

```cs
GameEvent exampleEvent;
exampleEvent = new GameEvent("UniqueNameOfTheEvent", ExampleEventCallback);

void ExampleEventCallback(GameEventReader packet)
{
    // Invoked when the event is received from one of the players that are in the session
}
```
See the documentation for [GameEvent class](https://github.com/maceeikodev/WreckMP_Ref/wiki/gameevent).

## Sending a game event

There are 2 ways to send a game event. You can either send an empty game event, which means when you receive it you won't have any information to read, or you can send game event with whatever values you want using [GameEventWriter](https://github.com/maceeikodev/WreckMP_Ref/wiki/gameeventwriter) and you can read them when you receive the event. Regardless of which method you choose, you can also choose whether you will send the event to everyone or only a specific user, and whether you will send it via [TCP or UDP](https://www.geeksforgeeks.org/differences-between-tcp-and-udp/). For general updates you should keep it on UDP as default, but be careful that UDP packet cannot be bigger than 1024 bytes. For big packets that need to be sent e.g. on the game start, use TCP.

### Sending an empty game event:
```cs
GameEvent exampleEvent;
exampleEvent.SendEmpty();
```
### Sending a game event with a Vector3, uint and float:
```cs
GameEvent exampleEvent;

// GameEventWriter inherits IDisposable, so it is recommended to use with the "using" keyword
using GameEventWriter writer = exampleEvent.Writer();
writer.Write(new Vector3(69f, 4f, 20f));
writer.Write(123456u);
writer.Write(3.14159f);
writer.Send();
```
### Sending a game event with a float to a user of Steam ID 1234567890:
```cs
GameEvent exampleEvent;

using GameEventWriter writer = exampleEvent.Writer();
writer.Write(3.14159f);
writer.Send(1234567890uL); // Steam IDs are stored as ulong
```
### Sending a game event with a lot of data via safe TCP:
```cs
GameEvent exampleEvent;
byte[] bigBuffer;

using GameEventWriter writer = exampleEvent.Writer();
writer.Write(bigBuffer, 0, bigBuffer.Length);
writer.Send(0, true);
```
See the documentation for [GameEvent class](https://github.com/maceeikodev/WreckMP_Ref/wiki/gameevent).

## Receiving a game event

When WreckMP detects that your event has been received, the callback provided in the event constructor will be invoked. An instance of [GameEventReader](https://github.com/maceeikodev/WreckMP_Ref/wiki/gameeventreader) will be provided in the callback arguments, which you can use to read the data that you've written to the event before sending.

**!!! Important !!!** - Since [GameEventReader](https://github.com/maceeikodev/WreckMP_Ref/wiki/gameeventreader) and [GameEventWriter](https://github.com/maceeikodev/WreckMP_Ref/wiki/gameeventwriter) are binary serializers, they don't provide information about what type of data are they holding or in what format was the data serialized. They only store the raw byte representation of the values that you have written to them. Therefore, when reading the data you have to **read in the same order and data types as you write**. Failing to comply will result in incorrect values and/or out of range exceptions.

### Incorrect reading of game event data
```cs
GameEvent exampleEvent;

void SendExampleEvent(byte index, float value)
{
    using GameEventWriter writer = exampleEvent.Writer();
    writer.Write(index);
    writer.Write(value);
    exampleEvent.Send(writer);
}

void ExampleEventCallback(GameEventReader packet)
{
    // Order of reading not matching order of writing
    float value = packet.ReadSingle();
    int index = packet.ReadInt32(); // Incorrect data type - byte has been written, but int is read
}
```
### Correct reading of game event data
```cs
GameEvent exampleEvent;

void SendExampleEvent(byte index, float value)
{
    using GameEventWriter writer = exampleEvent.Writer();
    writer.Write(index);
    writer.Write(value);
    exampleEvent.Send(writer);
}

void ExampleEventCallback(GameEventReader packet)
{
    // Order of reading is the same as order of writing
    int index = packet.ReadByte(); // Correct data type is read
    float value = packet.ReadSingle();
}
```
See the documentation for [GameEventReader class](https://github.com/maceeikodev/WreckMP_Ref/wiki/gameeventreader) and [GameEventWriter class](https://github.com/maceeikodev/WreckMP_Ref/wiki/gameeventwriter).

# New API example
This example shows how to sync a simple door that opens/closes on click:
```cs
using UnityEngine;
using WreckAPI;

class SimpleDoor : MonoBehaviour
{
    GameEvent updateDoorEvent;
    string doorName;
    bool doorOpen;

    void Start()
    {
        // Do something ...
        
        // If you have multiple doors each door needs its own event with a UNIQUE name!
        updateDoorEvent = new GameEvent($"ToggleSimpleDoor{doorName}", UpdateDoorCallback);
        // This is explained on the next page
        if (WreckMPGlobals.IsHost) WreckMPGlobals.OnMemberReady(InitialSync);
    }

    // When a player joins, send them the state of the door to ensure complete sync
    // This is explained on the next page
    void InitialSync(ulong connectedPlayer)
    {
        SendEvent(connectedPlayer);
    }

    void Update()
    {
        bool clickedOnDoor;
        // Do something ...
        if (clickedOnDoor)
        {
            // Do not send event from ToggleDoor method,
            // so that when it's called from the event callback the event isn't looped
            ToggleDoor(!doorOpen);
            SendEvent(); 
        }
    }

    void ToggleDoor(bool open)
    {
        // Do something ...
        doorOpen = open;
    }

    // Tip: Setting the Steam ID of the event target to 0 will work the same as omitting it; The event will be sent to everyone
    void SendEvent(ulong target = 0)
    {
        using var writer = updateDoorEvent.Writer();
        writer.Write(doorOpen);
        writer.Send(target);
    }

    void UpdateDoorCallback(GameEventReader packet)
    {
        bool doorOpen = packet.ReadBoolean();
        ToggleDoor(doorOpen);
    }
}
```

# Legacy API example (not recommended)
This example shows how to sync a simple door that opens/closes on click:
```cs
using UnityEngine;

class SimpleDoor : MonoBehaviour
{
    object updateDoorEvent;
    string doorName;
    bool WreckMPPresent = Environment.GetEnvironmentVariable("WreckMP-Present") != null;
    bool doorOpen;

    void Start()
    {
        // Do something ...
        if (WreckMPPresent) StartMP();
    }

    void StartMP()
    {
        // If you have multiple doors each door needs its own event with a UNIQUE name!
        updateDoorEvent = new WreckMP.GameEvent($"ToggleSimpleDoor{doorName}", UpdateDoorCallback);
        // This is explained on the next page
        if (WreckMP.WreckMPGlobals.IsHost) WreckMP.WreckMPGlobals.OnMemberReady.Add(InitialSync);
    }

    // When a player joins, send them the state of the door to ensure complete sync
    // This is explained on the next page
    void InitialSync(ulong connectedPlayer)
    {
        SendEvent(connectedPlayer);
    }

    void Update()
    {
        bool clickedOnDoor;
        // Do something ...
        if (clickedOnDoor)
        {
            // Do not send event from ToggleDoor method
            // so that when it's called from the event callback the event isn't looped
            ToggleDoor(!doorOpen);
            if (WreckMPPresent) SendEvent(); 
        }
    }

    void ToggleDoor(bool open)
    {
        // Do something ...
        doorOpen = open;
    }

    // Tip: Setting the Steam ID of the event target to 0 will work the same as omitting it; The event will be sent to everyone
    void SendEvent(ulong target = 0)
    {
        var updateDoorEvent = this.updateDoorEvent as WreckMP.GameEvent;
        using var writer = updateDoorEvent.Writer();
        writer.Write(doorOpen);
        writer.Send(target);
    }

    void UpdateDoorCallback(object _packet)
    {
        WreckMP.GameEventReader packet = _packet as WreckMP.GameEventReader;
        bool doorOpen = packet.ReadBoolean();
        ToggleDoor(doorOpen);
    }
}
```