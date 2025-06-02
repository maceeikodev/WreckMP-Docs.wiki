# Introduction
When adding an NPC vehicle, you could sync them by just syncing the root rigidbody of the vehicle, but to sync it properly, the vehicle has to be registered. Registering a drivable vehicle follows the same steps as syncing an NPC vehicle, although you will need to sync all your various dashboard buttons and knobs yourself.

# Implementation
## Registering a vehicle
Registering a vehicle is a very simple process. Just make sure that the vehicle has AxisCarController, Drivetrain and Rigidbody components attached.
```cs
GameObject rootVehicleGameObject;

NetVehicle vehicle = new NetVehicle(rootVehicleGameObject.transform);
```
See the documentation for [NetVehicle class](https://github.com/maceeikodev/WreckMP_Ref/wiki/netvehicle).
## Adding passenger seats
Adding passenger seats is nothing hard either. Keep on mind that WreckMP adds its own passenger seats, so you might want to skip loading of your custom passenger seats if WreckMP is installed.
```cs
NetVehicle vehicle;
Vector3[] passengerModePivots; // Array of passenger modes' positions relative to the vehicle root game object
Vector3 headOffset; // Head offset for all passenger modes

for (int i = 0; i < passengerModePivots.Length; i++)
{
    vehicle.AddPassengerSeat(passengerModePivots[i], headOffset);
}
```
See the documentation for [NetVehicle class](https://github.com/maceeikodev/WreckMP_Ref/wiki/netvehicle).
## Adding tow hooks
Adding tow hooks is again an easy process. Since creating tow hooks doesn't need reference to the NetVehicle, you can even add tow hook to something that is not a vehicle (if you ever find a use in that).

**KEEP ON MIND:** The parent of the tow hook pivot has to be either the root vehicle object, or other unique named object, as the parent's name is used for tow hook identification.
```cs
Transform vehicle;

GameObject towHook = new GameObject("HookFront");
towHook.transform.SetParent(vehicle);
towHook.transform.localPosition = new Vector3(/* PLACEHOLDER */);
WreckMPUtils.CreateTowHookTrigger(towHook);
```
See the documentation for [WreckMPUtils class](https://github.com/maceeikodev/WreckMP_Ref/wiki/wreckmputils).
## Updating the vehicle driver
This step only applies for drivable vehicles. To allow players to control the vehicle, you need to define driver pivots first. The driver pivots are used for the driver IK animation, because they define where the player is holding the steering wheel, all 3 pedals and gearstick.
```cs
Transform vehicleTransform;
NetVehicle vehicle;

vehicle.DriverPivots.ThrottlePedal = vehicleTransform.Find("PLACEHOLDER"); // Pivot on throttle pedal [RIGHT LEG]
vehicle.DriverPivots.BrakePedal = vehicleTransform.Find("PLACEHOLDER"); // Pivot on brake pedal [LEFT LEG]
vehicle.DriverPivots.ClutchPedal = vehicleTransform.Find("PLACEHOLDER"); // Pivot on clutch pedal (if you have automatic, put same as brake pedal) [LEFT LEG WHEN CLUTCH IS PRESSED]
vehicle.DriverPivots.SteeringWheel = vehicleTransform.Find("PLACEHOLDER"); // Pivot on steering wheel [LEFT ARM]
vehicle.DriverPivots.GearStick = vehicleTransform.Find("PLACEHOLDER"); // Pivot on gear stick [RIGHT ARM]
vehicle.DriverPivots.DriverParent = vehicleTransform.Find("PLACEHOLDER"); // Pivot for whole body position
```
Once you've got that covered, you need to let WreckMP know when the driver changes. You can do that easily by calling `SendEnterDrivingMode` and `SendExitDrivingMode` from your driving mode script:

**TIP:** You might want to edit your driving mode script to watch for the `DriverSeatTaken` bool, so that nobody can enter driving mode when someone else is driving!
```cs
NetVehicle vehicle;
bool inDrivingMode = false;

void Update()
{
    // If local player is driver then he can leave, OR if he isn't and the seat is NOT taken, then he can enter
    bool canToggleDrivingMode = inDrivingMode || !vehicle.DriverSeatTaken;
    bool pressedEnter;
    bool inTrigger;
    // Do something ...
    if (inTrigger && pressedEnter && canToggleDrivingMode)
    {
        inDrivingMode = !inDrivingMode;
        if (inDrivingMode) vehicle.SendEnterDrivingMode();
        else vehicle.SendExitDrivingMode();
    }
}
```
See the documentation for [NetVehicle class](https://github.com/maceeikodev/WreckMP_Ref/wiki/netvehicle).

# New API example
This example shows how to register a simple drivable:
```cs
using WreckAPI;

void LoadVehicle(GameObject vehicle)
{
    // Do something ...
    
    var netVeh = new NetVehicle(vehicle.transform);
    
    netVeh.AddPassengerSeat(new Vector3(/* PLACEHOLDER */), Vector3.zero);

    // Pivots created in prefab
    WreckMPUtils.CreateTowHookTrigger(vehicle.transform.Find("HookFront"));
    WreckMPUtils.CreateTowHookTrigger(vehicle.transform.Find("HookRear"));

    netVeh.DriverPivots.ThrottlePedal = vehicleTransform.Find("PLACEHOLDER"); // Pivot on throttle pedal [RIGHT LEG]
    netVeh.DriverPivots.BrakePedal = vehicleTransform.Find("PLACEHOLDER"); // Pivot on brake pedal [LEFT LEG]
    netVeh.DriverPivots.ClutchPedal = vehicleTransform.Find("PLACEHOLDER"); // Pivot on clutch pedal (if you have automatic, put same as brake pedal) [LEFT LEG WHEN CLUTCH IS PRESSED]
    netVeh.DriverPivots.SteeringWheel = vehicleTransform.Find("PLACEHOLDER"); // Pivot on steering wheel [LEFT ARM]
    netVeh.DriverPivots.GearStick = vehicleTransform.Find("PLACEHOLDER"); // Pivot on gear stick [RIGHT ARM]
    netVeh.DriverPivots.DriverParent = vehicleTransform.Find("PLACEHOLDER"); // Pivot for whole body position

    vehicle.transform.Find("PLACEHOLDER").GetComponent<DrivingMode>().netVehicle = netVeh;
}

...

public class DrivingMode : MonoBehaviour
{
    internal NetVehicle netVehicle;
    bool inDrivingMode = false;

    void Update()
    {
        // If local player is driver then he can leave, OR if he isn't and the seat is NOT taken, then he can enter
        bool canToggleDrivingMode = inDrivingMode || !netVehicle.DriverSeatTaken;
        bool pressedEnter;
        bool inTrigger;

        // Do something ...

        if (inTrigger && pressedEnter && canToggleDrivingMode)
        {
            inDrivingMode = !inDrivingMode;
            
            if (inDrivingMode) vehicle.SendEnterDrivingMode();
            else vehicle.SendExitDrivingMode();
        }
    }
}
```

# Legacy API example (not recommended)
This example shows how to register a simple drivable:
```cs
void LoadVehicle(GameObject vehicle)
{
    // Do something ...
    if (Environment.GetEnvironmentVariable("WreckMP-Present") != null) LoadVehicle_MP(vehicle);
}

void LoadVehicle_MP(GameObject vehicle)
{
    WreckMP.NetVehicle netVeh = new WreckMP.NetVehicle(vehicle.transform);
    
    netVeh.AddPassengerSeat(new Vector3(/* PLACEHOLDER */), Vector3.zero);

    // Pivots created in prefab
    WreckMP.NetVehicleManager.CreateTowHookTrigger(vehicle.transform.Find("HookFront"));
    WreckMP.NetVehicleManager.CreateTowHookTrigger(vehicle.transform.Find("HookRear"));

    netVeh.driverPivots = new NetVehicleDriverPivots
    {
        throttlePedal = vehicleTransform.Find("PLACEHOLDER"), // Pivot on throttle pedal
        brakePedal = vehicleTransform.Find("PLACEHOLDER"), // Pivot on brake pedal
        clutchPedal = vehicleTransform.Find("PLACEHOLDER"), // Pivot on clutch pedal
        steeringWheel = vehicleTransform.Find("PLACEHOLDER"), // Pivot on steering wheel
        gearStick = vehicleTransform.Find("PLACEHOLDER"), // Pivot on gear stick
        driverParent = vehicleTransform.Find("PLACEHOLDER") // Pivot for whole body position
    };

    vehicle.transform.Find("PLACEHOLDER").GetComponent<DrivingMode>().netVehicle = netVeh;

    WreckMP.NetVehicleManager.RegisterVehicle(netVeh);
}

...

public class DrivingMode : MonoBehaviour
{
    internal object netVehicle;
    bool inDrivingMode = false;
    bool driverSeatTaken = false;
    bool wreckMP_present = Environment.GetEnvironmentVariable("WreckMP-Present") != null;

    void Update()
    {
        if (wreckMP_present) SetDriverSeatTaken();

        // If local player is driver then he can leave, OR if he isn't and the seat is NOT taken, then he can enter
        bool canToggleDrivingMode = inDrivingMode || !driverSeatTaken;
        bool pressedEnter;
        bool inTrigger;
        // Do something ...
        if (inTrigger && pressedEnter && canToggleDrivingMode)
        {
            inDrivingMode = !inDrivingMode;
            if (wreckMP_present) UpdatedDrivingMode_MP();
        }
    }

    void SetDriverSeatTaken()
    {
        driverSeatTaken = (vehicle as WreckMP.NetVehicle).DriverSeatTaken;
    }

    void UpdatedDrivingMode_MP()
    {
        WreckMP.NetVehicle vehicle = this.vehicle as WreckMP.NetVehicle;

        if (inDrivingMode) vehicle.SendEnterDrivingMode();
        else vehicle.SendExitDrivingMode();
    }
}
```