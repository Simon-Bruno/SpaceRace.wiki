# Classes
There are 2 different classes in the game. Classes exists as their own node. Each player has a node named: "Class". A class node contains several variables:

`
var ability1_cooldown : int = 20
var ability2_cooldown : int = 40

var ability1_title : String = "Strength buff"
var ability2_title : String = "Upgrade weapon"

`

and 2 functions:

`
func ability1():

func ability2():
`

This way if a player wants to use the first ability of its class, it does not need to know what class it has. 


# Damage
Each node that can be damaged has a take_damage function. Each of these functions takes an id to be damaged. A source of which the damage came from and a damage amount. This way the different nodes participating in combat dont need to know anything about eachother. So a damaged player doesnt need to know what type of node the damaging node is.

# Enemies

Enemies have their own detection areas. Whenever a player body enters this array the player node gets appended to an array: 'nodes_in_area' 
the enemy will follow the closest player in its area by running the function:

`
func find_closest_player_in_range(nodes_array: Array):
	var min_distance = INF

	for node in nodes_in_area:
		var distance = (self.global_transform.origin - node.global_transform.origin).length()
		if distance < min_distance:
			min_distance = distance
			closest_target_node = node
`