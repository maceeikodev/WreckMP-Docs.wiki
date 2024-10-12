# Introduction
Now that you've learnt how to send information over the network, another important thing you need to learn is **how to get information about connected players**, such as who is the host, who are the connected players, and also how to detect when a player joins or leaves.

# Implementation
## Listening for changes in player list
Often when syncing features of your mod you will need to implement **an initial sync** too. Initial sync is sent from the host to the player that joined the session, in order to sync progress that the other players did in meantime. There are 3 events regarding listening to changes in the player list:
- On member join - invoked for everyone immediately when a connection is established with a new user
- On member ready - invoked for everyone when the new user finishes loading game and mods (you want to do the initial sync here)
- On member exit - invoked for everyone when a user leaves the session
```cs
WreckMPGlobals.OnMemberJoin += user =>
{
    ModConsole.Log($"User of ID {user} has just established connection!");
};

WreckMPGlobals.OnMemberReady.Add(user =>
{
    ModConsole.Log($"User of ID {user} has just loaded game & mods and is ready to receive initial sync!");
});

WreckMPGlobals.OnMemberExit += user =>
{
    ModConsole.Log($"User of ID {user} has left the session!");
};
```
See the documentation for [WreckMPGlobals class](https://github.com/maceeikodev/WreckMP-Docs/wiki/API-Documentation#wreckmpglobals).

## Performing host-only operations
Knowing how to perform operations only if the local user is (not) a host is important too. For example, making everyone send initial sync is useless, because if there are 5 players in the lobby, then the new player will receive the initial sync 5 times. Thus, sending initial sync only as the host optimizes both the network and loading process.
```cs
GameEvent exampleEvent;

void Start()
{
    if (WreckMPGlobals.IsHost)
    {
        WreckMPGlobals.OnMemberReady.Add(SendInitialSync);
    }
}

void SendInitialSync(ulong newPlayer)
{
    using var writer = exampleEvent.Writer();
    // Write something ...
    exampleEvent.Send(writer, newPlayer);
}
```
See the documentation for [WreckMPGlobals class](https://github.com/maceeikodev/WreckMP-Docs/wiki/API-Documentation#wreckmpglobals).

## Getting information about connected players
You can also find player dictionary in [WreckMPGlobals class](https://github.com/maceeikodev/WreckMP-Docs/wiki/API-Documentation#wreckmpglobals). Since it is a dictionary, you can get [Player objects](https://github.com/maceeikodev/WreckMP-Docs/wiki/API-Documentation#player) directly by a Steam ID. It is useful if you need information about some player, such as their position or displayed name.
```cs
void TeleportObjectToPlayer(Transform obj, ulong playerId)
{
    Player player = WreckMPGlobals.Players[playerId];
    obj.position = player.player.transform.position;
    ModConsole.Log($"Teleported {obj.name} to {player.PlayerName}!");
}
```
See the documentation for [Player class](https://github.com/maceeikodev/WreckMP-Docs/wiki/API-Documentation#player).

# Example
This example shows how to create an MSCLoader command that displays position of all players in the session:
```cs
using MSCLoader;

public class ShowPlayersCommand : ConsoleCommand
{
    public override string Name => "getallplayers";

    public override void Run(string[] args)
    {
        if (Environment.GetEnvironmentVariable("WreckMP-Present") == null)
        {
            ModConsole.Log("You are in singleplayer!");
            return;
        }
        _Run();
    }

    void _Run()
    {
        foreach (var player in WreckMP.WreckMPGlobals.Players)
        {
            ModConsole.Log($"{player.Value.PlayerName} is at {player.Value.player.transform.position}");
        }
    }
}
```