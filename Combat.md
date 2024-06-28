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

## Scientist
The scientist is the first class that was added to the game. Its small ability heals it self. Adding 50 health to the player. 
The big ability slows the enemy team down. Allowing your own team to get ahead.

## Soldier
The soldier is the second class that was added to the game. Its small ability gives the player a strength boost. The strength allows the player to do more damage with its fist attacks. The big ability gives the player a pistol weapon. This weapon allows the player to attack both enemies and players on the enemy team while at a safe distance.

# Damage
Each node that can be damaged has a take_damage function. Each of these functions takes an id to be damaged. A source of which the damage came from and a damage amount. This way the different nodes participating in combat dont need to know anything about eachother. So a damaged player doesnt need to know what type of node the damaging node is.

# Weapons
There are currently two weapons in the game. The fists and a pistol. The way weapons are integrated in our scene structure, allows a user to simply swap out a weapon node. All that the player node needs to do is call the function 'attack()' in the weapon node. This way the player node doesnt need to know what weapon it has. Making for more modulair and user friendly code.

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