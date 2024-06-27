# Custom rooms

Space race has an easy to use custom room creation tool. Inside the GodotEditor a person can define a room by placing different objects in a gridmap. This gridmap is seperated in a static layer and a dynamic layer. The static layer contains all objects that do not move or have functionality. Like walls, floors and still boxes. The dynamic layer contains all functional blocks, enemies and entities. Over this layer a script is run. This scripts actually converts the enemies from static objects to actual ingame entities. Activation blocks like buttons and switches are matched with doors of the same color. This way a person can have many different buttons match to many different doors. 

## Functional blocks:
* Switch/button - a button that is pressed once to permanently activate a object
* pressure plate - a plate that only activates a object while it is pressed. It can also be activated by a box standing on top of it.
* terminal - a computer terminal that requires the completion of a small minigame to activate a object