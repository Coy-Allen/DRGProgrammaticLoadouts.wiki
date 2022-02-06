Fun fact: Any argument that checks an integer with three states can cycle through all possible permutations of that value. This can be cleverly done with inverting the argument to give all possible combinations of 1 or 2 types, with the `True` argument giving the last 2 combinations. This trick works on the `Complexity`, `Duration`, and `Structure` arguments.


### True
The simplest argument. will always return true. Useful for manually enabling or disabling a section used for rarely used or joke loadouts. Can return false instead by inverting it with a NOT. Remember to update the header when adding or deleting the exclamation point.

`True` `!True`

### Complexity and Duration
Takes an integer between 0 and 2 as its first part. Returns true if the given integer plus one equals the current mission's complexity/duration.

`Complexity:0` `Duration:2`

### Structure
Takes an integer between 0 and 2 as its first part. Returns true if the given integer current mission's structure. DRG returns "Single Mission" when no mission is selected. This is an Enum in DRG so the mapping is as follows:\
0 = Single Mission,
1 = Deep Dive,
2 = Elite Deep Dive.

`Structure:0`

### Biome
Takes an integer between 0 and 10 as its first part. Returns true if the given integer is equal to the missions biomes index. Indexes are as follows:\
0 = Crystalline Caverns,
1 = Fungus Bogs,
2 = Glacial Strata,
3 = Dense Biozone,
4 = Magma Core,
5 = Radioactive Exclusion Zone,
6 = Salt Pits,
7 = Sandblasted Corridors,
8 = Caustic Mire,
9 = Azure Weald,
10 = Hollow Bough

`Biome:8`

### Objective1 and Objective2
The primary/secondary objective. Takes an integer between 0 and 7 as its first part. Returns true if the given integer is equal to the missions objective index. Both arguments have different objective index mappings.\
Primary Objective Indexes:\
0 = Mining Expedition,
1 = Egg Hunt,
2 = On-site Refining,
3 = Salvage Operation,
4 = Point Extraction,
5 = Escort Duty,
6 = Elimination,
7 = Industrial Sabotage\
Secondary Objective Indexes:\
0 = Alien Fossil,
1 = Apoca Bloom,
2 = Boolo Cap,
3 = Dystrum,
4 = Ebonut,
5 = Fester Flea,
6 = Gunk Seed,
7 = Hollomite

`Objective1:1` `Objective2:4`

### Anomaly
Takes an integer between 0 and 7 as its first part. Returns true if the given integer is equal to the missions anomaly index. Currently there is a hard coded limit of one anomaly per mission. Indexes are as follows:\
0 = Gold Rush,
1 = Low Gravity,
2 = Mineral Mania,
3 = Golden Bugs,
4 = Rich Atmosphere,
5 = Critical Weakness,
6 = Double XP,
7 = Volatile Guts

`Anomaly:3`

### Warning
Takes an integer between 0 and 10 as its first part. Returns true if the given integer is equal to the warning index of any warning that currently applies to this mission. Missions can theoretically support every single warning. Indexes are as follows:\
0 = Exploder Infestation,
1 = Shield Disruption,
2 = Mactera Plague,
3 = Cave Leech Cluster,
4 = Parasites,
5 = Regenerative Bugs,
6 = Low Oxygen,
7 = Lethal Enemies,
8 = Haunted Cave,
9 = Elite Threat,
10 = Swarmageddon

`Warning:6`

### Hazard
Takes an integer between 0 and 4 as its first part. Returns true if the given integer plus one is equal to the hazard level of the current mission. This is untested on mods that add or modify hazard levels and should be used with caution. Only recognizes base game whole number hazard levels.

`Hazard:0`