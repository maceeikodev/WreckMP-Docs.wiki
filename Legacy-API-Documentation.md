# Disclaimer
This API is deprecated. Use [the new API](https://github.com/maceeikodev/WreckMP_Ref/wiki) instead.

# Table of contents
All classes listed below are in **WreckMP.dll** and in the namespace **WreckMP**:
- [GameEvent](https://github.com/maceeikodev/WreckMP-Docs/wiki/API-Documentation#gameevent)
- [GameEventReader](https://github.com/maceeikodev/WreckMP-Docs/wiki/API-Documentation#gameeventreader)
- [GameEventWriter](https://github.com/maceeikodev/WreckMP-Docs/wiki/API-Documentation#gameeventwriter)
- [NetRigidbodyManager](https://github.com/maceeikodev/WreckMP-Docs/wiki/API-Documentation#netrigidbodymanager)
- [NetSleepingManager](https://github.com/maceeikodev/WreckMP-Docs/wiki/API-Documentation#netsleepingmanager)
- [NetVehicle](https://github.com/maceeikodev/WreckMP-Docs/wiki/API-Documentation#netvehicle)
- [NetVehicleManager](https://github.com/maceeikodev/WreckMP-Docs/wiki/API-Documentation#netvehiclemanager)
- [OwnedRigidbody](https://github.com/maceeikodev/WreckMP-Docs/wiki/API-Documentation#ownedrigidbody)
- [Player](https://github.com/maceeikodev/WreckMP-Docs/wiki/API-Documentation#player)
- [WreckMPGlobals](https://github.com/maceeikodev/WreckMP-Docs/wiki/API-Documentation#wreckmpglobals)

# Documentation
## GameEvent
Core class for sending data between players.

### Properties
`public int Hash { get; }` - The unique hash of the game event computed from the name.

`public string Name { get; }` - The unique name of the game event assigned in constructor.

`public GameScene TargetScene { get; }` - The target game scene of the game event assigned in constructor.

### Constructors
```cs
public GameEvent(string name, Action<GameEventReader> callback, GameScene targetScene = GameScene.GAME);
```
Creates an instance of GameEvent.

`name` - Unique name of the event that will be used for identification.

`callback` - An action to call when the event is received via network.

`targetScene` - Target scene to receive the event in. If it's received when different scene is loaded, the callback won't be called.

### Methods
```cs
public void Send(GameEventWriter data, ulong target = 0, bool safe = false);
```
Send the game event.

`data` - The data to send.

`target` - Steam ID of the event recipient. Setting this to 0 will send the event to all connected players.

`safe` - True means use TCP (safe but slower), false means use UDP (unsafe but faster, max packet size is 1024 bytes!!)

```cs
public void SendEmpty(ulong target = 0, bool safe = false);
```
Send the game event with no data.

`target` - Steam ID of the event recipient. Setting this to 0 will send the event to all connected players.

`safe` - True means use TCP (safe but slower), false means use UDP (unsafe but faster, max packet size is 1024 bytes!!)

```cs
public void Unregister();
```
Unregisters the event. It will no longer be received.

```cs
public GameEventWriter Writer();
```
Request a data writer.

**Returns:** An object used to write data to the event body.

## GameEventReader
An object used to read data from the event body. Inherits from [System.IO.BinaryReader](https://learn.microsoft.com/en-us/dotnet/api/system.io.binaryreader?view=net-8.0).
### Fields
`public ulong sender;` - Steam ID of the sender.
### Properties
`public int Length { get; }` - The total length of the data in bytes.
### Methods
```cs
public Vector3 ReadVector3();
```
Read Vector3 from the current stream position.

**Returns:** The parsed Vector3.

```cs
public int UnreadLength();
```
Calculates the unread bytes in the stream.

**Returns:** Total bytes that haven't been read yet.

## GameEventWriter
An object used to write data to the event body. Inherits from [System.IO.BinaryWriter](https://learn.microsoft.com/en-us/dotnet/api/system.io.binarywriter?view=net-8.0).
### Methods
```cs
public void Write(Vector3 vector3);
```
Write Vector3 to the buffer.

`vector3` - The vector3 to write.

```cs
public void Send(ulong target = 0, bool safe = false);
```
Send the packet with current data. Equivalent to GameEvent.Send(this, target, safe);

`target` - Steam ID of the event recipient. Setting this to 0 will send the event to all connected players.

`safe` - True means use TCP (safe but slower), false means use UDP (unsafe but faster, max packet size is 1024 bytes!!)

## NetRigidbodyManager
Rigidbody manager required to sync your rigidbodies.

### Static methods
```cs
public static OwnedRigidbody AddRigidbody(Rigidbody rb, int hash);
```
Register a rigidbody. Do NOT register rigidbodies created in PreLoad / OnLoad / PostLoad! They are registered automatically.

`rb` - The rigidbody to register.

`hash` - Unique hash to identify the rigibody.

**Returns:** The newly created and registered OwnedRigidbody object.
```cs
public static OwnedRigidbody GetOwnedRigidbody(int hash);
```
Get OwnedRigidbody by its hash.

`hash` - The hash of the requested rigidbody.

**Returns:** The requested OwnedRigidbody, if found, otherwise null.
```cs
public static int GetRigidbodyHash(Rigidbody rb);
```
Get a hash of a rigidbody.

`rb` - The rigidbody to look for.

**Returns:** The hash of the requested rigidbody, if found, otherwise 0.
```cs
public static void RequestOwnership(Rigidbody rigidbody);
public static void RequestOwnership(OwnedRigidbody orb);
```
Set a rigidbody's owner to local player.

`rigidbody` - The rigidbody to change owner of.

`orb` - The OwnedRigidbody to change owner of.

## NetSleepingManager
Sleeping manager required to create your own sleep triggers.

### Static methods
```cs
public static void CreateSleepTrigger(bool makeCollider, GameObject gameObject, GameObject sleepTriggerObj, Vector3 pivotPos, Vector3 pivotRot);
```
Create a sleep trigger.

`makeCollider` - If set to true, creates a trigger sphere collider of radius 0.4m on the sleepTriggerObj.

`gameObject` - The root game object of the pickable bed, if it's able to be picked up, otherwise set to null.

`sleepTriggerObj` - The pivot on which the sleep trigger will be created.

`pivotPos` - Sleeping pose pivot position.

`pivotRot` - Sleeping pose pivot euler angles.

## NetVehicle
Class used to store a vehicle object whose physics and controls are synced.

### Fields
`public NetVehicleDriverPivots driverPivots;` - Class containing all pivot points for driver animation.

### Properties
`public AxisCarController AxisCarController { get; set; }` - Axis controller of the vehicle.

`public ulong Driver { get; internal set; }` - Steam ID of the user who's overriding the controls. The controls aren't overriden if Driver is equal to 0 or WreckMPGlobals.UserID

`public bool DriverSeatTaken { get; }` - Whether the driver seat is taken.

`public Drivetrain Drivetrain { get; set; }` - Drivetrain of the vehicle.

`public int Hash { get; internal set; }` - Unique hash of the vehicle used for identification.

`public ulong Owner { get; internal set; }` - Steam ID of the vehicle's rigidbody's owner.

`public Rigidbody Rigidbody { get; set; }` - Rigidbody of the vehicle.

`public Transform Transform { get; set; }` - Root transform of the vehicle.

### Constructors
```cs
public NetVehicle(Transform transform);
```
Creates an instance of NetVehicle class. This does NOT register the vehicle!

`transform` - The root transform of the vehicle.

### Methods
```cs
public Transform AddPassengerSeat(Vector3 triggerOffset, Vector3 headPivotOffset);
```
Adds a passenger seat to the vehicle.

`triggerOffset` - Passenger seat offset from the root transform.

`headPivotOffset` - Head offset of the passenger mode.

**Returns:** Root transform of the newly created passenger seat.

```cs
public void SendEnterDrivingMode();
```
Make car controls update from local player for everyone else.

```cs
public void SendExitDrivingMode();
```
Stop controls from being updated from local player.

## NetVehicleManager
Vehicle manager required to register your NetVehicle.

### Static methods
```cs
public static void CreateTowHookTrigger(GameObject pivot);
```
Create tow hook trigger on the specified pivot.

`pivot` - The pivot to create tow hook on. The pivot's parent has to be the root vehicle transform, or other unique named object.

```cs
public static void RegisterNetVehicle(NetVehicle netVeh);
```
Registers a vehicle.

`netVeh` - The vehicle object to register.

## OwnedRigidbody
Helper class for a rigidbody with an owner.

### Fields
`public Transform transform;` - The transform of the rigidbody.

### Properties
`public ulong OwnerID { get; internal set; }` - The Steam ID of the rigidbody owner. The owner is overriding the rigidbody's properties for other players when they update.

`public Rigidbody Rigidbody { get; }` - The rigidbody object.

## Player
A player that is connected to the session. Inherits from [UnityEngine.MonoBehaviour](https://docs.unity3d.com/ScriptReference/MonoBehaviour.html).

### Fields
`public GameObject player;` - The root of the player model.

### Properties
`public ulong SteamID { get; internal set; }` - Steam ID of the player.

`public string PlayerName { get; }` - The Steam name of the player.

`public Vector3 HeadPos { get; }` - The player's head position.

## WreckMPGlobals
Set of global fields and properties.

### Fields
`public static Action<ulong> OnMemberJoin;` - Invoked when a user establishes connection.

`public static List<Action<ulong>> OnMemberReady;` - Invoked when a user finishes loading game and WreckMP.

`public static Action<ulong> OnMemberExit;` - Invoked when a user leaves the session.

`public static Action<GameObject> OnPlayerModelCreated;` - Invoked when a player model is created.

### Properties
`public static bool IsHost { get; }` - Specifies whether the local player is the host of the session.

`public static ulong HostID { get; }` - Get the Steam ID of the session host.

`public static ulong UserID { get; }` - Get the Steam ID of the local player.

`public static Dictionary<ulong, Player> Players { get; }` - Get all players by their Steam ID.