# Rotations while leveling

From level 1 to 59 Forever One Button follows its own leveling lists, one
for each talent tree. This page shows all of them, exactly as they are in the
add-on (version 1.2.17). At level 60 the add-on switches to the full level-60
lists of each talent tree, which are not shown here.

## How to read the tables

- **Top to bottom is the priority.** The add-on suggests the first ability in
  the list that is ready: learned, off cooldown, affordable, in range and with
  every condition in the *When* column met.
- **The list grows with you.** An ability you have not learned yet is simply
  skipped, so the same list works at level 4 and at level 50: new abilities
  join their place in the order as you learn them.
- **One enemy / several enemies.** With two or more enemies in combat the
  *Several enemies* list is used, when the tree has one.
- **Talent tree.** The list of the tree where you spent the most talent
  points is used; *Any tree without its own list* covers the trees that have
  no list of their own. A Feral Druid in Bear Form uses the Bear Form list.
- **Higher ranks.** Each ability is listed by name; the add-on always uses the
  highest rank you know.
- **Second entries.** A few abilities appear twice. The second entry is used
  only while the first one waits, for example Sunder Armor kept up for threat
  in a group after the first five applications.

A few conditions in plain words:

| Condition | Meaning |
|---|---|
| *not already on the target* | damage over time and debuffs are not refreshed while they last |
| *not on a target about to die* | no new damage over time on a normal enemy below 35 % health |
| *leaves N rage for Shield Bash against casters* | against enemies that have been seen casting, rage is kept for the interrupt |
| *an enemy attacking a group member* | an enemy in the fight is hitting someone else in your group |
| *target is a player (sure)* | only when the game confirms the target is a player character |

---

## Warrior

### Arms

**One enemy**

| # | Ability | When |
|---:|---|---|
| 1 | Hamstring | target running away; Hamstring not cast in the last 10 s |
| 2 | Battle Shout | Battle Shout not active |
| 3 | Bloodrage | rage below 30; your health above 50 % |
| 4 | Execute | target health below 20 % |
| 5 | Overpower | whenever ready |
| 6 | Mortal Strike | whenever ready |
| 7 | Rend | Rend not already on the target; not on a target about to die |
| 8 | Sunder Armor | no Sunder Armor on the target |
| 9 | Whirlwind | at least 2 enemies in combat |
| 10 | Thunder Clap | at least 2 enemies in combat |
| 11 | Cleave | at least 2 enemies in combat; rage at least 30 |
| 12 | Heroic Strike | ((Bloodthirst not learned yet and Mortal Strike not learned yet) or rage at least 45) |
| 13 | Slam | rage at least 40 |
| 14 | Battle Stance | Battle Stance not active |

**Several enemies**

| # | Ability | When |
|---:|---|---|
| 1 | Hamstring | target running away; Hamstring not cast in the last 10 s |
| 2 | Battle Shout | Battle Shout not active |
| 3 | Bloodrage | rage below 30; your health above 50 % |
| 4 | Thunder Clap | at least 2 enemies in combat |
| 5 | Demoralizing Shout | at least 2 enemies in combat; Demoralizing Shout not already on the target; not on a target about to die |
| 6 | Execute | target health below 20 % |
| 7 | Mortal Strike | whenever ready |
| 8 | Whirlwind | whenever ready |
| 9 | Cleave | rage at least 20 |
| 10 | Overpower | whenever ready |
| 11 | Rend | Rend not already on the target; not on a target about to die |
| 12 | Heroic Strike | ((Bloodthirst not learned yet and Mortal Strike not learned yet) or rage at least 45) |
| 13 | Battle Stance | Battle Stance not active |

### Fury

**One enemy**

