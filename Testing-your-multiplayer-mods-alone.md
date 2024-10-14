# Introduction
Just as any other project, when you will be syncing your mod for WreckMP you will need to test what you've implemented. Although testing multiplayer things can be a bit more tricky because you always need someone that is going to be testing with you, right? Well, not really. Although it is recommended to always test with other people before releasing the update, at the stage when you are debugging, constantly sending new builds of your mod to your friend can be quite annoying. 

For simple debugging and quickly testing your implementations, WreckMP has so called **packet recording**. The way it works is when you start recording, all packets that you would sent to other players are written to a file until you stop the recording, and when you start the playback, they are read from the file and "sent" back to you. This usually works very well for approximation, but **always test with a minimum of 3 real people on a lobby before publishing an update**.

**TIP:** Packet recording feature can also come in handy when creating cinematics, because it shows the player model and you can put more focus on the camera angle as everything the player does is already recorded.
# Usage
Both recording and playback is controlled through the WreckMP console.
## Recording packets
Start recording packets using the command:

`/rec <name>` - replace \<name\> with the name of the file it will be saved to (do not include extension)

Once you start recording, test whatever you've synced. For example, if you synced the door, open and close the door. Once you're done, stop the recording using the command:

`/stoprec`
## Playing packets
Play your recording using the command:

`/play <name>` - replace \<name\> with the name of the file you've created previously

If you see your player model do everything you did when recording, then congratulations, your sync probably works! (always test with a minimum of 3 real people on a lobby to be sure)

If for whatever reason you want to stop the playback before it ends, you can do so using the command:

`/stopplay`