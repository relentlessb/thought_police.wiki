# Enemies

## Stat Explanations
* Health - how much damage the enemy can absorb
* Speed - how fast the enemy can move
* Stand Distance - the distance at which the enemy preferentially stands from the player (distance while attacking)
* Pursuit Distance - the distance to which the enemy will track the player (deaggro distance/when they give up the chase)
* Mass/Weight - a reduction factor for knockback effects

## Skill Explanations
Enemies have two skill slots:
* Attack Skill: these apply status effects to the player on a percent-likelihood basis.
* Passive Skill: these apply buffs/debuffs to the base enemy and generally have an effect on motion or stats. These can be used to create "variant" enemies from a base enemy

Both of these skills are available as drop-in slots, but the current implementation gives only one option per slot.

For active abilities, having one slot is useful since it gives each enemy the opportunity of a "signature" move.

To get around the single passive ability restriction, it is likely the best to create a passive skill that alters multiple stats for each variant enemy desired.

## General Enemy Type Guidelines
When planning an enemy, the below types can serve as a springboard for ideas and are not to be seen as hard rules.

From a balancing perspective, these parameters should also be helpful and should remain relatively up to date throughout development as we figure out how gameplay feels.
|Type|Health|Damage|Armor|Speed|Skills|Drop Rate|
|-|-|-|-|-|-|-|
|Grunt|Low|Low to Medium|Low|Medium|Basic attacks|High, but low value|
|Tank|Very High|Low|High|Slow|Protective/Shielding|Medium (Mid value)|
|Fighter|Medium|High|Low|High|Powerful attacks|Medium (Mid value, maybe drop neat weapons)|
|Caster/Ranger|Low|Medium|Low|Medium|Ranged attacks|Medium to High (maybe drop neat consumable weapons)|
|Rogue|Low|Medium to High|Low|High|Status effects, sneak attacks, dodges|High (stealth and trap consumables)|

## Enemies by Location

### Lab
|Type|Movement Speed|Toughness|Attack Range|Attack Damage|Attack Pattern|Effects|Logic|Classification|
|-   |-           |-             |-        |-            |-             |-      | -   | -            |
|Rat|Fast|Frail|Melee|1/50 player health|quick, unpredictable, attacks infrequently but stays in packs|disease/bleed|-|Pack Grunt|
|Test Monkey Menace|Fast|Mediocre|Medium|5 +1% player health|Picks up debris and throws it, swings and jumps around level|Slow player 15% for 5s|-|Rogue|
|(Security Guard might work better?)/Scientist 1|Medium|Tough|Melee|33% (this is pretty brutal)|Straightforward, charge player and keep close|0% damage if Logos Weapon, disable player weapon for 5s on hit if Ethos weapon|-|Fighter|
|Scientist 2/Beaker Brawler|Medium|Mediocre|Medium|10% character health|Keeps medium distance from player and throws flasks for splash damage|immune to damage when holding pathos weapon (does this mean a pathos FLASK?)|-|Rogue|
|Scientist 3|Slow|Frail|Long|1% player health|snipes player from a long distance with labware and gadgets|attacks lower focus level. when player below certain level, attacks deal 25% player health. Effect nullified if holding ethos weapon|-|Ranger|
|???| Medium| Mediocre| Melee| lowish % player health| siphons player health with syringe| can heal self or other enemies|-|Healer|
|Janitor Juggernaut| Slow| Extreme| Melee| High| Uses mop to attack and bucket to defend| Can heal self by picking up fight debris|-|Tank|
|Petri Dish Slime| Slow | Frail | Low | Low | Jumps randomly, and at times toward player | Can poison player and heals over time | - | Grunt|
|Dr. Frankenstein | Slow | Frail | N/A| N/A| Creates Monsters to attack player with high toughness and Damage | - | - | Caster/Summer|


### Office
|Type|Attack Range|Movement Speed|Toughness|Attack Damage|Attack Pattern|Effects|Logic|Classification|
|-   |-           |-             |-        |-            |-             |-      |-    | -            |
|Data Analyst Mindslave|Medium|Slow|Medium|-|Throws calculators and spreadsheets|Papercuts?|-|Rogue|
|File Clerk Phantom|Medium|Medium|Medium|Medium|Charges player with a rolling cabinet|Can hide in debris for invincibility for 3s|-|Fighter|
HR Hypnotist|Melee|Medium|Low|Medium|Throw red tape that wraps the player|Slows player movement if wrapped, but repels environment's "fly"/annoying mobs|-|Fighter|