---
tags:
  - Category/Quest
MyContainer:
  - "[[2-World/Regions/Elandor.md|Elandor]]"
  - "[[2-World/Hubs/Loren'Thal.md|Loren'Thal]]"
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

- **Descripción:** El capitán sospecha que alguien está introduciendo armas ilegales en el puerto, violando las leyes de Elandor. Sospecha de un mercader humano recién llegado, pero no puede arrestarlo sin pruebas. Pide a los aventureros que lo sigan y averigüen dónde oculta la carga.
    
- **Objetivo:** Realizar una misión de investigación/seguimiento por callejones, almacenes y tabernas del puerto, descubriendo un pequeño grupo de **bandidos armados con ballestas envenenadas**.
    
- **Recompensa:** Monedas de oro y un salvoconducto que les permite entrar y salir del puerto sin pagar tasas durante un año.
# Quest Details


Date Obtained: `INPUT[datePicker:questObtained]` 
Status: `INPUT[inlineSelect(option(Not Started), option(In Progress), option(Complete)):questStatus]` 
Quest Giver: `INPUT[suggester(optionQuery(#Category/People)):questGiver]` 
Quest Location: `INPUT[suggester(optionQuery(#Category/Hub)):questLocationObtained]` 
Session Obtained: `INPUT[suggester(optionQuery(#Category/Journal)):questSessionObtained]` 
Available Loot: `INPUT[suggester(optionQuery(#item)):questLootAvail]` 
Acquired Loot: `INPUT[suggester(optionQuery(#item)):questLookEarned]` 

# GM Notes

- **Seguimiento y sigilo:**
    
    - _Sigilo_ para no ser detectados siguiendo al mercader (CD 13).
        
    - _Percepción_ para anticipar emboscadas (CD 14).
        
- **Investigación:**
    
    - Encontrar el almacén donde se ocultan las armas (uso de _Investigación_ o _Percepción_, CD 15).
        
- **Enfrentamiento con bandidos:**
    
    - 4 **bandidos armados con ballestas envenenadas** (ataques con daño continuo si fallan las tiradas de salvación).
        
    - Tácticas: usar coberturas en el almacén, disparos desde lejos.
        
- **Recuperación de evidencia:**
    
    - Encontrar y asegurar el mapa con la marca del punto submarino (tirada de _Destreza_ para desactivar trampas o encontrar compartimentos ocultos, CD 15).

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




