## Core
* **evolve:Message( msg )** Simply prints _msg_ with "[EV] " before it.
* **evolve:Notify( ... )** Networked notifications, takes an unlimited number of arguments of strings and [Color](http://wiki.garrysmod.com/page/Color) tables.
* **evolve:Log( str )** Logs a _str_ to a _the log files_.
* **evolve:PlayerLogStr( ply )** formats player for logging purposes

## Utility
* **evolve:BoolToInt( bool )** returns int
* **evolve:KeyByValue( tbl, value, iterator )** returns k
* **evolve:FormatTime( t )** returns str
* **evolve:SendNetMessage( name, players )** convenience function for pushing the data on a networked variable as both client and server.

## Plugin
* **evolve:LoadPlugins()** loads the plugins, then calls to resolve dependencies
* **evolve:ResolvePluginDependencies( plugin )** resolves for a single plugin, employs FindPlugin and FindStagedPlugin. Returns bool for whether or not a dependency was found and the dependency.
* **evolve:ResolveDependencies()** bulk dependency resolution.
* **evolve:RegisterPlugin( plugin )** makes the plugin known to evolve.
* **evolve:FindStagedPlugin( name )** returns a staged plugin by name. What's a stage? Who knows.
* **evolve:FindPlugin( name )** returns a plugin by name.

## Player
* **evolve:IsNameMatch( ply, str )** Checks to see if the _str_ applies to identifying _ply_.
* **evolve:FindPlayer( name, def, nonum, noimmunity )** ???
* **evolve:CreatePlayerList( tbl, notall )** self descriptive, responds to "everyone"
* **evolve:LoadPlayerInfo()** bulk loads all player data from ev_playerinfo.txt
* **evolve:UniqueIDByProperty( property, value, exact )** a lookup by properties
* **evolve:GetProperty( uniqueid, id, defaultvalue )** get a property off someone, employs metatable injected function below
* **evolve:SetProperty( uniqueid, id, value )** set a property on someone, employs metatable injected function below
* **evolve:CommitProperties()** does some cleanup before saving player info
* **evolve:RankGroup( ply, rank )** gets group by player rank
* **evolve:Rank( ply )** assigns rank on server join, does some extra stuff
* **evolve:Time()** produces the server time for the client

## Rank Management
* **evolve:SaveRanks()** saves rank info to ev_userranks.txt
* **evolve:LoadRanks()** loads rank info from ev_userranks.txt
* **evolve:SyncRanks()** pushes all the ranks using TransferRanks(pl)
* **evolve:TransferPrivileges( ply )** pushes the privs for a player
* **evolve:TransferRank( ply, rank )** writes rank to a player
* **evolve:TransferRanks( ply )** sends all the rank info for each group

## Banning
* **evolve:Ban( uid, length, reason, adminuid )** ...
* **evolve:UnBan( uid, adminuid )** unbans a user as an admin

## Global data
* **evolve:SaveGlobalVars()** saves evolve.globalvars to "ev_globalvars.txt"
* **evolve:LoadGlobalVars()** loads ...
* **evolve:SetGlobalVar( name, value )** ...
* **evolve:GetGlobalVar( name, default )** ...

## Hooks
* PlayerSpawnedProp as EV_SpawnHook
* PlayerSpawnedSENT as EV_SpawnHook
* PlayerSpawnedNPC as EV_SpawnHook
* PlayerSpawnedVehicle as EV_SpawnHook
* PlayerSpawnedEffect as EV_SpawnHook
* PlayerSpawnedRagdoll as EV_SpawnHook
* PlayerSpawn as EV_RankHook
* InitPostEntity as EV_LogInit
* PlayerDisconnected as EV_LogDisconnect
* PlayerInitialSpawn as EV_LogSpawn
* PlayerConnect as EV_LogConnect
* PlayerDeath as EV_LogDeath
* PlayerSay as EV_PlayerChat

## Concommands
* ev_renamerank
* ev_setrank -- hefty item access done here
* ev_setrankp -- ???
* ev_removerank ...
* ev_createrank ...

## Player Metatable Injected Functions
* **Player:EV_IsRespected()** ...
* **Player:EV_IsAdmin()** ...
* **Player:EV_IsSuperAdmin()** ...
* **Player:EV_IsOwner()** ...
* **Player:EV_IsRank()** ...
* **Player:EV_SetRank( rank )** ...
* **Player:EV_GetRank()** ...
* **Player:EV_IsUserGroup( group )** ...
* **Player:GetProperty( id, defaultvalue )** get values out of the player
* **Player:SetProperty( id, value )** put values inside the player
* **Player:EV_HasPrivilege( priv )** checks if player can do a thing.
* **Player:EV_BetterThan( ply )** ...
* **Player:EV_BetterThanOrEqual( ply )** ...

## Entity
* **Entity:EV_GetOwner()** for checking whose baby this is
* **Entity:EV_BetterThan( ply )** stubbed functionality for player to inherit from, defined twice
* **Entity:EV_BetterThanOrEqual( ply )** stubbed functionality for player to inherit from
* **Entity:EV_HasPrivilege( priv )** stubbed functionality?
* **Player:EV_HasPrivilege( priv )** checks if player can do a thing.

## Misc
* Overrides hook.Call?
* Overrides Player:AddCount
* Overrides cleanup.Add