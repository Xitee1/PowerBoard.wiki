You can use conditions to have multiple scoreboards or to disable scoreboards if the conditions do match.
If the multiple tablists update is coming some day, it will also be used there.

# All possible conditions
```
- world:<world>[*]
- permission:<permission>
- gamemode:<survival/creative/adventure/spectator>
```

# Examples
Match, if a player is in creative mode OR has a permission:
```
- 'gamemode:creative'
- 'permission:some.permission'
```
<br>

Match, if a player is in creative mode OR surival mode AND has a permission:
```
- 'gamemode:creative AND permission:some.permission'
- 'gamemode.survival AND permission:some.permission'
```
<br>

The same as above, but only in the nether:
```
- 'gamemode:creative AND permission:some.permission AND world:world_nether'
- 'gamemode.survival AND permission:some.permission AND world:world_nether'
```
<br>

Match if the map name begins with 'bw_map_*':
```
- 'world:bw_map_*'
```

Now you should understand how it works. If you want OR, add a new line. If you want AND, write ' AND ', followed by the condition.