| # | Ability | When |
|---:|---|---|
| 1 | Hamstring | target running away; Hamstring not cast in the last 10 s |
| 2 | Battle Shout | Battle Shout not active |
| 3 | Bloodrage | rage below 30; your health above 50 % |
| 4 | Death Wish | whenever ready |
| 5 | Recklessness | whenever ready |
| 6 | Execute | target health below 20 % |
| 7 | Bloodthirst | whenever ready |
| 8 | Whirlwind | Bloodthirst on cooldown |
| 9 | Overpower | whenever ready |
| 10 | Rend | Rend not already on the target; not on a target about to die |
| 11 | Sunder Armor | no Sunder Armor on the target |
| 12 | Thunder Clap | at least 2 enemies in combat |
| 13 | Cleave | at least 2 enemies in combat; rage at least 30 |
| 14 | Heroic Strike | ((Bloodthirst not learned yet and Mortal Strike not learned yet) or rage at least 45) |
| 15 | Berserker Stance | Berserker Stance not active |

**Several enemies**

| # | Ability | When |
|---:|---|---|
| 1 | Hamstring | target running away; Hamstring not cast in the last 10 s |
| 2 | Battle Shout | Battle Shout not active |
| 3 | Bloodrage | rage below 30; your health above 50 % |
| 4 | Thunder Clap | at least 2 enemies in combat |
| 5 | Demoralizing Shout | at least 2 enemies in combat; Demoralizing Shout not already on the target; not on a target about to die |
| 6 | Death Wish | whenever ready |
| 7 | Recklessness | whenever ready |
| 8 | Execute | target health below 20 % |
| 9 | Bloodthirst | whenever ready |
| 10 | Whirlwind | whenever ready |
| 11 | Cleave | rage at least 20 |
| 12 | Rend | Rend not already on the target; not on a target about to die |
| 13 | Heroic Strike | ((Bloodthirst not learned yet and Mortal Strike not learned yet) or rage at least 45) |
| 14 | Berserker Stance | Berserker Stance not active |

### Protection

**One enemy**

| # | Ability | When |
|---:|---|---|
| 1 | Defensive Stance | Defensive Stance not active; within 15 s of Battle Stance; (within 3 s of Hamstring or Battle Stance not cast in the last 2 s) |
| 2 | Hamstring | target is a player (sure); Hamstring not cast in the last 12 s |
| 3 | Disarm | target is a player (sure); target class Paladin, Rogue, Shaman, Warrior; your health below 60 %; leaves 30 rage for Shield Bash against casters |
| 4 | Battle Stance | target is a player (sure); target within 5 yd (sure); Hamstring not cast in the last 12 s; Battle Stance not cast in the last 12 s; the stance change keeps the rage; Heroic Strike not queued; Cleave not queued |
| 5 | Taunt | in a group; target attacks a group member; target is not a player |
| 6 | Challenging Shout | in a group; at least 2 enemies attacking group members |
| 7 | Thunder Clap | in a group; an enemy attacking a group member; leaves 30 rage for Shield Bash against casters |
| 8 | Demoralizing Shout | in a group; an enemy attacking a group member; Demoralizing Shout not cast in the last 6 s; leaves 20 rage for Shield Bash against casters |
| 9 | Battle Shout | Battle Shout not active; leaves 20 rage for Shield Bash against casters |
| 10 | Bloodrage | rage below 30; your health above 50 % |
| 11 | Shield Slam | leaves 30 rage for Shield Bash against casters |
| 12 | Revenge | leaves 15 rage for Shield Bash against casters |
| 13 | Shield Block | in a group; (elite or boss target or at least 2 enemies in combat); leaves 20 rage for Shield Bash against casters |
| 14 | Sunder Armor | fewer than 5 Sunder Armor on the target; target is not a player; leaves 25 rage for Shield Bash against casters |
| 15 | Rend | Rend not already on the target; not on a target about to die; leaves 20 rage for Shield Bash against casters |
| 16 | Demoralizing Shout | Demoralizing Shout not already on the target; not on a target about to die; (target is not a player or at least 2 enemies in combat); leaves 20 rage for Shield Bash against casters (second entry: used when the first one waits) |
| 17 | Thunder Clap | at least 2 enemies in combat; leaves 30 rage for Shield Bash against casters (second entry: used when the first one waits) |
| 18 | Cleave | at least 2 enemies in combat; rage at least 30 |
| 19 | Execute | target health below 20 % |
| 20 | Sunder Armor | in a group; target is not a player; leaves 25 rage for Shield Bash against casters (second entry: used when the first one waits) |
| 21 | Heroic Strike | (Shield Slam not learned yet or rage at least 40); leaves 25 rage for Shield Bash against casters |
| 22 | Defensive Stance | Defensive Stance not active; rage below 5; Charge not cast in the last 1.5 s (second entry: used when the first one waits) |

