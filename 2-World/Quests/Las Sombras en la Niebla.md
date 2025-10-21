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

Mientras los personajes aún procesan el mensaje de la misteriosa elfa y examinan el amuleto tortle, un silencio tenso se apodera de la taberna. Las velas parpadean con el viento que se cuela por las rendijas.

De repente, cuatro figuras encapuchadas emergen de la niebla que invade la puerta abierta. Con movimientos rápidos y coordinados, intentan arrebatar el amuleto de las manos de los personajes. Sus rostros permanecen ocultos, pero sus intenciones son claras.

**Tácticas enemigas:**

- Buscan aislar a quien tenga el amuleto para arrebatárselo.
    
- Usan ataques cortos y maniobras de distracción para dividir al grupo.
    
- Intentan retirarse rápidamente si pierden la ventaja.
    

**Enemigos:**

- 4 **Asaltantes encapuchados** (humanos) armados con dagas y pequeñas ballestas.
    
- Pueden tener habilidades de sigilo o evasión, pero no son expertos combatientes.
    

**Posibles complicaciones:**

- El amuleto vibra con una luz tenue cuando hay peligro, pudiendo alertar a los jugadores antes del ataque si hacen una tirada de Percepción (CD 14).
    
- La niebla reduce la visibilidad, dificultando ataques a distancia y movimientos rápidos.
    

**Resultado del encuentro:**

- Si los personajes logran defenderse y mantener el amuleto, ganan confianza y una posible pista: los asaltantes llevan insignias de un grupo desconocido, posiblemente relacionado con la nobleza de Elandor.
    
- Si pierden el amuleto, la campaña puede tomar un giro inesperado donde deben recuperarlo, pero aún queda mucho misterio por descubrir.
# Quest Details


Date Obtained: `INPUT[datePicker:questObtained]` 
Status: `INPUT[inlineSelect(option(Not Started), option(In Progress), option(Complete)):questStatus]` 
Quest Giver: `INPUT[suggester(optionQuery(#Category/People)):questGiver]` 
Quest Location: `INPUT[suggester(optionQuery(#Category/Hub)):questLocationObtained]` 
Session Obtained: `INPUT[suggester(optionQuery(#Category/Journal)):questSessionObtained]` 
Available Loot: `INPUT[suggester(optionQuery(#item)):questLootAvail]` 
Acquired Loot: `INPUT[suggester(optionQuery(#item)):questLookEarned]` 

# GM Notes

Make notes of what you need to track in the region here. 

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




