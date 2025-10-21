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
- **Descripción:** Miriel perdió a su gato, pero asegura que “fue secuestrado por un tortle joven que vive en la playa”. Cree que el animal está en peligro y pide a los aventureros que lo recuperen. Al investigar, los aventureros descubren que el “tortle joven” es en realidad un huérfano que rescató al gato de un depredador, y que está siendo acosado por adolescentes locales.
    
- **Objetivo:** Decidir si devolver el gato sin explicaciones (contentando a Miriel pero perpetuando prejuicios) o defender al tortle y ganarse la enemistad de algunos lugareños nobles.
    
- **Recompensa:** Miriel paga con objetos curiosos (pócimas caseras, una brújula rota que apunta “a donde debes ir” una vez por semana).
# Quest Details


Date Obtained: `INPUT[datePicker:questObtained]` 
Status: `INPUT[inlineSelect(option(Not Started), option(In Progress), option(Complete)):questStatus]` 
Quest Giver: `INPUT[suggester(optionQuery(#Category/People)):questGiver]` 
Quest Location: `INPUT[suggester(optionQuery(#Category/Hub)):questLocationObtained]` 
Session Obtained: `INPUT[suggester(optionQuery(#Category/Journal)):questSessionObtained]` 
Available Loot: `INPUT[suggester(optionQuery(#item)):questLootAvail]` 
Acquired Loot: `INPUT[suggester(optionQuery(#item)):questLookEarned]` 

# GM Notes

- **Búsqueda del tortle huérfano:**
    
    - _Supervivencia_ para rastrear huellas en la playa (CD 13).
        
    - _Percepción_ para encontrar señales del gato o el tortle (CD 14).
        
- **Confrontación con adolescentes nobles:**
    
    - 3 **adolescentes arrogantes** con bastones o armas ligeras (no muy hábiles en combate).
        
    - Tácticas: intentan intimidar o correr, no buscan matar.
        
- **Decisión social:**
    
    - Los jugadores pueden mediar para evitar peleas o defender al tortle.
        
    - Tiradas de _Persuasión_ o _Engaño_ (CD 15) para calmar la situación o evitar represalias.
        
- **Posible descubrimiento:**
    
    - En la guarida del tortle, encontrar un símbolo antiguo tallado en su caparazón que coincide con los relatos de Ka’roth.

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




