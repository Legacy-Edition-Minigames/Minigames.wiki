This guide assumes you have already placed the map inside of the world file, if you have not done that, go do that now.

Open the 4jbattle datapack in your text editor, and copy the template map and rename it to your map name

Once you have done that, go to the following files within your new folder and replace all text mentioning `templatemap` with the name of the map folder

Required for functionality: 
* `~/setup/freeze/check.mcfunction`
* `~/setup/freeze/stop.mcfunction`
* `~/setup/freeze/surround.mcfunction`
* `~/setup/teleport/check.mcfunction`

Optional for debug mode: 
* `~/join/player.mcfunction`
* `~/join/respawn.mcfunction`
* `~/setup/teleport/surround.mcfunction`

Once that is complete, it is time to put the coordinates in for spawning

For Surround TP:
* `~/setup/freeze/surround.mcfunction`
* `~/setup/teleport/surround.mcfunction`

Random TP will be handled later.

Now we can proceed to the game folder.

go to `4jbattle/functions/game`

From here, go to `~/nextround/check.mcfunction`

Replace `templatemap` with your map folder name

Replace `1` with your map id
```mcfunction
##Load templatemap
execute if score #Store 4j.map matches 1 run function 4jbattle:game/nextround/templatemap
```

Create a new file called `templatemap.mcfunction` in the `nextround` folder, replace `templatemap` with your map folder name

Inside of this new file, copy this into it
```mcfunction
##Reset players
function 4jbattle:game/playerreset

##Load players into the map
execute as @a run function 4jbattle:templatemap/join/nextround

##Disable chest timer
function 4jbattle:game/chests/clear

##Load timer
function 4jbattle:game/timer/start/start
```

Replace `templatemap` with your map folder name

Please go to `~/respawn/mapcheck.mcfunction`

Replace `templatemap` with your map folder name

Replace `1` with your map id
```mcfunction
##Respawn in Template Map if it is the selected map
execute if score #Store 4j.map matches 1 run function 4jbattle:templatemap/join/respawn
```

Please go to `~/setup/freeze/random/load.mcfunction`

Replace `templatemap` with your map folder name

Replace `1` with your map id

Replace `x y z` with the coordinates to the center of your map
```mcfunction
#Template Map
execute if score #Store 4j.map matches 1 run tp @s x y z
```

Please go to `~/setup/freeze/stop.mcfunction`

Replace `templatemap` with your map folder name

Replace `1` with your map id
```mcfunction
#Template Map
execute if score #Store 4j.map matches 1 run schedule clear 4jbattle:templatemap/setup/freeze/surround
```

Please go to `~/setup/freeze/surround.mcfunction`

Replace `templatemap` with your map folder name

Replace `1` with your map id
```mcfunction
##Template Map
execute if score #Store 4j.map matches 1 run function 4jbattle:templatemap/setup/freeze/surround
```

Please go to `~/setup/teleport/surround.mcfunction`

Replace `templatemap` with your map folder name

Replace `1` with your map id
```mcfunction
##Template Map
execute if score #Store 4j.map matches 1 run function 4jbattle:templatemap/setup/teleport/surround
```

Its now time to edit mapdecider

go to `4jbattle/functions/mapdecider`

Please go to `~/check.mcfunction`

Replace `templatemap` with your map folder name

Replace `1` with your map id
```mcfunction
#Template Map
execute if score #templatemap 4j.enablemap matches 1 if score #Store 4j.map matches 1 run function 4jbattle:mapdecider/templatemap/load
```

Create a new folder and name it the same as your map folder name

Inside this folder, create a file named `load.mcfunction`

Replace `templatemap` with your map folder name
```mcfunction
##Set gamestatus
scoreboard players set #Store 4j.gamestatus 2

#Reset players
function 4jbattle:game/playerreset

##Load players into the map
execute as @a run function 4jbattle:templatemap/join/player

##Load timer
function 4jbattle:game/timer/start/start
```