**Several enemies**

| # | Ability | When |
|---:|---|---|
| 1 | Defensive Stance | Defensive Stance not active; within 15 s of Battle Stance; (within 3 s of Hamstring or Battle Stance not cast in the last 2 s) |
| 2 | Hamstring | target is a player (sure); Hamstring not cast in the last 12 s |
| 3 | Disarm | target is a player (sure); target class Paladin, Rogue, Shaman, Warrior; your health below 60 %; leaves 30 rage for Shield Bash against casters |
| 4 | Battle Stance | target is a player (sure); target within 5 yd (sure); Hamstring not cast in the last 12 s; Battle Stance not cast in the last 12 s; the stance change keeps the rage; Heroic Strike not queued; Cleave not queued |
| 5 | Taunt | in a group; target attacks a group member; target is not a player |
| 6 | Challenging Shout | in a group; at least 2 enemies attacking group members |
| 7 | Thunder Clap | in a group; an enemy attacking a group member; leaves 30 rage for Shield Bash against casters |
| 8 | Demoralizing Shout | in a group; an enemy attacking a group member; Demoralizing Shout not cast in the last 6 s; leaves 20 rage for Shield Bash against casters |
| 9 | Battle Shout | Battle Shout not active; leaves 20 rage for Shield Bash against casters |
| 10 | Bloodrage | rage below 30; your health above 50 % |
| 11 | Thunder Clap | leaves 30 rage for Shield Bash against casters (second entry: used when the first one waits) |
| 12 | Demoralizing Shout | Demoralizing Shout not already on the target; not on a target about to die; leaves 20 rage for Shield Bash against casters (second entry: used when the first one waits) |
| 13 | Revenge | leaves 15 rage for Shield Bash against casters |
| 14 | Shield Slam | leaves 30 rage for Shield Bash against casters |
| 15 | Shield Block | in a group; (elite or boss target or at least 2 enemies in combat); leaves 20 rage for Shield Bash against casters |
| 16 | Cleave | rage at least 25 |
| 17 | Sunder Armor | fewer than 5 Sunder Armor on the target; target is not a player; leaves 25 rage for Shield Bash against casters |
| 18 | Sunder Armor | in a group; target is not a player; leaves 25 rage for Shield Bash against casters (second entry: used when the first one waits) |
| 19 | Defensive Stance | Defensive Stance not active; rage below 5; Charge not cast in the last 1.5 s (second entry: used when the first one waits) |

## Rogue

### Any tree without its own list

**One enemy**

| # | Ability | When |
|---:|---|---|
| 1 | Garrote | from stealth |
| 2 | Cheap Shot | from stealth |
| 3 | Slice and Dice | Slice and Dice not active; at least 3 combo points; at most 4 combo points; target health at least 50 % |
| 4 | Expose Armor | elite or boss target; at least 5 combo points |
| 5 | Eviscerate | (at least 5 combo points or (at least 3 combo points and target health below 35 %) or (at least 2 combo points and target health below 20 %)) |
| 6 | Adrenaline Rush | whenever ready |
| 7 | Blade Flurry | at least 2 enemies in combat |
| 8 | Sinister Strike | energy at least 40 |

### Assassination

**One enemy**

