# DUNGEON GAME

### Concept
2 teams (2v2) race to take over a spaceship, fighting against aliens/monkeys.

### Game Features
- 3D environment
- Generative map
- Potentially overlapping rooms

---

### Team Allocation

**Generative Algorithm Team:**
- Bas
- Raven
- Sytze
- Wessel

**Networking Multiplayer Team:**
- Simon
- Lucas
- Millou
- Michael
- Ertugrul

**Player Movement Team:**
- Owen
- Tessa
- Yifan

**Responsibilities:**
- **SCRUM MASTER:** Lucas
- **GIT MASTER:** Simon

---

### Preparation for Tomorrow

**Tech Stack:**
- Github
- GoDot (Golang Python-like)
- Blender & Magica Voxel
- Heroku (optional for server)
- Suno
- jsfxr

[Sound Effects](https://sfxr.me/)

**Leads:**
- Bas (generative)
- Lucas (networking)
- Tessa (player movement)

**Minimal Viable Product:**
- A 3D game where 2 teams race through a spaceship to reach an objective (e.g., control room).
- Players can move.
- Working multiplayer mode.
- Generative map.

**First Week Objectives:**
- NTHs (Nice to haves): TBD

---

### Game Design Ideas

#### Non-team Assignments

- **Classical Maze**
  - Objectives must be achieved.
  - Entire maze visible.
  - Limited vision with flashlight (vision cone, reusable window mechanic?).
  - Fixed radius.
  - Maze of trapdoors with one true path.

- **Laser Room**
  - Avoid laser beams (with windows to the other team and the ability to fire into the other room).
  - Possibly diagonal.

- **Sliding Puzzle**
  - Similar to mobile games (unblock) where blocks/cars are moved.
  - Various versions to appear random (or truly random if solvable).

- **Pressure Plate**
  - Push blocks onto multiple pressure plates to open the door.

- **Ice Maze**
  - Ice maze where the player must avoid sliding off the path.
  - Another puzzle type where ice obstructs progress.
  - Simple implementation with player acceleration and deceleration.

- **Final Boss Battle**
  - End boss mob.

- **Hordes/Waves (mini boss battle)**
  - Room with a horde/waves of mobs; clear all to proceed.

- **Mimic Chest Room**
  - Various buttons; some spawn mobs, one opens the door.
  - Possibly use chests and mimics instead of buttons/levers.
  - Some chests contain coins/powerups/items to hinder the other team.

- **Repair the Ship**
  - Fix something to proceed.
  - Seal air leaks before advancing.
  - Various objects needed for repair scattered around.
  - Limited air supply.
  - Consider vacuum mechanics.

- **Connect the Wires**
  - Connect wires (e.g., green to green) via buttons around the room.
  - Can expand to team tasks (e.g., simultaneous button presses).

- **Lever Combination Game**
  - Set levers in a specific order to unlock the door.
  - Include a hint depending on lever count (3 is manageable, more is challenging).

- **Hidden Pressure Maze**
  - Room with various pressure plates, each triggering different outcomes.
  - Mobs spawn.
  - Damage to enemies.
  - Only one safe path.

- **Lasers on Timers**
  - Lasers activate/deactivate at random intervals.
  - Navigate through to reach the finish.

- **Climbing Over a Wall**
  - Jump on each other to climb over walls.
  - Similar to Pico Park.

- **Trivia with Buttons**
  - Answer trivia questions using buttons.
  - Wrong answers result in death and respawn delay.

#### Team Assignments

- **Floor Color Game**
  - Floor divided into colors; follow instructions to stand on the correct color within time limits.
  - Extra difficulty by assigning different colors to team members.

- **Guidance Puzzle**
  - One player sees the map, the other navigates blindly.
  - Teleportation might be required.
  - Invisible maze guided by teammate with a map.

- **Player-Dependent Puzzle**
  - Certain objects can only be moved by specific players (e.g., green block moved by green player).
  - Teamwork to open doors (e.g., one player moves a block for another to press a button).

- **Wipe Out**
  - Object spins; jump over it.
  - Survive several rounds to proceed.

#### General Concepts

- **Portals**
  - No full concept yet. Could be specific to certain team members.

- **Team Assignments**
  - Two pressure plates on each side of the door; cooperation required.
  - Various color pressure plates/buttons in sequence to open doors (hint on the wall).

- **Interacting Objects**
  - Objects interact with the environment.
  - Bomb defusal (potential task).
  - Shooting challenges (like Angry Birds).

#### Mobs and Challenges

- **Mobs with Tasks**
  - Mobs requiring players to complete tasks in the room's center.

- **Mob Types**
  - Mobs that stun players, temporarily immobilizing them. Similar to Minecraft creepers, disappearing after attack.

#### Game Modes

- **Respawn Point**
  - Respawn at the game start instead of the room start.

---

### Layout

```
_________________________________________________________________________
|                ____|           |____________
|                |        ______________        |
|________|____|______________|_____________________________________________
|                ____|           |____________
|                |        ______________        |
|________|____|______________|_____________________________________________
```

