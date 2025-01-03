## Order in the plugins list
First gamemode plugin written out in the plugins list will be the one gamemode that's going to happen by default when no other gamemodes occured.

Example:
```
rz_gamemode_firstzombie.amxx
rz_gamemode_swarm.amxx
rz_gamemode_chaos.amxx
```
In that case, `rz_gamemode_firstzombie.amxx` is going to be the default gamemode occuring when others didn't get chosen by a random number (1 in X , where X is gamemode's chance to happen, the value is set in gamemode's config file (amxmodx/configs/rezombieplague/gamemodes/).