| # | Ability | When |
|---:|---|---|
| 1 | Garrote | from stealth |
| 2 | Slice and Dice | Slice and Dice not active; at least 3 combo points; at most 4 combo points; target health at least 50 % |
| 3 | Cold Blood | at least 4 combo points |
| 4 | Expose Armor | elite or boss target; at least 5 combo points |
| 5 | Eviscerate | (at least 5 combo points or (at least 3 combo points and target health below 35 %) or (at least 2 combo points and target health below 20 %)) |
| 6 | Mutilate | whenever ready |
| 7 | Sinister Strike | energy at least 40 |

### Subtlety

**One enemy**

| # | Ability | When |
|---:|---|---|
| 1 | Ambush | from stealth |
| 2 | Premeditation | from stealth |
| 3 | Slice and Dice | Slice and Dice not active; at least 3 combo points; at most 4 combo points; target health at least 50 % |
| 4 | Expose Armor | elite or boss target; at least 5 combo points |
| 5 | Eviscerate | (at least 5 combo points or (at least 3 combo points and target health below 35 %) or (at least 2 combo points and target health below 20 %)) |
| 6 | Hemorrhage | whenever ready |
| 7 | Sinister Strike | energy at least 40 |

## Hunter

### Any tree without its own list

**One enemy**

| # | Ability | When |
|---:|---|---|
| 1 | Hunter's Mark | Hunter's Mark not already on the target; not on a target about to die |
| 2 | Rapid Fire | whenever ready |
| 3 | Bestial Wrath | whenever ready |
| 4 | Mongoose Bite | whenever ready |
| 5 | Raptor Strike | whenever ready |
| 6 | Serpent Sting | Serpent Sting not already on the target; not on a target about to die; mana at least 20 % |
| 7 | Aimed Shot | mana at least 30 % |
| 8 | Arcane Shot | mana at least 40 % |
| 9 | Multi-Shot | (at least 2 enemies in combat or mana at least 70 %) |

**Several enemies**

| # | Ability | When |
|---:|---|---|
| 1 | Hunter's Mark | Hunter's Mark not already on the target; not on a target about to die |
| 2 | Volley | at least 3 enemies in combat; mana at least 40 % |
| 3 | Multi-Shot | whenever ready |
| 4 | Raptor Strike | whenever ready |
| 5 | Mongoose Bite | whenever ready |
| 6 | Serpent Sting | Serpent Sting not already on the target; not on a target about to die; mana at least 30 % |

## Paladin

### Any tree without its own list

**One enemy**

| # | Ability | When |
|---:|---|---|
| 1 | Seal of Command | Seal of Command not active |
| 2 | Seal of Righteousness | Seal of Command not learned yet; Seal of Righteousness not active |
| 3 | Judgement | whenever ready |
| 4 | Hammer of Wrath | target health below 20 % |
| 5 | Holy Strike | whenever ready |
| 6 | Exorcism | mana at least 40 % |
| 7 | Consecration | at least 2 enemies in combat; mana at least 40 % |

### Protection

**One enemy**

| # | Ability | When |
|---:|---|---|
| 1 | Seal of Command | Seal of Command not active |
| 2 | Seal of Righteousness | Seal of Command not learned yet; Seal of Righteousness not active |
| 3 | Judgement | whenever ready |
| 4 | Hammer of Wrath | target health below 20 % |
| 5 | Holy Shield | Holy Shield not active |
| 6 | Hammer of the Righteous | whenever ready |
| 7 | Holy Strike | whenever ready |
| 8 | Exorcism | mana at least 40 % |
| 9 | Consecration | at least 2 enemies in combat; mana at least 40 % |

### Holy

**One enemy**

| # | Ability | When |
|---:|---|---|
| 1 | Seal of Command | Seal of Command not active |
| 2 | Seal of Righteousness | Seal of Command not learned yet; Seal of Righteousness not active |
| 3 | Judgement | whenever ready |
| 4 | Hammer of Wrath | target health below 20 % |
| 5 | Holy Shock | mana at least 40 % |
| 6 | Holy Strike | whenever ready |
| 7 | Exorcism | mana at least 40 % |
| 8 | Consecration | at least 2 enemies in combat; mana at least 40 % |

