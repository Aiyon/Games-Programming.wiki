# Dev Diary

### 02/02/2015

- Looked at language and IDEs, settled on C# and probably Monogame
- Continued trying to come up with ideas.

### 09/02/2015

- Settled on concept: Dungeon Crawler / alternatively clone Intrusion 2 (edit: this may have been a joke).
- Started looking into procedural generation
 - http://www-cs-students.stanford.edu/~amitp/gameprog.html

* Core Features to implement:
 * movement - navigating the dungeon
 * collision detection / physics (acceleration) - not pinging through the walls
 * Artificial Intelligence (AI) - NPC pathfinding
 * Anti-spam?

___

### 16/2/15 - 23/2/15
  - Created functions to generate the rooms and corridors of the dungeon

![](http://i.imgur.com/eHKSXzX.png)
![Yes, I know the corner's wonky](http://i.imgur.com/GK5qi6u.png)

---

Questions raised:

- How do I generate the map? Rooms connected by corridors, or a corridor with rooms along it.
- How do I get the corridors to map their shape & rotation properly?
- How Can Mirrors Be Real If Our Eyes Aren't Real?

EDIT: Generation method scrapped due to efficiency issues caused by over-complicating layouts.

---

### 23/2 - 09/03

Improved room generation algorithm, created semi-random series of rooms that do not overlap.

---

### 09/03 - 16/03

- Added player

- Finalised RoomGen v1:
 - Splits map into 3x2 blocks, puts one room in each block (following certain rules for sizing)
 - Connects adjacent blocks with corridors
 - Spawns player in top left room

- Switched from drawing each room/corridor after generating to drawing based on tile values of overall map.

- Enabled player movement
 - Collisions confirmed to work

- For 23/03:
 - Create player sprite
 - Add an "exit" that enables player to exit level

---

### 16/03 - 23/03

- Did not create player sprite. Found public domain assets that are suitable.
- Added exit tile
 - Placed in a random non-spawn room.
- Generates new map when player reaches exit
 - Sets new spawn

- for 30/03:
 - Start implementing enemies
 - Start implementing score system