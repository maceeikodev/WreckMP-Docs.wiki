All classes listed below are in **WreckMP.dll** and in the namespace **WreckMP**.

## GameEvent
Core class for sending data between players.

### Hash
The unique hash of the game event computed from the name.
```cs
public int Hash { get; }
```

### Name
The unique name of the game event assigned in constructor.
```cs
public string Name { get; }
```

### TargetScene
The target game scene of the game event assigned in constructor.
```cs
public GameScene TargetScene { get; }
```

### GameEvent(string, Action<GameEventReader>, GameScene)
Creates an instance of GameEvent.
```cs
public GameEvent(string name, Action<GameEventReader> callback, GameScene targetScene = GameScene.GAME);
```
`name` - Unique name of the event that will be used for identification.

`callback` - An action to call when the event is received via network.

`targetScene` - Target scene to receive the event in. If it's received when different scene is loaded, the callback won't be called.