### Retribution

**One enemy**

| # | Ability | When |
|---:|---|---|
| 1 | Seal of Command | Seal of Command not active |
| 2 | Seal of Righteousness | Seal of Command not learned yet; Seal of Righteousness not active |
| 3 | Judgement | whenever ready |
| 4 | Hammer of Wrath | target health below 20 % |
| 5 | Holy Strike | whenever ready |
| 6 | Exorcism | mana at least 40 % |
| 7 | Consecration | at least 2 enemies in combat; mana at least 40 % |

## Shaman

### Any tree without its own list

**One enemy**

| # | Ability | When |
|---:|---|---|
| 1 | Flame Shock | Flame Shock not already on the target; not on a target about to die |
| 2 | Lava Burst | whenever ready |
| 3 | Chain Lightning | at least 2 enemies in combat; mana at least 30 % |
| 4 | Earth Shock | mana at least 50 % |
| 5 | Lightning Bolt | whenever ready |

**Several enemies**

| # | Ability | When |
|---:|---|---|
| 1 | Fire Nova | target within 10 yd |
| 2 | Magma Totem | no fire totem down; target within 10 yd |
| 3 | Chain Lightning | whenever ready |
| 4 | Flame Shock | Flame Shock not already on the target; not on a target about to die |
| 5 | Lightning Bolt | whenever ready |

### Enhancement

**One enemy**

| # | Ability | When |
|---:|---|---|
| 1 | Lightning Shield | Lightning Shield not active |
| 2 | Stormstrike | whenever ready |
| 3 | Flame Shock | Flame Shock not already on the target; not on a target about to die; mana at least 25 % |
| 4 | Earth Shock | mana at least 40 % |
| 5 | Searing Totem | no fire totem down; mana at least 30 % |
| 6 | Strength of Earth Totem | no earth totem down; mana at least 50 % |

**Several enemies**

| # | Ability | When |
|---:|---|---|
| 1 | Lightning Shield | Lightning Shield not active |
| 2 | Fire Nova | target within 10 yd |
| 3 | Magma Totem | no fire totem down; target within 10 yd |
| 4 | Stormstrike | whenever ready |
| 5 | Flame Shock | Flame Shock not already on the target; not on a target about to die |

## Priest

### Any tree without its own list

**One enemy**

| # | Ability | When |
|---:|---|---|
| 1 | Power Infusion | whenever ready |
| 2 | Shadow Word: Pain | Shadow Word: Pain not already on the target; not on a target about to die |
| 3 | Holy Fire | mana at least 40 % |
| 4 | Penance | mana at least 30 % |
| 5 | Mind Blast | mana at least 30 % |
| 6 | Shadow Word: Death | target health below 20 % |
| 7 | Smite | mana at least 50 % |
| 8 | Shoot (wand) | whenever ready |

**Several enemies**

| # | Ability | When |
|---:|---|---|
| 1 | Holy Nova | at least 3 enemies in combat; target within 10 yd; mana at least 40 % |
| 2 | Shadow Word: Pain | Shadow Word: Pain not already on the target; not on a target about to die |
| 3 | Mind Blast | mana at least 30 % |
| 4 | Shoot (wand) | whenever ready |

### Shadow

**One enemy**

| # | Ability | When |
|---:|---|---|
| 1 | Shadow Word: Pain | Shadow Word: Pain not already on the target; not on a target about to die |
| 2 | Devouring Plague | whenever ready |
| 3 | Mind Blast | mana at least 25 % |
| 4 | Shadow Word: Death | target health below 20 % |
| 5 | Mind Flay | mana at least 25 % |
| 6 | Smite | Mind Flay not learned yet; mana at least 50 % |
| 7 | Shoot (wand) | whenever ready |

## Mage

### Any tree without its own list

