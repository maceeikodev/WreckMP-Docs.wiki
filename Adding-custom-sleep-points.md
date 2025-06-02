# Introduction
WreckMP changes the way sleeping works, in WreckMP you can lay in bed without sleeping and stand up, and everyone falls asleep only when everyone is laying down. If your mod adds sleeping points, luckily for you WreckMP allows you to create custom sleep triggers anywhere you want.

# Implementation
The implementation is relatively easy, one API call:
```cs
GameObject item; // If your bed is pickable, set this to the root of the item, otherwise set this to null
GameObject sleepTrigger; // The pivot of your sleep trigger
bool makeCollider = false; // Set this to true if you haven't created a trigger collider on the sleep pivot in the prefab
Vector3 sleepingPosition, sleepingRotation; // Transform of the sleeping pose

WreckMPUtils.CreateSleepTrigger(makeCollider, item, sleepTrigger, sleepingPosition, sleepingRotation);
```
See the documentation for [NetSleepingManager class](https://github.com/maceeikodev/WreckMP-Docs/wiki/API-Documentation#netsleepingmanager).

# New API example
This example shows how to create a sleep trigger on the bus stop and on a pickable bed:
```cs
using WreckAPI;

Vector3 sleepPosBus, sleepRotBus, sleepPosBed, sleepRotBed;

void CreateSleepTrigger_BusStop()
{
    GameObject busStop = GameObject.Find("PLACEHOLDER");
    // Vanilla bus stop doesn't have a sleep trigger
    Transform sleepTrigger = new GameObject("Bus stop sleep trigger").transform;
    sleepTrigger.SetParent(busStop.transform);
    sleepTrigger.localPosition = new Vector3(/* PLACEHOLDER */);
    // Newly created object has no collider, so make collider is set to true
    WreckMPUtils.CreateSleepTrigger(true, null, sleepTrigger.gameObject, sleepPosBus, sleepRotBus);
}

void CreateSleepTrigger_PickableBed(GameObject bed)
{
    bed.MakePickable();
    GameObject sleepTrigger = bed.transform.Find("SleepTrigger").gameObject;
    // Sleep trigger is prepared with collider in the prefab, so make collider is set to false
    WreckMPUtils.CreateSleepTrigger(false, bed, sleepTrigger, sleepPosBed, sleepRotBed);
}
```

# Legacy API example (Not recommended)
This example shows how to create a sleep trigger on the bus stop and on a pickable bed:
```cs
Vector3 sleepPosBus, sleepRotBus, sleepPosBed, sleepRotBed;

void CreateSleepTrigger_BusStop()
{
    GameObject busStop = GameObject.Find("PLACEHOLDER");
    // Vanilla bus stop doesn't have a sleep trigger
    Transform sleepTrigger = new GameObject("Bus stop sleep trigger").transform;
    sleepTrigger.SetParent(busStop.transform);
    sleepTrigger.localPosition = new Vector3(/* PLACEHOLDER */);
    // Newly created object has no collider, so make collider is set to true
    WreckMP.NetSleepingManager.CreateSleepTrigger(true, null, sleepTrigger.gameObject, sleepPosBus, sleepRotBus);
}

void CreateSleepTrigger_PickableBed(GameObject bed)
{
    bed.MakePickable();
    GameObject sleepTrigger = bed.transform.Find("SleepTrigger").gameObject;
    // Sleep trigger is prepared with collider in the prefab, so make collider is set to false
    WreckMP.NetSleepingManager.CreateSleepTrigger(false, bed, sleepTrigger, sleepPosBed, sleepRotBed);
}
```