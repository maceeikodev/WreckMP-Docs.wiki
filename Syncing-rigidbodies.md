# Introduction
Syncing rigidbodies is a crucial part, simply because they are everywhere. Rigidbodes that you create in PreLoad, OnLoad and PostLoad are found and registered by WreckMP automatically, so you don't have to worry about those. If you create rigidbodies on runtime though, you need to register them to the rigidbody manager so that they get synced.

# Implementation
## Syncing rigidbody created on runtime
To register a rigidbody, all you need is its instance and a unique hash that is going to identify it. When the game is loading, WreckMP puts together whole path to each rigidbody and uses the string's hash code as the rigidbody hash. If you are making some object that is created n times, a good way to create its hash is to append n to the name of the object and then convert the string to hash code. There is only one rule about the hash: it has to be unique.
```cs
GameObject prefab;
int n;

for (int i = 0; i < n; i++)
{
    GameObject newObj = GameObject.Instantiate(prefab);
    Rigidbody rb = newObj.GetComponent<Rigidbody>();
    rb.RegisterRigidbody($"ExampleObject{i}".GetHashCode());
}
```
See the documentation for [NetRigidbodyManager class](https://github.com/maceeikodev/WreckMP_Ref/wiki/netrigidbodymanager).

## Changing owner of a rigidbody
Each registered rigidbody has its owner. The owner is evaluating the rigidbody's physics, and when the rigidbody moves, he sends an update to all other players. By default every rigidbody's owner is the host of the session, but sometimes you might need to let one of the clients to move the rigidbody, and that's where changing the owner to the local player comes in handy. 

**KEEP ON MIND:** It is recommended that all rigidbodies remain owned by the host to minimize desync, so before you decide to change the ownership, try to look for an alternative solution to avoid changing ownership, or at least try to keep the time while client is owning a rigidbody minimal.
```cs
Rigidbody rb;

void ClaimOwnership()
{
    rb.RequestOwnership();
}
```
See the documentation for [NetRigidbodyManager class](https://github.com/maceeikodev/WreckMP_Ref/wiki/netrigidbodymanager).

# New API example
This example shows how to create a simple script that spawns a synced grabbable cube when F9 is pressed:
```cs
using UnityEngine;
using MSCLoader;
using WreckAPI;

public class CubeSpawner : MonoBehaviour
{
    Vector3 spawnpoint;
    int cubeCount = 0;
    
    GameEvent spawnCubeEvent;

    void Start()
    {
        spawnCubeEvent = new GameEvent($"SpawnCube", SpawnCubeCallback);
        if (WreckMPGlobals.IsHost) WreckMPGlobals.OnMemberReady(InitialSync);
    }

    void InitialSync(ulong connectedPlayer)
    {
        // No need to send initial sync if there are no cubes created
        if (cubeCount > 0) SendEvent(cubeCount, connectedPlayer);
    }

    void Update()
    {
        if (Input.GetKeyDown(KeyCode.F9))
        {
            SpawnCube();
            SendEvent();
        }
    }

    void SpawnCube()
    {
        GameObject cube = GameObject.CreatePrimitive(PrimitiveType.Cube);
        int cubeID = cubeCount++;
        cube.name = $"Grabbable cube {cubeID}(xxxxx)";
        cube.transform.position = spawnpoint;
        Rigidbody rb = cube.AddComponent<Rigidbody>();
        cube.MakePickable();
        rb.RegisterRigidbody(cube.name.GetHashCode());
    }

    // Tip: Setting the Steam ID of the event target to 0 will work the same as omitting it; The event will be sent to everyone
    void SendEvent(int cubeCount = 1, ulong target = 0)
    {
        using var writer = spawnCubeEvent.Writer();
        writer.Write(cubeCount); // Useful for initial sync
        writer.Send(target);
    }

    void SpawnCubeCallback(GameEventReader packet)
    {
        int amount = packet.ReadInt32();
        for (int i = 0; i < amount; i++)
        {
            SpawnCube();
        }
    }
}
```

# Legacy API example (not recommended)
This example shows how to create a simple script that spawns a synced grabbable cube when F9 is pressed:
```cs
using UnityEngine;
using MSCLoader;

public class CubeSpawner : MonoBehaviour
{
    Vector3 spawnpoint;
    int cubeCount = 0;
    
    bool WreckMPPresent = Environment.GetEnvironmentVariable("WreckMP-Present") != null;
    object spawnCubeEvent;

    void Start()
    {
        if (WreckMPPresent) StartMP();
    }

    void StartMP()
    {
        spawnCubeEvent = new WreckMP.GameEvent($"SpawnCube", SpawnCubeCallback);
        if (WreckMP.WreckMPGlobals.IsHost) WreckMP.WreckMPGlobals.OnMemberReady.Add(InitialSync);
    }

    void InitialSync(ulong connectedPlayer)
    {
        // No need to send initial sync if there are no cubes created
        if (cubeCount > 0) SendEvent(cubeCount, connectedPlayer);
    }

    void Update()
    {
        if (Input.GetKeyDown(KeyCode.F9))
        {
            SpawnCube();
            if (WreckMPPresent) SendEvent();
        }
    }

    void SpawnCube()
    {
        GameObject cube = GameObject.CreatePrimitive(PrimitiveType.Cube);
        int cubeID = cubeCount++;
        cube.name = $"Grabbable cube {cubeID}(xxxxx)";
        cube.transform.position = spawnpoint;
        Rigidbody rb = cube.AddComponent<Rigidbody>();
        cube.MakePickable();
        if (WreckMPPresent) RegisterRigidbody(rb, cube.name.GetHashCode());
    }

    void RegisterRigidbody(Rigidbody rb, int hash)
    {
        WreckMP.NetRigidbodyManager.AddRigidbody(rb, hash);
    }

    // Tip: Setting the Steam ID of the event target to 0 will work the same as omitting it; The event will be sent to everyone
    void SendEvent(int cubeCount = 1, ulong target = 0)
    {
        var spawnCubeEvent = this.spawnCubeEvent as WreckMP.GameEvent;
        using var writer = spawnCubeEvent.Writer();
        writer.Write(cubeCount); // Useful for initial sync
        writer.Send(target);
    }

    void SpawnCubeCallback(object _packet)
    {
        WreckMP.GameEventReader packet = _packet as WreckMP.GameEventReader;
        int amount = packet.ReadInt32();
        for (int i = 0; i < amount; i++)
        {
            SpawnCube();
        }
    }
}
```