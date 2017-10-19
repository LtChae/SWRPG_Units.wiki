# SWRPG Unit System

## Overview

## Characteristics
Units have three characteristics that they calculate their stats from.
* Size
* Quality
* Armament

### Size
Size is a measure of how large the unit is. From squads of infantry and single armored vehicles at 1, to whole battalions at 5. Sizes of 6+ are possible, but those groups would be more effective broken up into smaller operational units.

### Quality
Quality represents the training and conviction of the unit. It ranges from conscript soldiers at 1, to cybernetic killing machines at 5. Qualities of 6+ are possible, but should be reserved for only the most elite of forces such as Jedi.

### Armament
Armament represents the unit's weaponry and support equipment. This ranges from civilian blaster pistols and improvised weapons at 1, to weapons like custom fabricated fusion shell launchers at 5. Armament of 6+ is unlikely, but could represent beings armed with significant supernatural forces or wildly experimental weapons.

## Stats
Stats are calculated from the three Characteristics.
* Strength
* Morale
* Loss Threshold

### Strength
```Round(Average(Size, Quality, Armament))```

This is a pool of a number of eight-sided dice equal to the average of the three characteristics rounded to the nearest whole number. (i.e. 3, 3, 4 would give a Strength of 3). This pool is used to represent the unit in mass combat checks as either the attacker or defender.

### Morale
```Size + (Quality * 2)```

This is a number that the unit starts with that represents it's will to fight. Threat and talents can reduce this, while advantage can increase it. Morale cannot be increased over the starting value. If it ever reaches zero, the unit Breaks and flees the field or surrenders as applicable. Morale is equal to Size + (Quality * 2)

### Loss Threshold
```Quality + (Size * 3)```

This represents the number of Losses a unit can take before being destroyed. If the threshold is exceeded, the unit is removed from the battle and any remaining members are either captured or flee the field.

## Talents

