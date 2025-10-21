---
tags:
  - Category/Quest
MyContainer: "[[2-World/Regions/Elandor.md|Elandor]]"
MyCategory: 
obsidianUIMode: preview
questObtained: 
questStatus: Not Started
questGiver: 
questLocationObtained: 
questSessionObtained: 
questNotes: 
questLootAvail: 
questLookEarned: 
NoteIcon: quest
---



> [!NOTE] Parent Region: `INPUT[inlineListSuggester(optionQuery(#Category/Hub),optionQuery(#Category/Region),optionQuery(#Category/Place),optionQuery(#Category/PointofInterest)):MyContainer]`

> [!column|no-i no-t]
>> [!info|no-title] Map
>> ![[Pasted image 20250427093259.png]]
>
>> [!note|no-title] Town Name
>> ~~~meta-bind
>> INPUT[select(
>> option(1, 🏆Quest Info),
>> option(2, 🕵️‍♀️Quest Details),
>> option(3, 📝GM Notes),
>> class(tabbed)
>> )]
>> ~~~
>>>[!tabbed-box-maxh]
>>> >[!div-m|no-title]
>>> > ![[#Quest Info|no-h clean]]
>>>
>>> >[!div-m|no-title]
>>> > ![[#Quest Details|no-h clean]]
>>>
>>> > [!div-m|no-title]
>>> > ![[#GM Notes|no-h clean]]
>>> 


> [!NOTE|no-title] 
> ~~~meta-bind
> INPUT[select(
> option(1, 🏡Backstory),
> option(2, 🍎Planning),
> option(3, 🙎‍♂️People),
> class(tabbed)
> )]
> ~~~
>>[!tabbed-box-maxh|div-m]
>>>[!div-m|no-title]
>>> ![[#Backstory|no-h clean]]
>>
>>> [!div-m|no-title]
>>> ![[#Planning|no-h clean]]
>>
>>> [!div-m|no-title]
>>> ![[#People|no-h clean]]



---
# Quest Info

- **Descripción:** Tharil pescó una criatura marina pequeña pero extraña, con ojos que brillan débilmente y escamas que parecen de cristal. Poco después, otros pescadores comenzaron a desaparecer mar adentro en días de calma. Tharil cree que el pez está “maldito” y que debe devolverse a donde vino… pero esa zona está infestada de criaturas marinas agresivas.
    
- **Objetivo:** Escoltar a Tharil (o ir en su lugar) hasta una grieta submarina a 2 km de la costa y devolver la criatura, enfrentando amenazas acuáticas y un par de emboscadas de **sahuagin exploradores**.
    
- **Recompensa:** Una perla de gran valor y un amuleto que da ventaja en tiradas para nadar.
# Quest Details


Date Obtained: `INPUT[datePicker:questObtained]` 
Status: `INPUT[inlineSelect(option(Not Started), option(In Progress), option(Complete)):questStatus]` 
Quest Giver: `INPUT[suggester(optionQuery(#Category/People)):questGiver]` 
Quest Location: `INPUT[suggester(optionQuery(#Category/Hub)):questLocationObtained]` 
Session Obtained: `INPUT[suggester(optionQuery(#Category/Journal)):questSessionObtained]` 
Available Loot: `INPUT[suggester(optionQuery(#item)):questLootAvail]` 
Acquired Loot: `INPUT[suggester(optionQuery(#item)):questLookEarned]` 

# GM Notes

- **Viaje hasta la grieta submarina:**
    
    - _Prueba de natación_ o uso de hechizos para evitar corrientes fuertes (CD 13).
        
    - _Percepción_ para detectar criaturas hostiles bajo el agua (CD 15).
        
- **Encuentro con guardias marinos:**
    
    - 2 **Sahuagin exploradores** (criaturas acuáticas ágiles y con ataques de pinza).
        
    - Tácticas: emboscada desde la oscuridad; si son derrotados, se retiran al fondo.
        
- **Decisión moral:**
    
    - Un monstruo marino antiguo (quizás un pequeño kraken o un elemental de agua) intenta evitar que devuelvan el pez porque es parte de un ecosistema frágil.
        
    - Los jugadores pueden elegir pelear o negociar. Éxito en _Persuasión_ o _Intimidación_ (CD 14) puede evitar combate.

# Backstory

Describe the backstory of the quest here. Why is it important for the party to complete?

# Planning

Plan your quest out here. 

# People

`BUTTON[button_person]` The following people are associated with this quest.

```dataview
TABLE WITHOUT ID link(file.name) AS "Name", char_race AS "Race", char_gender AS "Gender", Connected_Groups AS "Associated Group"
FROM "2-World/People"
WHERE contains(char_status, "Alive")
WHERE contains(Connected_Quests, this.file.link)
SORT file.name ASC
```




