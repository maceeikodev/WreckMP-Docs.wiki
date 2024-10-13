# Introduction
When adding an NPC vehicle, you could sync them by just syncing the root rigidbody of the vehicle, but to sync it properly, the vehicle has to be registered to [NetVehicleManager](https://github.com/maceeikodev/WreckMP-Docs/wiki/API-Documentation#netvehiclemanager). Registering a drivable vehicle follows the same steps as syncing an NPC vehicle, although you will need to sync all your various dashboard buttons and knobs yourself.

# Implementation
## Registering a vehicle
Registering a vehicle is a very simple process. Just make sure that the vehicle has AxisCarController, Drivetrain and Rigidbody components attached.
```cs
GameObject rootVehicleGameObject;

NetVehicle vehicle = new NetVehicle(rootVehicleGameObject.transform);
NetVehicleManager.RegisterVehicle(vehicle);
```
See the documentation for [NetVehicle class](https://github.com/maceeikodev/WreckMP-Docs/wiki/API-Documentation#netvehicle).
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
See the documentation for [NetVehicle class](https://github.com/maceeikodev/WreckMP-Docs/wiki/API-Documentation#netvehicle).
## Adding tow hooks
Adding tow hooks is again an easy process. Since creating tow hooks doesn't need reference to the NetVehicle, you can even add tow hook to something that is not a vehicle (if you ever find a use in that).

**KEEP ON MIND:** The parent of the tow hook pivot has to be either the root vehicle object, or other unique named object, as the parent's name is used for tow hook identification.
```cs
Transform vehicle;

GameObject towHook = new GameObject("HookFront");
towHook.transform.SetParent(vehicle);
towHook.transform.localPosition = new Vector3(/* PLACEHOLDER */);
NetVehicleManager.CreateTowHookTrigger(towHook);
```
See the documentation for [NetVehicleManager class](https://github.com/maceeikodev/WreckMP-Docs/wiki/API-Documentation#netvehiclemanager).
## Updating the vehicle driver
Work in progress ...
# Example
Registering simple drivable