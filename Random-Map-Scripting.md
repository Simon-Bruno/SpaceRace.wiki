The main component of the game is the randomly generated maps. These maps can be created in a file with the extension '.rms'. If the file does not have this extension, it will not be identified as Random Map Script. If the file is not identified, the game will not choose the file as Random Map Script to base a room off of.

# Wall Generation
The Random Map Scripting (RMS) engine will first place all the wall in the room. Since this might result in rooms where the wall completely block the exit of the room. The algorithm will first trace a path from the start to the finish of the room. This assures that there will always be a path for the players to follow from the start to the end of the room. The walls objects that are given by the parser will be sorted on length. This means that the longer walls which are harder to spawn, will be first created. This creates the largest possibility for all the walls inside the script to be spawned in the room. The part of the file that is responsible for creating walls should be started by <WALL_SETUP>.

The part of the script that spawns walls should follow the following structure.
```
<WALL_SETUP>
create_wall {
    set_min_distance x
    set_max_distance y
    length z
    length_variation w
}

create_wall {...}
```

# Object Generation
Once all the walls are placed, the engine will try to place the objects. This part should be started with the following header: <OBJECTS_GENERATION>. These objects can be different elements, but they will follow the same basic placement rules. The items in the following list can be spawned:
* Keys (ITEM)
* Boxes (BOX)
* Buttons (BUTTON)
* Lasers (LASER)
* Hindering lasers (ENEMY_LASER)
* Buff potions (BUFF)

The keys, called ITEM, and boxes will only use the arguments of minimal and maximum distance. If a button is spawned in the script, this will link to the door. The lasers might have an argument of 'set_length', but this is ignored. All of the buttons and lasers will be spawned on the edges of the room. The hindering lasers, called ENEMY_LASER in the script, will expect more arguments. It will expect a 'set_activation' argument and minimum and maximum distances for spawning the buttons to activate the laser. The buff potions use the same basic arguments of minimum and maximum distance, but can receive an argument call buff_type which will set the buff type to a specific type. If the buff_type is not specified, the type of buff is decided randomly. If a type is given which the parser does not understand, it will print an warning message and will not include it in the map.

The expected standard structure:
```
<OBJECTS_GENERATION>
create_object ITEM
{
    set_min_distance x
    set_max_distance y
}

create_object BOX
{
    set_min_distance x
    set_max_distance y
}

create_object BUTTON
{
    set_min_distance x
    set_max_distance y
}

create_object LASER
{
    set_min_distance x
    set_max_distance y
}

create_object ENEMY_LASER
{
    set_min_distance x
    set_max_distance y
    set_activation z
    set_button_min a
    set_button_max b
}

create_object BUFF
{
    set_min_distance x
    set_max_distance y
    buff_type bomb/hp/speed/strength (optional)
}
```

# Enemy generation
The enemies are generated as last. The enemy generation will only spawn melee enemies. There are three basic arguments for enemy generation. The minimal and maximum distance which are needed for everything, but also the argument 'set_group_size' is needed for generation. This will assure that as many enemies are added as specified in the file. There are some optional arguments, 'set_loose_grouping' will place the enemies randomly inside a default radius of 2 around the midpoint that is decided on by the minimal and maximum distance. This radius can be changed by the argument 'radius'. The part of the file that spawns enemies should begin with the header <ENEMY_GENERATION>.

Standard structure:
```
<ENEMY_GENERATION>
create_mob MELEE
{
    set_min_distance x
    set_max_distance y
    set_group_size z
    set_loose_grouping (optional)
    radius r
}

create_mob MELEE
{ ... }
```