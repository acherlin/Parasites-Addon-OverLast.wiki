Starting the World Purification Battle(Final Battle) requires a multiblock structure consisting of a beacon structure + World Purification Core, which is finally activated by placing a beacon.

### Build

At least one layer of beacon structure is required, and the world purification core block should be placed within 6x6x6 of the beacon as the center. 

### The simplest structure

[![simple.png](https://i.postimg.cc/Y9JQ43n8/simple.png)](https://postimg.cc/r0ND3SLt)


When the beacon is activated, the structure is automatically generated.

[![site.png](https://i.postimg.cc/fLtJLrVg/site.png)](https://postimg.cc/qhrkDQX8)

One layer of 11*11 planes composed of cobblestone and obsidian.The structural material will not be replaced. (e.g. Block of Iron/Block of Gold/World Purification Core/Infected Specimen/Cellular Specimen)

### Difficulty Rules

After version 0.2.6 update, the difficulty mechanism is dynamic difficulty.
Basic difficulty: number of players / 4 (rounded down).

Modified difficulty: +2 points if keepInventory is true/+1 difficulty for the presence of an Infected Specimen in range, -1 difficulty for the presence of a Cellular Specimen.

Final difficulty: Basic difficulty + Modified difficulty.

Difficulty only affects the number of additional mob generated per minute, the number of mobs generated before the start of each wave will be determined by the number of players.

[![difficulty.png](https://i.postimg.cc/9fgrfHcZ/difficulty.png)](https://postimg.cc/f3XwHFtR)

(single player , keepInventory is false, used two Infected Specimen and one Cellular Specimen , then the final difficulty is 0 + 1 = 1)

### Timing Rules 

Final Battle will start timing when they are in the range of an undamaged purification structure.

Damage conditions:

Beacons and the first layer of base Blocks were destroyed.

The floor was damaged.(Need to use cobblestone/ obsidian/ beacon material to repair.)

Broadcast alerts when purification beacon structures are damaged and repaired.

In particular, if a player is falls within range of the beacon (if install PlayerRevive mod), the beacon structure is also considered destroyed.

[![beason.png](https://i.postimg.cc/Hxqj795W/beason.png)](https://postimg.cc/ZBLJG3VX)

The presence of infected block around the beacon will make it less bright, and the presence of torches will make it brighter.

If obsidian is present around the beacon, it will emit a colored pillar of light.

### Combat process

There are four stages of battle, each with unique mob types.

Phase I: Purebred Fury

At the beginning of the battle, a large number of pure+adapted parasites will be spawned to attack. Subsequently, a new wave of mobs will be spawend every minute, regardless of whether you are guarding the point or not.

The first stage lasts six minutes.

Phase II: Ancient Advent

At the beginning of the battle, the Ancient parasites  (Ancient Dreadnaut + Ancient Overlord + Beckon Stage IV) will be spawned. Subsequent new wave of mobs every minute.

In addition, every two and a half minutes an additional Ancient parasites will be spawned. Approaching an Ancient parasites will gain the Evil effect and cannot be healed by healing potions.

The second stage lasts six minutes.

Phase III: Adaptation Surge

A large amount of Adapted parasites will be spawned at the beginning of the battle. Subsequent new wave of mobs every minute.

The third stage will always be subject to the effects of Evil.

The third phase lasts of 288 seconds.

Phase IV: Assimilation of Group

A large number of Assimilated parasites will be spawned at the beginning of the battle, and Assimilated Ender Dragons are spawn. Subsequently. Subsequent new wave of mobs every minute.

The fourth stage lasts of 96 seconds.

If the second and fourth waves of guards time out, the satellite will reinforce the ground and use lightning to clean out the parasitic beasts on the ground.

During the battle, it will reduce the evolution points with the purification time. After the purification is completed, the evolution phase will be fixed at -2 and no more parasites will be spawned.

### Ending Detection

The basic score is 100 points, 3 points will be deducted for each death of the player, and 2 points will be deducted for not guarding the point for 1 minute.

When the score falls below 0, you will be forced into a Bad End.

After successfully completing the battle, the remaining score will be reported as the evaluation criteria of the battle, and the higher the scores, the better your team is!

When the number of points is higher than 0 to complete the battle, it will enter the Happy End.