**One enemy**

| # | Ability | When |
|---:|---|---|
| 1 | Evocation | mana below 15 % |
| 2 | Frostbolt | mana at least 10 % |
| 3 | Fire Blast | mana at least 30 % |
| 4 | Shoot (wand) | whenever ready |

**Several enemies**

| # | Ability | When |
|---:|---|---|
| 1 | Frost Nova | target within 8 yd; at least 2 enemies in combat |
| 2 | Blast Wave | target within 10 yd; at least 2 enemies in combat |
| 3 | Cone of Cold | target within 10 yd; at least 2 enemies in combat |
| 4 | Arcane Explosion | target within 10 yd; at least 3 enemies in combat |
| 5 | Blizzard | at least 3 enemies in combat |
| 6 | Flamestrike | at least 3 enemies in combat |

### Arcane

**One enemy**

| # | Ability | When |
|---:|---|---|
| 1 | Evocation | mana below 15 % |
| 2 | Arcane Power | whenever ready |
| 3 | Presence of Mind | whenever ready |
| 4 | Arcane Blast | mana at least 40 % |
| 5 | Arcane Missiles | mana at least 25 % |
| 6 | Frostbolt | mana at least 10 % |
| 7 | Fire Blast | mana at least 30 % |
| 8 | Shoot (wand) | whenever ready |

**Several enemies**

| # | Ability | When |
|---:|---|---|
| 1 | Frost Nova | target within 8 yd; at least 2 enemies in combat |
| 2 | Blast Wave | target within 10 yd; at least 2 enemies in combat |
| 3 | Cone of Cold | target within 10 yd; at least 2 enemies in combat |
| 4 | Arcane Explosion | target within 10 yd; at least 3 enemies in combat |
| 5 | Blizzard | at least 3 enemies in combat |
| 6 | Flamestrike | at least 3 enemies in combat |

### Fire

**One enemy**

| # | Ability | When |
|---:|---|---|
| 1 | Evocation | mana below 15 % |
| 2 | Combustion | whenever ready |
| 3 | Fireball | mana at least 10 % |
| 4 | Fire Blast | mana at least 30 % |
| 5 | Shoot (wand) | whenever ready |

**Several enemies**

| # | Ability | When |
|---:|---|---|
| 1 | Frost Nova | target within 8 yd; at least 2 enemies in combat |
| 2 | Blast Wave | target within 10 yd; at least 2 enemies in combat |
| 3 | Cone of Cold | target within 10 yd; at least 2 enemies in combat |
| 4 | Arcane Explosion | target within 10 yd; at least 3 enemies in combat |
| 5 | Blizzard | at least 3 enemies in combat |
| 6 | Flamestrike | at least 3 enemies in combat |

### Frost

**One enemy**

| # | Ability | When |
|---:|---|---|
| 1 | Evocation | mana below 15 % |
| 2 | Frostbolt | mana at least 10 % |
| 3 | Ice Lance | mana at least 20 % |
| 4 | Fire Blast | mana at least 30 % |
| 5 | Shoot (wand) | whenever ready |

**Several enemies**

| # | Ability | When |
|---:|---|---|
| 1 | Frost Nova | target within 8 yd; at least 2 enemies in combat |
| 2 | Blast Wave | target within 10 yd; at least 2 enemies in combat |
| 3 | Cone of Cold | target within 10 yd; at least 2 enemies in combat |
| 4 | Arcane Explosion | target within 10 yd; at least 3 enemies in combat |
| 5 | Blizzard | at least 3 enemies in combat |
| 6 | Flamestrike | at least 3 enemies in combat |

## Warlock

### Any tree without its own list

**One enemy**

