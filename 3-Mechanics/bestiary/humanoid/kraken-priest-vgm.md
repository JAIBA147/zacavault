---
obsidianUIMode: preview
cssclasses: json5e-monster
tags:
- ttrpg-cli/compendium/src/5e/vgm
- ttrpg-cli/monster/cr/5
- ttrpg-cli/monster/environment/coastal
- ttrpg-cli/monster/environment/underwater
- ttrpg-cli/monster/size/medium
- ttrpg-cli/monster/type/humanoid/any-race
statblock: inline
statblock-link: "#^statblock"
aliases:
- Kraken Priest
---
# [Kraken Priest](3-Mechanics\CLI\bestiary\humanoid/kraken-priest-vgm.md)
*Source: Volo's Guide to Monsters p. 215, Ghosts of Saltmarsh*  

A kraken can seem godlike to folk who have witnessed its fury. Those who mistake its might for divine power and those who seek to appease the monster through veneration are sometimes rewarded with power, to serve thereafter as kraken priests.

The kraken can make itself dimly aware of a kraken priest's thoughts if the two are on the same plane of existence, and it can then push aside the priest's personality and control it. Kraken priests can thereby act as eyes and ears for their masters, and when the kraken has something to say, the priest becomes its mouthpiece.

Every kraken priest undergoes a change in appearance that reflects the kraken's influence, although each one differs in how its reverence is displayed. One kraken priest might have ink-black eyes and a suckered tentacle for a tongue, while another has a featureless face and a body covered in eyes and mouths that dribble seawater. These horrific manifestations intensify when the kraken possesses its minion to utter its dire pronouncements.

```statblock
"name": "Kraken Priest (VGM)"
"size": "Medium"
"type": "humanoid"
"subtype": "any race"
"alignment": "Any Evil alignment"
"ac": !!int "10"
"hp": !!int "75"
"hit_dice": "10d8 + 30"
"modifier": !!int "0"
"stats":
  - !!int "12"
  - !!int "10"
  - !!int "16"
  - !!int "10"
  - !!int "15"
  - !!int "14"
"speed": "30 ft., swim 30 ft."
"skillsaves":
  - "name": "[Perception](/3-Mechanics/CLI/skills.md#Perception)"
    "desc": "+5"
"damage_resistances": "bludgeoning, piercing, slashing from nonmagical attacks"
"senses": "passive Perception 15"
"languages": "any two languages"
"cr": "5"
"traits":
  - "desc": "The priest's spellcasting ability is Wisdom (spell save DC 13, +5 to\
      \ hit with spell attacks). It can innately cast the following spells, requiring\
      \ no material components:\n\nAt will: [command](/3-Mechanics/CLI/spells/command-xphb.md),\
      \ [create or destroy water](/3-Mechanics/CLI/spells/create-or-destroy-water-xphb.md)\n\
      \n3/day each: [control water](/3-Mechanics/CLI/spells/control-water-xphb.md),\
      \ [darkness](/3-Mechanics/CLI/spells/darkness-xphb.md), [water breathing](/3-Mechanics/CLI/spells/water-breathing-xphb.md),\
      \ [water walk](/3-Mechanics/CLI/spells/water-walk-xphb.md)\n\n1/day each:\
      \ [call lightning](/3-Mechanics/CLI/spells/call-lightning-xphb.md), [Evard's\
      \ black tentacles](/3-Mechanics/CLI/spells/evards-black-tentacles-xphb.md)"
    "name": "Innate Spellcasting"
  - "desc": "The priest can breathe air and water."
    "name": "Amphibious"
"actions":
  - "desc": "Melee Spell Attack: +5 to hit, reach 5 ft., one creature. Hit: 27\
      \ (5d10) thunder damage."
    "name": "Thunderous Touch"
  - "desc": "A kraken speaks through the priest with a thunderous voice audible within\
      \ 300 feet. Creatures of the priest's choice that can hear the kraken's words\
      \ (which are spoken in Abyssal, Infernal, or Primordial) must succeed on a DC\
      \ 14 Charisma saving throw or be [frightened](/3-Mechanics/CLI/conditions.md#Frightened)\
      \ for 1 minute. A [frightened](/3-Mechanics/CLI/conditions.md#Frightened) target\
      \ can repeat the saving throw at the end of each of its turns, ending the effect\
      \ on itself on a success."
    "name": "Voice of the Kraken (Recharges after a Short or Long Rest)"
"source":
  - "VGM"
  - "GoS"
"image": "bestiary/tokens/VGM/Kraken Priest.webp"
```
^statblock

## Environment

coastal, underwater