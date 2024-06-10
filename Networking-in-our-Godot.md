# Multiplayer Spawners and Synchronizers in Godot

This section focuses on how to use multiplayer spawners and synchronizers in Godot to manage networked objects efficiently. These concepts are crucial for ensuring that objects are correctly instantiated and synchronized across all clients in a multiplayer game.

## Table of Contents

1. [Multiplayer Spawners](#multiplayer-spawners)
2. [Object Synchronization](#object-synchronization)
3. [Example Implementation](#example-implementation)
4. [Debugging and Troubleshooting](#debugging-and-troubleshooting)

## Multiplayer Spawners

### Introduction

Multiplayer spawners are responsible for creating instances of objects on the server and ensuring that these instances are replicated across all connected clients. This ensures that all players have a consistent view of the game world.

### Server-Side Spawner

On the server side, you need to create instances of objects and broadcast their creation to all clients.

#### Example Server Spawner Script
****First attach the multiplayerspawner somewhere in your script****

![image](https://github.com/Simon-Bruno/PSE2024/assets/117157865/cbb386e1-0812-48b1-b74d-2db664f410c9)

****Make sure the path on the spawner is set to the same place the objects in your script will be spawned****
![image](https://github.com/Simon-Bruno/PSE2024/assets/117157865/4e64ae5e-4ab9-45f7-ae2b-73418af0d5c0)

****Add the scenes you want to spawn to the auto spawn list****

Next write some code to load the scene and add it directly as a child of the parent node you chose in the spawner.

```gdscript
extends Node

func _ready():
    if multiplayer.is_server(): # Needed to make sure only the server spawns the object
        # Create the networked object when the game starts
        var obj = preload("res://scenes/world.tscn").instantiate()
        add_child(obj, true) # True because we want every item to have a unique name
```
