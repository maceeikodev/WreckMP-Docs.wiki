## Reference WreckMP.dll
Before you can start syncing your mod, you need to reference WreckMP in your mod project. In order to do that, follow these steps:
1. Download the latest **Manual WreckMP update package** from [WreckMP Nexusmods page](https://www.nexusmods.com/mysummercar/mods/5271?tab=files)
2. Extract the downloaded ZIP file
3. In Visual studio, open your project and go to the **Solution browser** window
4. Right click **References** and select **Add reference**
5. Open **WreckMP.dll** from the ZIP file that you've downloaded and click **OK**

## Allowing your mod to run without WreckMP
When you're syncing your mod, depending on the implementation it can either work only with WreckMP installed, or both in singleplayer and multiplayer sessions. The later is slightly less convenient to implement, but is preferred unless you're making some special multiplayer-only mod.