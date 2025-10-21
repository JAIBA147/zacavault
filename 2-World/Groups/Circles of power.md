---
tags:
  - Category/Group
MyContainer: "[[2-World/Regions/Elandor.md|Elandor]]"
MyCategory: Knightly Order
obsidianUIMode: preview
leader: Bob
officers:
  - Officer 1
  - Officer 2
members:
  - Member 1
  - Member 2
  - Member 3
initiates:
  - Initiative 1
  - Initiative 2
  - Initiative 3
faction: Faction Name 1
primary_contact: John Doe
benefits:
  - standing: 1
    reward: What do they get at level 1?
  - standing: 2
    reward: What do they get at level 2?
  - standing: 3
    reward: What do they get at level 3?
---






%% DO NOT MAKE CHANGES TO THIS PART OF THE TEMPLATE %%

> [!NOTE] Parent Region: `INPUT[suggester(optionQuery(#Category/Place)):MyContainer]`

> [!column|no-i no-t]
>> [!note|no-title]
>> ![[Pasted image 20250427093629.png]]
>
>> [!note|div-m] Place Name
>> ~~~meta-bind
>> INPUT[select(
>> option(1, ℹ️General),
>> option(2, ⁉️Goals),
>> option(3, 📝GM Notes),
>> class(tabbed)
>> )]
>> ~~~
>>>[!tabbed-box-maxh]
>>> >[!note|no-title]
>>> > ![[#General|no-h clean]]
>>>
>>> > [!div-m|no-title]
>>> > ![[#Goals|no-h clean]]
>>> 
>>> > [!div-m|no-title]
>>> > ![[#GM Notes|no-h clean]]
>>> 

%% DO NOT MAKE CHANGES TO THIS PART OF THE TEMPLATE %%

> [!NOTE|no-title]
> ~~~meta-bind
> INPUT[select(
> option(1, 🔗Hierarchy),
> option(2, ⚡Enemies/Allies),
> option(3, 🛠️Services),
> option(4,➕Membership),
> option(5, 🛡️Ranks),
> class(tabbed)
> )]
> ~~~
> >[!tabbed-box-maxh]
> > >[!div-m|no-title]
> > > ![[#Hierarchy|no-h clean]]
> >
> > > [!div-m|no-title]
> > > ![[#Enemies/Allies|no-h clean]]
> >
> > > [!div-m|no-title]
> > > ![[#Services|no-h clean]]
> > 
> > > [!div-m|no-title]
> > > ![[#Membership|no-h clean]]
> > 
> > > [!div-m|no-title]
> > > ![[#Ranks|no-h clean]]

%% MAKE CHANGES BELOW THIS LINE %%

---

# General

**Select Parent:** `INPUT[suggester(optionQuery(#Category/Hub),optionQuery(#Category/Region)):MyContainer]`

**Select Category:** `INPUT[inlineSelect(option(Knightly Order), option(Religious Order), option(Magic Academy), option(Artisan Guild), option(Merchant Consortium), option(Criminal Syndicate), option(Mercenary Company), option(Noble House), option(Secret Society or Cult), option(Adventurers’ Guild)):MyCategory]`
### **Los Círculos de Poder y la Tortuga Negra**

Xirenthae no está regida por reyes ni consejos tradicionales. Su estructura de poder gira en torno a los temidos y respetados **Círculos de Poder**, órdenes secretas dedicadas a prácticas mágicas prohibidas. Cada Círculo se distingue por un símbolo antiguo: **la tortuga negra** —un emblema de paciencia letal, conocimiento ancestral, y protección maldita—. Este símbolo aparece tallado en piedra, grabado en la carne o marcado con tinta negra en los grimorios de los adeptos.

Se cree que **la tortuga negra** fue la primera criatura creada fuera del tiempo, guardiana de secretos que ningún dios se atrevió a pronunciar. En Xirenthae, su imagen representa la idea de que el poder verdadero no necesita apresurarse… solo esperar el momento correcto para actuar.

Los principales Círculos de Poder son:

---

#### 🐢 **El Círculo de la Sangre Silente**

**Disciplina:** Magia de sangre, rituales de sacrificio, pactos vitales.  
**Símbolo:** Una tortuga negra con un filo de obsidiana cruzando su caparazón.  
**Notas:** Sus miembros nunca hablan en voz alta. Usan el silencio como lenguaje y arma. Se dice que su líder ha vivido en el mismo cuerpo por más de seis siglos.

---

#### 🐢 **El Círculo del Eco Perdido**

**Disciplina:** Manipulación del sonido, eco arcano, control de voces.  
**Símbolo:** Una tortuga negra con espirales grabadas en su caparazón.  
**Notas:** Son espías y mensajeros invisibles. A menudo los usan como jueces en disputas internas. Pueden robar una voz... o implantar otra.

---

#### 🐢 **El Círculo del Ojo Estático**

**Disciplina:** Magia del tiempo, detención del movimiento, visión profética.  
**Símbolo:** Una tortuga negra con un ojo cerrado en el centro del caparazón.  
**Notas:** Considerados los más peligrosos. No caminan, simplemente aparecen donde deben estar. Hablan en acertijos o frases del futuro.

---

#### 🐢 **El Círculo del Velo Pétreo**

**Disciplina:** Ilusión, disfraz, máscaras, manipulación de la percepción.  
**Símbolo:** Una tortuga negra cubierta por una máscara blanca.  
**Notas:** Nadie sabe realmente cuántos miembros hay, ni si son verdaderamente élficos. Algunos creen que el propio Círculo es una ilusión.

---

#### 🐢 **El Círculo de los Nombres Caídos**

**Disciplina:** Magia de nombres verdaderos, control de almas, invocación.  
**Símbolo:** Una tortuga negra con runas talladas en las patas.  
**Notas:** Controlan la Cripta de los Nombres Olvidados. Sus miembros son extremadamente raros y temidos, pues conocer tu nombre verdadero es tener poder sobre ti.

---

### 🐢 **El Juramento del Caparazón Silente**

Todos los miembros de los Círculos deben tatuarse el símbolo de la **tortuga negra** en alguna parte del cuerpo, generalmente oculta. Es un signo de lealtad, pero también una maldición: aquellos que rompen el juramento son lentamente petrificados desde dentro, convirtiéndose en estatuas huecas que aún susurran los secretos que intentaron traicionar.

# Goals

> [!NOTE]+ Public Goals
> - [ ] Achieve This
> - [ ] Achieve That

> [!NOTE]- Private Goals
> - [ ] Achieve This
> - [ ] Achieve That

# Membership
To join the group, a PC must spend X week 'doing' something, or 'something else'.

# GM Notes

Make notes of what you need to track in the town here. 

# Hierarchy

`BUTTON[button_person]` List important relationships here. 

```dataviewjs
// 1) Grab your frontmatter arrays
const leader    = dv.current().leader    ?? null;
const officers  = dv.current().officers  ?? [];
const members   = dv.current().members   ?? [];
const initiates = dv.current().initiates ?? [];

// 2) Render the Mermaid diagram
dv.paragraph(
  "```mermaid\nflowchart LR\n" +

  // Leader node
  (leader
    ? `L[${leader}]:::internal-link\n`
    : "") +

  // Officers group
  (officers.length > 0
    ? `OG[Officers]\nL --> OG\n` +
      officers.map((o,i) =>
        `O${i+1}[${o}]:::internal-link\nOG --> O${i+1}\n`
      ).join("")
    : "") +

  // Members group
  (members.length > 0
    ? `MG[Members]\n${officers.length ? "OG" : "L"} --> MG\n` +
      members.map((m,i) =>
        `M${i+1}[${m}]:::internal-link\nMG --> M${i+1}\n`
      ).join("")
    : "") +

  // Initiates group
  (initiates.length > 0
    ? `IG[Initiates]\n${members.length ? "MG" : (officers.length ? "OG" : "L")} --> IG\n` +
      initiates.map((n,i) =>
        `I${i+1}[${n}]:::internal-link\nIG --> I${i+1}\n`
      ).join("")
    : "") +

  "```"
)
```

> [!NOTE]- Relationship Config - Enter name of People Notes
> | Leader    | Officers    | 
> | --- | --- | 
> | `INPUT[list:leader]`    | `INPUT[list:officers]`    | 
> 
> | Members    | Initiates    | 
> | --- | --- | 
> | `INPUT[list:members]`    | `INPUT[list:initiates]`    |

# Enemies/Allies
**Enemies:** `INPUT[inlineListSuggester(optionQuery(#Category/Group),optionQuery(#Category/People)):MyEnemies]`

**Allies:** `INPUT[inlineListSuggester(optionQuery(#Category/Group),optionQuery(#Category/People)):MyAllies]`

# People

The following people are members of this group.  

```dataview
TABLE WITHOUT ID link(file.name) AS "Name", char_race AS "Race", char_gender AS "Gender"
FROM "2-Campaign/Quests"
WHERE contains(Connected_Groups, this.file.link)
SORT file.name ASC
```


```base
properties:
  property.char_age:
    displayName: Age
  property.char_gender:
    displayName: Gender
  property.char_race:
    displayName: Race
  property.char_status:
    displayName: Status
  file.name:
    displayName: Name
  note.char_status:
    displayName: Status
  note.char_race:
    displayName: Race
  note.char_gender:
    displayName: Gender
  note.char_age:
    displayName: Age Range
views:
  - type: table
    name: People
    filters:
      and:
        - file.inFolder("2-World/People")
        - MyContainer.contains(this.file.path)
    order:
      - file.name
      - MyContainer
      - MyCategory
      - char_status
      - char_race
      - char_gender
      - char_age
    sort:
      - column: note.char_race
        direction: ASC
      - column: note.MyContainer
        direction: ASC
      - column: file.name
        direction: ASC
    columnSize:
      file.name: 177
      note.MyCategory: 221
      note.MyContainer: 244
      note.char_status: 137
      note.char_race: 160
      note.char_gender: 143
      note.char_age: 149

```


# Services

Services offered. 


> [!NOTE]+ Public Services
> | Item   | Cost | Weight |
> | ------ | ---- | ------ |
> | Service 1 | 1gp  | L      |
> | Service 2 | 1cp  | -      |

> [!NOTE]- Member Services
> | Item   | Cost | Weight |
> | ------ | ---- | ------ |
> | Service 1 | 1gp  | L      |
> | Service 2 | 1cp  | -      |

# Ranks

Ranks listed here

- Rank 1: Benefit
- Rank 2: Benefit
- Rank 3: Benefit
