## Overview
Fighter is an [Entity](https://github.com/lognog2/Matchup-League/wiki/Entities) class that represents a fighter. Fighters can be seen as characters that the user and CPUs can acquire. This is the lowest level relation, and are matched up against each other in a Matchup game.

## Variables
- `int FID` Primary key; an auto-generated integer that uniquely identifies a fighter.
- `String name` The name of the fighter. Not a key, since multiple generic fighters may have the same name.
- `char[] types` An array of characters; each character represents a type.
- `int base` The base power of this fighter.
- `char strType` The strength type of this fighter.
- `int strVal` The strength value of this fighter.
- `char wkVal` The weakness type of this fighter.
- `char wkVal` The weakness value of this fighter. This value should be positive, it is flipped negative elsewhere in the code.
- `int rarity` How often this fighter is [replicated](https://github.com/lognog2/Matchup-League/wiki/Replication). If zero, this is a unique fighter and can't be replicated.
### Foreign Keys
- `Team team` Many-to-one; The [team](https://github.com/lognog2/Matchup-League/wiki/Team) that the fighter is a part of. If not on a team, this value is null.

## Construction
### From csv file
When the program first starts, a fighter are loaded in from one line with all its values separated by commas, which is then split into a `String[]` array. The program then constructs the fighter accordingly
### Autogen/default
Fighters with no specific values can be constructed, either as an autogen or default, denoted by `boolean autogen`. Autogen fighters are given a random UUID name and random values for types, base, strengh, and weakness. A default fighter is named "default" and has a base of 1500, no types, and no strength/weakness.
### Copy
Fighters can be copied from existing fighters, but also require a `boolean exactCopy` value denoting whether to make an exact copy or a replication. Exact copy is just as it sounds: It has all the exact values as the original. Exact copies should not be persisted to the database. Non-exact copies are used for replication. Their base value is adjusted by +/- 20% (min 1500), and their strength/weakness values are adjusted by +/- 2% (max 200, min 10).