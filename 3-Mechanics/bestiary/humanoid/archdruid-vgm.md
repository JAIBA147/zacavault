---
obsidianUIMode: preview
cssclasses: json5e-monster
tags:
- ttrpg-cli/compendium/src/5e/vgm
- ttrpg-cli/monster/cr/12
- ttrpg-cli/monster/environment/forest
- ttrpg-cli/monster/environment/mountain
- ttrpg-cli/monster/environment/swamp
- ttrpg-cli/monster/size/medium
- ttrpg-cli/monster/type/humanoid/any-race
statblock: inline
statblock-link: "#^statblock"
aliases:
- Archdruid
---
# [Archdruid](3-Mechanics\CLI\bestiary\humanoid/archdruid-vgm.md)
*Source: Volo's Guide to Monsters p. 210, Ghosts of Saltmarsh*  

Archdruids watch over the natural wonders of their domains. They seldom interact with civilized folk unless there is a great threat to the natural order. An archdruid typically has one or more pupils who are druids (see the Monster Manual for statistics), and the archdruid's lair is usually guarded by loyal beasts and fey creatures.

```statblock
"name": "Archdruid (VGM)"
"size": "Medium"
"type": "humanoid"
"subtype": "any race"
"alignment": "Any alignment"
"ac": !!int "16"
"ac_class": "[hide armor](/3-Mechanics/CLI/items/hide-armor-xphb.md), [shield](/3-Mechanics/CLI/items/shield-xphb.md)"
"hp": !!int "132"
"hit_dice": "24d8 + 24"
"modifier": !!int "2"
"stats":
  - !!int "10"
  - !!int "14"
  - !!int "12"
  - !!int "12"
  - !!int "20"
  - !!int "11"
"speed": "30 ft."
"saves":
  - "intelligence": !!int "5"
  - "wisdom": !!int "9"
"skillsaves":
  - "name": "[Medicine](/3-Mechanics/CLI/skills.md#Medicine)"
    "desc": "+9"
  - "name": "[Nature](/3-Mechanics/CLI/skills.md#Nature)"
    "desc": "+5"
  - "name": "[Perception](/3-Mechanics/CLI/skills.md#Perception)"
    "desc": "+9"
"senses": "passive Perception 19"
"languages": "Druidic plus any two languages"
"cr": "12"
"traits":
  - "desc": "The archdruid is an 18th-level spellcaster. Its spellcasting ability\
      \ is Wisdom (spell save DC 17, +9 to hit with spell attacks). It has the following\
      \ druid spells prepared:\n\nCantrips (at will): [druidcraft](/3-Mechanics/CLI/spells/druidcraft-xphb.md),\
      \ [mending](/3-Mechanics/CLI/spells/mending-xphb.md), [poison spray](/3-Mechanics/CLI/spells/poison-spray-xphb.md),\
      \ [produce flame](/3-Mechanics/CLI/spells/produce-flame-xphb.md)\n\n1st level\
      \ (4 slots): [cure wounds](/3-Mechanics/CLI/spells/cure-wounds-xphb.md), [entangle](/3-Mechanics/CLI/spells/entangle-xphb.md),\
      \ [faerie fire](/3-Mechanics/CLI/spells/faerie-fire-xphb.md), [speak with animals](/3-Mechanics/CLI/spells/speak-with-animals-xphb.md)\n\
      \n2nd level (3 slots): [animal messenger](/3-Mechanics/CLI/spells/animal-messenger-xphb.md),\
      \ [beast sense](/3-Mechanics/CLI/spells/beast-sense-xphb.md), [hold person](/3-Mechanics/CLI/spells/hold-person-xphb.md)\n\
      \n3rd level (3 slots): [conjure animals](/3-Mechanics/CLI/spells/conjure-animals-xphb.md),\
      \ [meld into stone](/3-Mechanics/CLI/spells/meld-into-stone-xphb.md), [water\
      \ breathing](/3-Mechanics/CLI/spells/water-breathing-xphb.md)\n\n4th level\
      \ (3 slots): [dominate beast](/3-Mechanics/CLI/spells/dominate-beast-xphb.md),\
      \ [locate creature](/3-Mechanics/CLI/spells/locate-creature-xphb.md), [stoneskin](/3-Mechanics/CLI/spells/stoneskin-xphb.md),\
      \ [wall of fire](/3-Mechanics/CLI/spells/wall-of-fire-xphb.md)\n\n5th level\
      \ (3 slots): [commune with nature](/3-Mechanics/CLI/spells/commune-with-nature-xphb.md),\
      \ [mass cure wounds](/3-Mechanics/CLI/spells/mass-cure-wounds-xphb.md), [tree\
      \ stride](/3-Mechanics/CLI/spells/tree-stride-xphb.md)\n\n6th level (1 slots):\
      \ [heal](/3-Mechanics/CLI/spells/heal-xphb.md), [heroes' feast](/3-Mechanics/CLI/spells/heroes-feast-xphb.md),\
      \ [sunbeam](/3-Mechanics/CLI/spells/sunbeam-xphb.md)\n\n7th level (1 slots):\
      \ [fire storm](/3-Mechanics/CLI/spells/fire-storm-xphb.md)\n\n8th level (1\
      \ slots): [animal shapes](/3-Mechanics/CLI/spells/animal-shapes-xphb.md)\n\
      \n9th level (1 slots): [foresight](/3-Mechanics/CLI/spells/foresight-xphb.md)"
    "name": "Spellcasting"
"actions":
  - "desc": "Melee Weapon Attack: +6 to hit, reach 5 ft., one target. Hit: 5 (1d6\
      \ + 2) slashing damage."
    "name": "Scimitar"
  - "desc": "The archdruid magically polymorphs into a beast or elemental with a challenge\
      \ rating of 6 or less, and can remain in this form for up to 9 hours. The archdruid\
      \ can choose whether its equipment falls to the ground, melds with its new form,\
      \ or is worn by the new form. The archdruid reverts to its true form if it dies\
      \ or falls [unconscious](/3-Mechanics/CLI/conditions.md#Unconscious). The archdruid\
      \ can revert to its true form using a bonus action on its turn.\n\nWhile in\
      \ a new form, the archdruid retains its game statistics and ability to speak,\
      \ but its AC, movement modes, Strength, and Dexterity are replaced by those\
      \ of the new form, and it gains any special senses, proficiencies, traits, actions,\
      \ and reactions (except class features, legendary actions, and lair actions)\
      \ that the new form has but that it lacks. It can cast its spells with verbal\
      \ or somatic components in its new form.\n\nThe new form's attacks count as\
      \ magical for the purpose of overcoming resistances and immunity to nonmagical\
      \ attacks."
    "name": "Change Shape (2/Day)"
"source":
  - "VGM"
  - "GoS"
"image": "bestiary/tokens/VGM/Archdruid.webp"
```
^statblock

## Environment

forest, mountain, swamp