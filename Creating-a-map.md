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
execute as @a in 4jbattle:templatemap run function 4jbattle:templatemap/join/nextround

##Disable chest timer
function 4jbattle:game/chests/clear

##Load timer
function 4jbattle:game/timer/start/start
```

Replace `templatemap` with your map folder name

Please go to `~/setup/freeze/random/load.mcfunction`

Replace `templatemap` with your map folder name

Replace `1` with your map id

Replace `x y z` with the coordinates to the center of your map
```mcfunction
#Template Map
execute if score #Store 4j.map matches 1 in 4jbattle:templatemap run tp @s x y z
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
execute if score #Store 4j.map matches 1 in 4jbattle:templatemap run function 4jbattle:templatemap/setup/freeze/surround
```

Please go to `~/setup/teleport/surround.mcfunction`

Replace `templatemap` with your map folder name

Replace `1` with your map id
```mcfunction
##Template Map
execute if score #Store 4j.map matches 1 in 4jbattle:templatemap run function 4jbattle:templatemap/setup/teleport/surround
```

Please go to `~/mapreset.mcfunction`

Replace `templatemap` with your map folder name

Replace `id` with your map id

```mcfunction
#Template Map
execute if score #Store 4j.map matches id run function 4jbattle:templatemap/setup/reset
```

Its now time to edit mapdecider

go to `4jbattle/functions/mapdecider`

Please go to `~/check.mcfunction`

Replace `templatemap` with your map folder name

Replace `id` with your map id

For large only map types
```mcfunction
#Template Map
execute if score #templatemap 4j.enablemap matches 1 if score #Store 4j.map matches id run function 4jbattle:mapdecider/templatemap/load
```

For Small/Large
```mcfunction
#Template Map
execute if score #Store 4j.maptype matches 2 if score #templatemap 4j.enablemap matches 1 if score #Store 4j.map matches id run function 4jbattle:mapdecider/templatemap/load
```

Go to `~/run.mcfunction`

Replace `templatemap` with your map folder name

Replace `id` with your map id

For large only map types
```mcfunction
#Templatemap
execute if score #templatemap 4j.enablemap matches 1 if score §aTemplateMap 4j.mapvote = #highestScore 4j.mapvote run scoreboard players set #Store 4j.map id
```

For Small/Large map types
```mcfunction
#Templatemap
execute if score #Store 4j.maptype matches 2 if score #templatemap 4j.enablemap matches 1 if score §aTemplateMap 4j.mapvote = #highestScore 4j.mapvote run scoreboard players set #Store 4j.map id
```

Create a new folder and name it the same as your map folder name

Inside this folder, create a file named `load.mcfunction`

If your map has a small version, create a second file named `loadsmall.mcfunction`

Replace `templatemap` with your map folder name
```mcfunction
##Set gamestatus
scoreboard players set #Store 4j.gamestatus 2

##Reset players
function 4jbattle:game/playerreset

##Load players into the map
execute as @a in 4jbattle:templatemap run function 4jbattle:templatemap/join/player

##Load timer
function 4jbattle:game/timer/start/start
```

Enter the `vote` folder.

Go to `~/check.mcfunction`

Replace `templatemap` with your map folder name

Replace `id` with your map id
```mcfunction
##add 1 to TemplateMap's vote count if voted for
#If user has voted for this map
execute if score #templatemap 4j.enablemap matches 1 as @a[scores={4j.playermapvote=id},tag=votetemplatemap] run function 4jbattle:mapdecider/vote/error
#If user hasnt voted for this map yet
execute if score #templatemap 4j.enablemap matches 1 as @a[scores={4j.playermapvote=id}] run function 4jbattle:mapdecider/vote/add/templatemap
```

go to `~/load.mcfunction`

Replace `templatemap` with your map folder name
```mcfunction
#Template Map
execute if score #templatemap 4j.enablemap matches 1 run scoreboard players set §aTemplateMap 4j.mapvote 0
```

go to `~/rmoldvote.mcfunction`

Replace `templatemap` with your map folder name
```mcfunction
##Remove TemplateMap map vote
execute if entity @s[tag=votetemplatemap] run scoreboard players remove §aTemplateMap 4j.mapvote 1
```

go to `~/tagreset.mcfunction`

Replace `templatemap` with your map folder name
```mcfunction
##Template Map
tag @s remove votetemplatemap
```

Go to the `add` folder

Create a new file and name it `templatemap.mcfunction` (Replace `templatemap` with your map folder name)

Replace `templatemap` with your map folder name
```mcfunction
##Add vote
scoreboard players add §aTemplateMap 4j.mapvote 1

##Remove previous vote if it exists
function 4jbattle:mapdecider/vote/rmoldvote

##Remove previous vote tags
function 4jbattle:mapdecider/vote/tagreset

##Mark as voted
tag @s add votetemplatemap
```

Please move back to the `functions` directory

Enter the `menu/load/host` directory

Go to `~/mapgui.mcfunction`

Replace `templatemap` with your map folder name

the values for the trigger commands is dependent on how many maps are installed, you must use a number that is not being used by any other maps.
```mcfunction
##TemplateMap
#Enabled
execute if score #templatemap 4j.enablemap matches 1 run tellraw @s ["",{"text":"[","color":"blue","clickEvent":{"action":"run_command","value":"/trigger 4j.gamecfg set 17"}},{"text":"✔","color":"green","clickEvent":{"action":"run_command","value":"/trigger 4j.gamecfg set 17"}},{"text":"] Template Map","color":"blue","clickEvent":{"action":"run_command","value":"/trigger 4j.gamecfg set 17"}}]
#Disabled
execute if score #templatemap 4j.enablemap matches 0 run tellraw @s ["",{"text":"[","color":"blue","clickEvent":{"action":"run_command","value":"/trigger 4j.gamecfg set 18"}},{"text":"❌","color":"red","clickEvent":{"action":"run_command","value":"/trigger 4j.gamecfg set 18"}},{"text":"] Template Map","color":"blue","clickEvent":{"action":"run_command","value":"/trigger 4j.gamecfg set 18"}}]
```

go to `~/defaults.mcfunction`

Replace `templatemap` with your map folder name
```mcfunction
#Template Map
scoreboard players set #templatemap 4j.enablemap 1
```

Within `~/defaults.mcfunction`, make sure to increase the `mapcount` score to match the number of maps installed

Enter the `map` folder

Create a new folder and name it the same as your map folder name

Within it, create two files

Replace `templatemap` with your map folder name

`enable.mcfunction`
```mcfunction
##Enable map
scoreboard players set #templatemap 4j.enablemap 1

##Increase mapcount
scoreboard players add #Store 4j.mapcount 1

##Open menu
function 4jbattle:menu/load/host/mapgui
```

`disable.mcfunction`
```mcfunction
##Disable map
scoreboard players set #templatemap 4j.enablemap 0

##Decrease mapcount
scoreboard players remove #Store 4j.mapcount 1

##Open menu
function 4jbattle:menu/load/host/mapgui
```

With this, you are *finally* done with the code side of things, you will now need to enter builder mode in LEB

To access Builder Mode, you must be opped on the server, you can do with with `/op` in the server console

Once you are an operator, type `/function 4jbattle:build/start`

It will open a menu to allow you to edit existing maps, to add your own you must manually find a place for them.