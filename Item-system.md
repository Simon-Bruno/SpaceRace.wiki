# The item system
Items in our game are represented as physical objects (rigid bodies) without collision, of which you can only hold one at a time. They spawn on the floor and can be identified by their floating animation. These items can be picked up using the _interact_ keybind, after which the item will float above the player's head until dropped or used. Useble items can be used using the _use_ keybind, which allows for a definable function ```use``` to be called. This means we are able to assign unique, custom made actions to each item. Lastly the item system also has support for easily deleting items.

## Making items
New items are made by inheriting from a base Item template. The new item can then be assigned a new script containing additional code like the ```use``` function, whilst also inheriting all features from the parent Item node. This allows for consistency accross all shared features of the items.

We used the these features to make the following items:
### The key
The key is an item which by itself can only be held, but will automatically be used when near a keyhole, which allows certain doors to be opened. This is easily achieved by checking tapping into the item's properties, and checking if it's a key.

### The welder
The welder is functionally identical to the key; it will automatically be used when near a damaged wall, repairing the wall. This also allows for certain doors to open.

### Potions
Potions are consumables which apply (temporary) buffs to the player, and will disappear after usage. We implemented 3 types of potions:
* Health potions, of which one heals a portion of your health, and the other heals you to full health.
* A speed potion, which increases the player's horizontal movement speed for a set amount of time.
* A strength potion, which increases the player's attack damage for a set amount of time.

### The bomb
Since all items are rigid bodies, we can set physics parameters like gravity, friction and bounce, and also apply velocity. So when bombs are used, they will be 'ignited' and thrown according to the player's direction and velocity, bouncing around until the fuse runs out. At that point the bomb will explode and cause damage to all entities in the blast radius, which is visually marked red. But even after ignition, bombs can still be picked up and thrown, which allows for exicting counterplays to take place.
