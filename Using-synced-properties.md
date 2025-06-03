# Introduction
Now you know everything about handling game events, so let's take a look on some higher level feature, which is a **synced property**. A synced property, as the name suggests, is a property of arbitrary type, whose value is automatically synced across all clients. 

While game events are useful for things like when a player clicks a button, synced properties can be useful e.g. for implementing a temperature slider on an AC unit, as shown in the example.

# Implementation
## Using basic synced properties
WreckAPI offers a few basic types of synced properties, which are:
- [SyncedBoolean](https://github.com/maceeikodev/WreckMP_Ref/wiki/SyncedBoolean)
- [SyncedColor](https://github.com/maceeikodev/WreckMP_Ref/wiki/SyncedColor)
- [SyncedDouble](https://github.com/maceeikodev/WreckMP_Ref/wiki/SyncedDouble)
- [SyncedFloat](https://github.com/maceeikodev/WreckMP_Ref/wiki/SyncedFloat)
- [SyncedInt16](https://github.com/maceeikodev/WreckMP_Ref/wiki/SyncedInt16)
- [SyncedInt32](https://github.com/maceeikodev/WreckMP_Ref/wiki/SyncedInt32)
- [SyncedInt64](https://github.com/maceeikodev/WreckMP_Ref/wiki/SyncedInt64)
- [SyncedString](https://github.com/maceeikodev/WreckMP_Ref/wiki/SyncedString)
- [SyncedVector2](https://github.com/maceeikodev/WreckMP_Ref/wiki/SyncedVector2)
- [SyncedVector3](https://github.com/maceeikodev/WreckMP_Ref/wiki/SyncedVector3)

They all inherit from [SyncedProperty](https://github.com/maceeikodev/WreckMP_Ref/wiki/SyncedProperty), and if you miss some type in this list, you can make your own. (More on that later)

Using a synced property is very easy; First you need to create an instance with a unique identifier, just like with game events.
```cs
SyncedFloat engineTemp;

void Start()
{
    engineTemp = new SyncedFloat("MyCarEngineTemperature");
}
```

Once that is done, you can use the Value property just like a normal float. When any of the clients change it, the change will automatically sync for everyone.
**TIP:** Use WreckMPGlobals.IsHost bool to limit only host to changing value of the property
```cs
SyncedFloat engineTemp;

void Update()
{
    if (WreckMPGlobals.IsHost)
    {
        engineTemp.Value = CalculateNewTemp();
    }

    ShowTempOnGauge(engineTemp.Value);
}
```

## Using update cooldown
Our engine temperature can be changing very often, which means update packets will be sent very often. To deal with that, we can set an **update cooldown** on the synced property. This way, if we change the value 100 times a second, but set the cooldown to 0.2s, only 5 update events will be sent, improving the performance greatly.

If you set a cooldown, it doesn't mean that the synced property will ignore all changes until the cooldown expires. If you set the cooldown to 1 second, and make 2 changes in an interval of 0.2 seconds, the second change will be sent once the cooldown expires, so you don't have to worry about your changes not being sent.
```cs
SyncedFloat engineTemp;

void Start()
{
    // In order to use Update cooldown, you need to tell the property to register timer
    // You can do that simply by setting the second parameter of the constructor to true
    engineTemp = new SyncedFloat("MyCarEngineTemperature", true) 
    {
        UpdateCooldown = 0.25f // This way the engine temperature will update 4 times per second for clients, rather than every frame
    };
}

void Update()
{
    if (WreckMPGlobals.IsHost)
    {
        engineTemp.Value = CalculateNewTemp();
    }

    ShowTempOnGauge(engineTemp.Value);
}
```
## Using toleration
Another great way to optimize the update packets being sent is using toleration. If you set toleration to a value greater than 0, the update packet is only sent after the difference between the current value and last updated value (last value that was sent through a packet) exceeds the toleration value. This is useful for our engine temperature calculation, because syncing decimal changes for our clients is pointless. (In this particular example, your case might be different)

Toleration is available for all basic types except these two:
- [SyncedBoolean](https://github.com/maceeikodev/WreckMP_Ref/wiki/SyncedBoolean)
- [SyncedString](https://github.com/maceeikodev/WreckMP_Ref/wiki/SyncedString)
```cs
SyncedFloat engineTemp;

void Start()
{
    engineTemp = new SyncedFloat("MyCarEngineTemperature")
    {
        toleration = 5f // This way our temperature will only update once it is changed by 5 degrees or more
    };
}

void Update()
{
    if (WreckMPGlobals.IsHost)
    {
        engineTemp.Value = CalculateNewTemp();
    }

    ShowTempOnGauge(engineTemp.Value);
}
```

## Creating synced property of custom type
There might be a situation where you want to create a synced property for your custom type, which is fully supported. Doing so is very straightforward, all you have to do is inherit the abstract class [SyncedProperty](https://github.com/maceeikodev/WreckMP_Ref/wiki/SyncedProperty), set the T, and implement the 3 abstract methods. You can find more detailed description in the API documentation of [SyncedProperty](https://github.com/maceeikodev/WreckMP_Ref/wiki/SyncedProperty).
```cs
public class SyncedVector2 : SyncedProperty<Vector2>
{
    // Implement the base constructor
    public SyncedVector2(string uid, bool registerTimer = false) : base(uid, registerTimer) { }

    // When new value is set, if the magnitude difference is bigger than this value the event is sent.
    public float tolerance = 0f;
    Vector2 lastUpdatedValue;

    // Last updated value is technically oldVal, but when it was last sent
    // So if value is gradually increased by small steps, it will be updated when the change is big enough
    protected override bool IsChanged(Vector2 oldVal, Vector2 newVal)
    {
        var diff = lastUpdatedValue - newVal;
        return diff.sqrMagnitude > (tolerance * tolerance);
    }

    protected override void Write(GameEventWriter p, bool initial)
    {
        p.Write(_value.x);
        p.Write(_value.y);
        lastUpdatedValue = _value;
    }

    protected override void Read(GameEventReader p)
    {
        float x = p.ReadSingle();
        float y = p.ReadSingle();
        // Don't change Value property, so that it doesn't fire another update packet and we don't get in a loop
        _value = new Vector2(x, y);
    }
}
```
Implementation of [SyncedVector2](https://github.com/maceeikodev/WreckMP_Ref/wiki/SyncedVector2)

# New API example
```cs
using UnityEngine;
using WreckAPI;

public class ACTemperatureSlider : MonoBehaviour
{
    AudioSource sound;

    readonly Vector3 minKnobPosition = Vector3.zero, maxKnobPosition = Vector3.right * 4f;
    const float minTemp = 18f, maxTemp = 24f;

    SyncedFloat temp;

    void Awake()
    {
        temp = new SyncedFloat(“ACTemperature”, true);
        temp.UpdateCooldown = 0.25f;
        temp.ReceivedUpdate += UpdateKnob;
    }

    void Start()
    {
        sound = GetComponent<AudioSource>();
    }

    void Update()
    {
        bool canInteract = /* some raycast logic */;
        if (!canInteract) return;

        float scrollInput;

        temp.Value = Mathf.Clamp(temp.Value + scrollInput, minTemp, maxTemp);
        UpdateKnob();
    }

    void UpdateKnob() 
    {
        float t = (temp.Value - minTemp) / (maxTemp - minTemp);
        transform.localPosition = Vector3.Lerp(minKnobPosition, maxKnobPosition, t);
        
        sound.Play();
    }
}
```

# Legacy API example (not recommended)
This feature is not available in the legacy API.