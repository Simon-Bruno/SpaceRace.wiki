# The item system
Items in our game are represented as physical objects without collision, of which you can only hold one at a time. They spawn on the floor and can be picked up using the 'interact' keybind. When picked up, the item will float above the player's head until dropped or used. Useble items can be used using the 'use' keybind, which allows for any function to called. This means we are able to assign unique actions to each item. Lastly the item system also has support for easily deleting items.

## Items we made
We used the item sytem to make the following items:
### Keys
Keys are items which by themselves can only be held, but they will automatically be used when near a keyhole. These keyholes will in turn open a door.

### Potions
Potions are consumables which apply (temporary) buffs to the player, and will disappear after usage. We implemented 3 types of potions:
* Health potions, of which one heals a portion of your health, and the other heals you to full health.
* A speed potion, which increases the player's horizontal movement speed for a set amount of time.
* A strength potion, which increases the player's attack damage for a set amount of time.

### Bombs
When used, bombs will be ignited and thrown according to the player's direction and veloctiy, and will explode after a set delay. The explosion will cause damage to all entities in the blast radius, which is visually marked red. After ignition, bombs can still be picked up and thrown which allows for counterplays to take place.
