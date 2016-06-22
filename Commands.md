The /platform command has many sub-commands.

## create (optional int/string)<type>
The create command creates a new island at a position in the world.
## invite [player]
The invite command has another player join your island.  They can't be on another island already.
## leave
The leave command has you leave the island you're on, go to spawn, and clears the inventory.  If you are the last person on the island, the island can't be claimed again.
## home
The home command teleports the player back to their home island, but has to be by default 500 blocks away.
## spawn
The spawn command teleports the player to spawn.
## reset (optional int/string)<type>
The reset command clears the island, the inventory, and starts brand new like the create command does.
## onechunk
The onechunk command creates a world border of one chunk size at spawn and resets spawn.  This command is disabled by default and has to be changed in the config.
