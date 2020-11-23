**Genre**

A turn-based, arcade,  one or two player, strategy game (Inspiration: Advance Wars 2 GBA)
Game name: Bit Tactics

**Design Path**

We start from think about the game, then use “divide and conquer” methods to solve all problems. Each game should have one game board which stores the current game state, which contains the whole map, and every units on it. This indicates we also need classes for units and terrains. We achieve this by build an abstract class for units and terrains separately, then extend them according to properties of different subtypes. This also makes it easy to further adding more terrains and units. 

Several big problems are, how to encode unit moving, attacking capturing, etc. Then game itself is like a finite state machine,  what we did is like encoding all different states. We achieve this throw a “test driven development” way, namely, we create some tests first which includes some features that are supposed to be satisfied, then implement the function. 

**UI**

UI Options: 
Touchscreen port (Harder to implement but more elegant, and actually hard to control).
Virtual D-Pad and A B, L R buttons (Like the original gameboy) (Easier to implement but less elegant) (we finally chose this one)

1. Activity 1: hello
2. Activity 2: choose map
3. Activity 3: game


Upcoming features that may be implemented:
Fog of war 
More than 2 players at a time
Air and Sea units
Day/night cycle 
Advanced AI
Multiplayer
In-game Map builder
