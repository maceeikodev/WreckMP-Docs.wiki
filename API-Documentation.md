All classes listed below are in **WreckMP.dll** and in the namespace **WreckMP**.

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
public void Send(GameEventWriter data, ulong target = 0, bool safe = true);
```
Send the game event.

`data` - The data to send.

`target` - Steam ID of the event recipient. Setting this to 0 will send the event to all connected players.

`safe` - True means use TCP (safe but slower), false means use UDP (unsafe but faster)

```cs
public void SendEmpty(ulong target = 0, bool safe = true);
```
Send the game event with no data.

`target` - Steam ID of the event recipient. Setting this to 0 will send the event to all connected players.

`safe` - True means use TCP (safe but slower), false means use UDP (unsafe but faster)

```cs
public void Unregister();
```
Unregisters the event. It will no longer be received.

```cs
public GameEventWriter Writer();
```
Request a data writer.

**Returns:** An object used to write data to the event body.