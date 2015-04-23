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
 - Start implementing stats/combat

---

### 23/03 - 31/03

Since it's Easter and I have more free time, I decided to write this post out in full, rather than bullet points.

The first thing I worked on was adding enemies. Originally, I planned to have them represented purely through the tile map, using various values to represent the different enemy types. 

The main reason I didn't continue with this idea was because I found myself creating a new class to handle all the functions anyway, so it made sense to have a separate class, and read them in as objects.

Generating their positions turned out to be amusingly convoluted. The instantiation function is called through the room they spawn from, which is in turn part of the map generation class. Then I had to return the list of enemies from the map generation to the main game class so I can have the player interact with them. If I get time after I've implemented all the feature I intend to, I'll go back and maybe try and tidy this up a little.

Once I'd got enemies added, I added a basic chase function, that simply uses a less-than/more-than check with the x and y axis. I may replace this with A* pathfinding, but from my experience with the style of roguelike I'm trying to emulate, making the enemies _too_ smart is actually likely to be an issue rather than an improvement. If I don't replace the chase function, I will still most likely add different behaviours to enemies, such as supports that try to hide behind other creatures and attack from range.

Combat started out incredibly basic. The player had 3 lives. If the player moved onto a tile containing an enemy, the enemy died. If an enemy moved onto the player's tile, the player lost a life and the enemy died. While functional, combat is a significant part of roguelikes, so leaving it this basic bothered me. The first step of upgrading was to add stats that affect the outcome of combat, rather than a binary win-lose. I added HP, Attack, and Speed. The default speed of an enemy is 100, which means it costs 100AP for the enemy to perform an action. Whenever the player moves or attacks, all enemies gain 100AP. Attack boils down to how much damage enemies do, with a default of 100 attack as 1 damage. Attack under 100 translates into a % chance to hit for 1 damage.

---

Things to implement:

My next step will probably be to add some sort of visual representation of enemy health, potentially through either representing it on the tile, or  making a healthbar appear above the enemy's head. In addition, I want to add some representation of how much damage you're actually doing, so you can gauge how high the enemy's defense is.

After that, I'm planning on adding items, either through an inventory system, or just pick-and-equip stat changers (a la binding of isaac).

---

N.B - How the 'versions' work.

Version = 0.X.Y

Y increased each time I worked on the project, minor changes or additions.
X represents when a significant change is made, e.g. 0.2 is when I switched the generation method.

---

###16/04 - 22/04

- Overhauled Dungeon Generation
- Uploaded Final Version to GitHub

---

#Reflection

Looking back over this module, I think it ended up going a lot better than I expected it to. While it took me a while to figure out what I wanted to do, once I settled on how the basics I made steady progress. As a result, I ended up reaching a point where I was satisfied with the game around a month ago. However, I do feel that since then I could have devoted more time to refining some of the existing features or maybe implementing one or two new ones. Also, I should have split my focus earlier on, as I put too much time into this assignment early on, and as such had less time to work on it nearer the deadline due to having more of other assignments to do.

If I'd had more time, I would have probably added more enemy types, implemented map typing (e.g. desert - reduced visibility due to sandstorms) and overhauled the AI, since all 3 would make the game more varied and/or challenging.

Overall, I'm happy with how the game turned out and I will probably keep working on it once term ends, as something for my portfolio.