| # | Ability | When |
|---:|---|---|
| 1 | Life Tap | mana below 30 %; your health above 60 % |
| 2 | Curse of Agony | Curse of Agony not already on the target; not on a target about to die |
| 3 | Corruption | Corruption not already on the target; not on a target about to die |
| 4 | Siphon Life | Siphon Life not already on the target; not on a target about to die |
| 5 | Immolate | Immolate not already on the target; not on a target about to die |
| 6 | Drain Life | your health below 50 %; mana at least 20 % |
| 7 | Drain Soul | target health below 20 % |
| 8 | Shadow Bolt | mana at least 25 % |
| 9 | Shoot (wand) | whenever ready |

**Several enemies**

| # | Ability | When |
|---:|---|---|
| 1 | Life Tap | mana below 30 %; your health above 60 % |
| 2 | Hellfire | target within 10 yd; your health above 60 %; at least 3 enemies in combat |
| 3 | Rain of Fire | at least 3 enemies in combat |
| 4 | Curse of Agony | Curse of Agony not already on the target; not on a target about to die |
| 5 | Corruption | Corruption not already on the target; not on a target about to die |
| 6 | Shoot (wand) | whenever ready |

### Destruction

**One enemy**

| # | Ability | When |
|---:|---|---|
| 1 | Life Tap | mana below 30 %; your health above 60 % |
| 2 | Immolate | Immolate not already on the target; not on a target about to die |
| 3 | Conflagrate | whenever ready |
| 4 | Shadowburn | target health below 20 % |
| 5 | Corruption | Corruption not already on the target; not on a target about to die |
| 6 | Shadow Bolt | mana at least 20 % |
| 7 | Shoot (wand) | whenever ready |

## Druid

### Any tree without its own list

**One enemy**

| # | Ability | When |
|---:|---|---|
| 1 | Moonfire | Moonfire not already on the target; not on a target about to die |
| 2 | Insect Swarm | Insect Swarm not already on the target; not on a target about to die |
| 3 | Wrath | whenever ready |

**Several enemies**

| # | Ability | When |
|---:|---|---|
| 1 | Hurricane | at least 3 enemies in combat |
| 2 | Moonfire | Moonfire not already on the target; not on a target about to die |
| 3 | Insect Swarm | Insect Swarm not already on the target; not on a target about to die |
| 4 | Wrath | whenever ready |

### Balance

**One enemy**

| # | Ability | When |
|---:|---|---|
| 1 | Moonkin Form | Moonkin Form not active |
| 2 | Moonfire | Moonfire not already on the target; not on a target about to die |
| 3 | Insect Swarm | Insect Swarm not already on the target; not on a target about to die |
| 4 | Starfire | mana at least 60 % |
| 5 | Wrath | whenever ready |

**Several enemies**

| # | Ability | When |
|---:|---|---|
| 1 | Hurricane | at least 3 enemies in combat |
| 2 | Moonfire | Moonfire not already on the target; not on a target about to die |
| 3 | Insect Swarm | Insect Swarm not already on the target; not on a target about to die |
| 4 | Wrath | whenever ready |

### Feral

**One enemy**

| # | Ability | When |
|---:|---|---|
| 1 | Cat Form | Cat Form not active |
| 2 | Ravage | from stealth |
| 3 | Rake | Rake not already on the target; not on a target about to die |
| 4 | Rip | at least 5 combo points; Rip not already on the target; not on a target about to die |
| 5 | Ferocious Bite | at least 5 combo points |
| 6 | Primal Bite | whenever ready |
| 7 | Shred | whenever ready |
| 8 | Claw | whenever ready |

### Feral (Bear Form)

**One enemy**

| # | Ability | When |
|---:|---|---|
| 1 | Demoralizing Roar | Demoralizing Roar not already on the target; not on a target about to die |
| 2 | Lacerate | fewer than 5 Lacerate on the target |
| 3 | Swipe | at least 2 enemies in combat |
| 4 | Maul | rage at least 15 |

**Several enemies**

| # | Ability | When |
|---:|---|---|
| 1 | Demoralizing Roar | Demoralizing Roar not already on the target; not on a target about to die |
| 2 | Swipe | whenever ready |
| 3 | Maul | rage at least 25 |

