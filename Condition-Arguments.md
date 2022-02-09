Fun fact: Any argument that checks an integer with three states can cycle through all possible permutations of that value. This can be cleverly done with inverting the argument to give all possible combinations of 1 or 2 types, with the `True` argument giving the last 2 combinations. This trick works on the `Complexity`, `Duration`, and `Structure` arguments.


### True
The simplest argument. will always return true. Useful for manually enabling or disabling a section used for rarely used or joke loadouts. Can return false instead by inverting it with a NOT. Remember to update the header when adding or deleting the exclamation point.

`True` `!True`

## Mission Related Arguments
These arguments are simple and only contain 3 parts. The first is the keyword "Mission". The second determines what is checked and the last determines what you check against. As of writing there is no argument to check if a mission is selected or not. Check `Objective1` for a workaround.

### Complexity and Duration
Takes an integer between 0 and 2 as its first part. Returns true if the given integer plus one equals the current mission's complexity/duration.

`Mission:Complexity:0` `Mission:Duration:2`

### Structure
Takes an integer between 0 and 2 as its first part. Returns true if the given integer is the current mission's structure. Indexes are as follows:\
0 = Single Mission,
1 = Deep Dive,
2 = Elite Deep Dive.

`Mission:Structure:0`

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

`Mission:Biome:8`

### Objective1 and Objective2
The primary/secondary objective. Takes an integer between 0 and 7 as its first part. Returns true if the given integer is equal to the missions objective index. Objective1 can be used to check if a mission is selected. It will return true if the mission has no objective (Since no mission is selected it will have no objective). Both arguments have different objective index mappings.\
Primary Objective Indexes:\
-1 = No Objective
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

`Mission:Objective1:1` `Mission:Objective2:4`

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

`Mission:Anomaly:3`

### Warning
Takes an integer between 0 and 10 as its first part. Returns true if the given integer is equal to the warning index of any warning that currently applies to this mission. DRG's generated mission object can theoretically support every single warning at once. Indexes are as follows:\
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

`Mission:Warning:6`

### Hazard
Takes an integer between 0 and 4 as its first part. Returns true if the given integer plus one is equal to the hazard level of the current mission. This is untested on mods that add or modify hazard levels and should be used with caution. Only recognizes base game whole number hazard levels.

`Mission:Hazard:0`

## Self [WIP]
The self argument is complex. It can have multiple different part lengths depending on what is to be checked. The different length self arguments are shown below with what each check is checking. A check will fail if a parent check would have failed. For example if your not driller then trying to check the drillers perk slots will always fail.

```
Self
	XXPerks:$
	Class:#
		XXSlots:#
		Inventory:#:#
			Overclock
				$
			Upgrade:#
				#
```

```
# perk check (driller: Active Perk Slot: Field Medic)
self:Active_Perks:Field_Medic
# class check (driller)
self:class:0
# perk slot check (driller: Active Perk Slot: 1 slot)
self:class:0:ActiveSlots:0
# item check (driller: primary weapon: CRSPR Flamethrower)
self:class:0:Inventory:0:0
# overclock check (driller: primary weapon: CRSPR Flamethrower: Overclock)
self:class:0:Inventory:0:0:overclock
# overclock upgrade check (driller: primary weapon: CRSPR Flamethrower: Overclock: Lighter Tanks)
self:class:0:Inventory:0:0:overclock:Lighter_Tanks
# upgrade tier check (driller: primary weapon: CRSPR Flamethrower: tier 1)
self:class:0:Inventory:0:0:upgrade:0
# upgrade check (driller: primary weapon: CRSPR Flamethrower: tier 1: High Capacity Tanks)
self:class:0:Inventory:0:0:upgrade:0:0
```

### Perk Check
### Class Check
### Perk Slot Check
### Item Check
### Overclock Check
### Overclock Upgrade Check
### Upgrade Tier Check
### Upgrade Check
