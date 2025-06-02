# New API
## Reference WreckAPI
Before you can start syncing your mod, you need to reference WreckAPI in your mod project. In order to do that, follow these steps:
1. Download the latest release of [WreckAPI](https://github.com/maceeikodev/WreckMP_Ref)
2. In Visual studio, open your project and go to the **Solution browser** window
2. Right click **References** and select **Add reference**
4. Open **WreckMP_Ref.dll** and click **OK**

**WreckMP_Ref.dll** is a mod reference, and will be always present, even in singleplayer, so you can freely reference it without worrying, unlike the Legacy API.

# Legacy API (not recommended)

## Reference WreckMP.dll
Before you can start syncing your mod, you need to reference WreckMP in your mod project. In order to do that, follow these steps:
1. Download the latest **Manual WreckMP update package** from [WreckMP Nexusmods page](https://www.nexusmods.com/mysummercar/mods/5271?tab=files)
2. Extract the downloaded ZIP file
3. In Visual studio, open your project and go to the **Solution browser** window
4. Right click **References** and select **Add reference**
5. Open **WreckMP.dll** from the ZIP file that you've downloaded and click **OK**

## Allowing your mod to run without WreckMP
When you're syncing your mod, depending on the implementation it can either work only with WreckMP installed, or both in singleplayer and multiplayer sessions. The later is slightly less convenient to implement, but is preferred unless you're making some special multiplayer-only mod.

Why is it less convenient to allow use in singleplayer? When you reference WreckMP in your project, and it's not present on runtime (such as when using synced mod without WreckMP installed), it doesn't throw an error and continues to work fine as long as you don't do one of the following things:
1. Using `using WreckMP;` at the top of your files
2. Calling a method/constructor referencing WreckMP
3. Defining a variable of a WreckMP type in your classes
4. Using lambda methods referencing WreckMP
5. Defining a method with WreckMP types in the parameters

This class will perform different actions depending on whether WreckMP is installed or not, and will continue to function normally if WreckMP is not present. If you are making a multiplayer-only mod, reference WreckMP just like you would any other required reference.
```cs
using System;
// No "using WreckMP"

public class ExampleClass 
{
    object exampleEvent; // Storing WreckMP type as a generic object in class definition
    
    // This constructor is called from mod class
    public ExampleClass()
    {
        // Is it recommended to make this a public static get-only property in your mod class for ease of use
        // This is a system call and is not referencing WreckMP at all, so it will run fine without WreckMP as well
        bool wreckMP_loaded = Environment.GetEnvironmentVariable("WreckMP-Present") != null;
        if (wreckMP_loaded) Constructor_MP();
        else Constructor_SP();
    }

    void Constructor_SP()
    {
        // This is being called ONLY in singleplayer session
        // Do something ...
    }

    void Constructor_MP()
    {
        // This method gets called ONLY in multiplayer session, so you can reference WreckMP here
        // Not using lambda for event callback
        exampleEvent = new WreckMP.GameEvent("ExampleEvent", ExampleEventCallback);
    }

    // Using WreckMP type in parameters won't stop the mod from loading, 
    // but will cause some sneaky errors on runtime and it could fail to instantiate the class properly
    void ExampleEventCallback(object _packet)
    {
        WreckMP.GameEventReader packet = _packet as WreckMP.GameEventReader;
        bool isHost = WreckMP.WreckMPGlobals.IsHost;
        // Do something...
    }

    // This method is called from mod class to send example event
    public void SendEvent()
    {
        // Is it recommended to make this a public static get-only property in your mod class for ease of use
        // This is a system call and is not referencing WreckMP at all, so it will run fine without WreckMP as well
        bool wreckMP_loaded = Environment.GetEnvironmentVariable("WreckMP-Present") != null;
        if (wreckMP_loaded) _SendEvent();
    }

    void _SendEvent()
    {
        // Since the variable of WreckMP type is stored as a generic object in memory, it has to be parsed to its respective type before using
        WreckMP.GameEvent e = exampleEvent as WreckMP.GameEvent;
        e.SendEmpty();
    }
}
```