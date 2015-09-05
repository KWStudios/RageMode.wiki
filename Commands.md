# RageMode commands

This is the list of all possible RageMode commands and the needed parameters. All commands can start either with /rm or with /ragemode
***

## Index
* [[/rm add|Commands#rm-add-name-maxplayers]]
* [[/rm lobby|Commands#rm-lobby-name]]
* [[/rm addspawn|Commands#rm-addspawn-name]]
* [[/rm remove|Commands#rm-remove-name]]
* [[/rm stop|Commands#rm-stop-name]]
* [[/rm reload|Commands#rm-reload]]
* [[/rm join|Commands#rm-join-name]]
* [[/rm leave|Commands#rm-leave]]
* [[/rm list|Commands#rm-list]]

***

## /rm add {name} {maxplayers}
With this command you can create a new RageMode game.

***Permission:*** ragemode.admin.add

### Arguments
**name:** This is the name of the RageMode game which will be created. It should be something like *RageMode_1*, but you can name it as you wish.  
**maxplayers:** This is the number of maximum players to join the future RageMode game. For example if you type 16, the maximum number of players in this RageMode game will be 16.

***

## /rm lobby {name}
This command sets the lobby for the given RageMode game to the players current position. The RageMode game must be created, before trying to perform this command.

***Permission:*** ragemode.admin.lobby

### Arguments
**name:** This is the name of the RageMode game which should be created before trying to perform this command. Usually this is something like *RageMode_1*.

***

## /rm addspawn {name}
This command adds one spawn for the given RageMode game to the players current position. The RageMode game must have at least as much spawns as the maximum number of players for this game.

***Permission:*** ragemode.admin.addspawn

### Arguments
**name:** This is the name of the RageMode game which should be created before trying to perform this command. Usually this is something like *RageMode_1*.

***

## /rm remove {name}
This command removes the given RageMode game and all its configuration. Removed games are not playable any more and not restorable.

***Permission:*** ragemode.admin.remove

### Arguments
**name:** This is the name of the RageMode game which should be created before trying to perform this command. Usually this is something like *RageMode_1*.

***

## /rm stop {name}
This command stops the given RageMode game, teleports all players to their last known position and restores their inventories. If the given RageMode game is not created yet or not running, whis command won't do anything.  
*Note:* The stats for irregular stopped games neither be saved in your database nor in the stats.yml file.

***Permission:*** ragemode.admin.stop

### Arguments
**name:** This is the name of the RageMode game which should be created before trying to perform this command. Usually this is something like *RageMode_1*.

***

## /rm reload
This command reloads the config.yml file from disk. You can use this command if you have changed something in the config file and don't want to restart your server.

***Permission:*** ragemode.admin.reload

### Arguments
*No arguments*

***

## /rm join {name}
With this command you can join a RageMode game which was fully set up (Game created, Lobby set, at least as much spawns added as the maximum number of players for this game).  
If you haven't set up the RageMode game, this command won't do anything.

***Permission:*** ragemode.rm.join

### Arguments
**name:** This is the name of the RageMode game which you want to join. It should be created before trying to perform this command. Usually this is something like *RageMode_1*.

***

## /rm leave
With this command you can leave your current RageMode game. If you are not in a RageMode game, this command won't do anything.

***Permission:*** ragemode.rm.leave

### Arguments
*No arguments*

***

## /rm list
This command lists all created RageMode games and their current state. The state *idle* means that you can join this game, the state *running* means you must wait until this round ends before you can join it.

***Permission:*** ragemode.rm.list

### Arguments
*No arguments*

***