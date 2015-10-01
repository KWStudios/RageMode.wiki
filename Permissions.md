# RageMode Permissions

## ragemode.rm.*
Allows a player to use standard functions as [[/rm join {name}|Commands#rm-join-name]] or [[/rm leave {name}|Commands#rm-leave]].
This permission is a default permission, if you don't want a group to have these functions, you must explicitly remove them from a group. For example with PermissionsEx it would look like that:

```YAML
groups:
  Member:
    permissions:
    - -ragemode.rm.list
    - -ragemode.rm.stats
    - ragemode.rm.*
```

In this example, all Members have the Permission to use all basic RageMode commands except [[/rm list|Commands#rm-list]] and [[/rm stats {player}|Commands#rm-stats-player]].

***Default:*** true

### Children

**ragemode.rm.join**  
Allows a player to join RageMode games with the command [[/rm join {name}|Commands#rm-join-name]].

**ragemode.rm.leave**  
Allows a player to leave a game with the command [[/rm leave|Commands#rm-leave]].

**ragemode.rm.list**  
Allows a player to use the command [[/rm list|Commands#rm-list]] which lists all available RageMode games.

**ragemode.rm.stats**  
Allows a player to use the command [[/rm stats {player}|Commands#rm-stats-player]] which lists the stats for the given player.

***

## ragemode.admin.*
Allows a player to use game-setup functions. This Permission should just be given to people you trust.
In the example below you can see how PermissionsEx would give the group `Mod` the ability to use all game-setup commands except [[/rm remove {name}|Commands#rm-remove-name]]

```YAML
groups:
  Mod:
    permissions:
    - -ragemode.admin.remove
    - ragemode.admin.*
```

***Default:*** op

### Children

**ragemode.admin.add**  
Allows a player to use the command [[/rm add {name} {maxplayers}|Commands#rm-add-name-maxplayers]].

**ragemode.admin.lobby**  
Allows a player to use the command [[/rm lobby {name}|Commands#rm-lobby-name]] which sets the lobby for the given RageMode game to the Player's current position.

**ragemode.admin.addspawn**  
Allows a player to use the command [[/rm addspawn {name}|Commands#rm-addpsawn-name]].

**ragemode.admin.remove**  
Allows a player to use the command [[/rm remove {name}|Commands#rm-remove-name]].

**ragemode.admin.reload**  
Allows a player to use the command [[/rm reload|Commands#rm-reload]] which stops all running games and reloads the config.yml from disk.

**ragemode.admin.stop**  
Allows a player to use the command [[/rm stop {name}|Commands#rm-stop-name]] which stops the given RageMode game. The stats for this stopped game won't be saved.

**ragemode.admin.lobbydelay**  
Allows a player to use the command [[/rm lobbydelay {name} {seconds}|Commands#rm-lobbydelay-name-seconds]].

**ragemode.admin.gametime**  
Allows a player to use the command [[/rm gametime {name} {minutes}|Commands#rm-gametime-name-minutes]].

**ragemode.admin.globalmessages**  
Allows a player to use the command [[/rm globalmessages {name} {true,false}|Commands#rm-globalmessages-name-truefalse]].

**ragemode.admin.global**  
Allows a player to use the command [[/rm global {...} {...}|Commands#rm-global-lobbydelaygametimeglobalmessages-secondsminutestruefalse]].

**ragemode.admin.bossbar**  
Allows a player to use the command [[/rm bossbar {true,false}|Commands#rm-bossbar-truefalse]].

**ragemode.admin.actionbar**  
Allows a player to use the command [[/rm actionbar {true,false}|Commands#rm-actionbar-truefalse]].

**ragemode.admin.holo**  
Allows a player to use the command [[/rm holo {add,remove}|Commands#rm-holo-addremove]].

**ragemode.admin.locale**  
Allows a player to use the command [[/rm locale {code}|Commands#rm-locale-code]].

**ragemode.admin.signs**  
Allows a player to use place Join signs.

***

## ragemode.admin.cmd
Gives access to all commands inside a RageMode game (Also the ones, which are not defined to work inside a RageMode game).

***Default:*** false

***

## ragemode.vip
Gives access to all VIP functions. Currently a player who has this permission can join a full RageMode game. A non VIP player will be kicked out to make room for him.

***Default:*** op

***