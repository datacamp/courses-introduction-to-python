---
title_meta: 2. kapitola
title: Zoznamy v Pythone
description: >-
  Naučíte sa ukladať dáta do zoznamov, pristupovať k nim a upravovať ich — prvý
  krok k efektívnej práci s obrovským množstvom dát.
attachments:
  slides_link: 'https://projector-video-pdf-converter.datacamp.com/735/chapter2.pdf'
lessons:
  - nb_of_exercises: 4
    title: Zoznamy v Pythone
  - nb_of_exercises: 4
    title: Výber podmnožín zo zoznamov
  - nb_of_exercises: 5
    title: Manipulácia so zoznamami
---

## Python Lists

```yaml
type: VideoExercise
key: a5886d213f
xp: 50
```

`@projector_key`
a0530c4542f10988847b2dbb91f717c3

---

## Vytvorte zoznam

```yaml
type: NormalExercise
key: e6c527bf41
lang: python
xp: 100
skills:
  - 2
```

zoznam je **zložený dátový typ**; umožňuje zoskupiť hodnoty dokopy, napríklad takto:

```
a = "is"
b = "nice"
my_list = ["my", "list", a, b]
```

po zmeraní výšky členov svojej rodiny ste sa rozhodli zozbierať aj informácie o dome, v ktorom bývate. plochy jednotlivých častí domu sú v cvičení uložené v samostatných premenných.

`@instructions`
- Vytvorte zoznam `areas`, ktorý bude v tomto poradí obsahovať plochu chodby (`hall`), kuchyne (`kit`), obývačky (`liv`), spálne (`bed`) a kúpeľne (`bath`). Použite preddefinované premenné.
- Vypíšte `areas` pomocou funkcie `print()`.

`@hint`
- Na vytvorenie zoznamu môžete použiť už vytvorené premenné: `areas = [hall, kit, ...]`.
- Nezabudnite použiť hranaté zátvorky `[]`, nie okrúhle `()`.
- Pri ukladaní premenných do zoznamu nepotrebujete úvodzovky.
- Pri odosielaní odpovede napíšte `print(areas)`, aby sa zoznam vypísal.

`@pre_exercise_code`
```{python}

```

`@sample_code`
```{python}
hall = 11.25
kit = 18.0
liv = 20.0
bed = 10.75
bath = 9.50

# Create list areas


# Print areas

```

`@solution`
```{python}
hall = 11.25
kit = 18.0
liv = 20.0
bed = 10.75
bath = 9.50

# Create list areas
areas = [hall, kit, liv, bed, bath]

# Print areas
print(areas)
```

`@sct`
```{python}
predef_msg = "Nemeňte ani neodstraňujte preddefinované premenné!"
areas_msg = "Definujte `areas` ako zoznam obsahujúci všetky premenné plôch v správnom poradí: `[hall, kit, liv, bed, bath]`. Dávajte pozor na preklepy. Zoznam by nemal obsahovať nič iné!"

Ex().check_correct(
    has_printout(0, not_printed_msg = "__JINJA__:Použili ste `{{sol_call}}` na vypísanie zoznamu `areas` na konci skriptu?"),
    check_correct(
        check_object("areas").has_equal_value(incorrect_msg = areas_msg),
        multi(
            check_object('hall', missing_msg=predef_msg).has_equal_value(incorrect_msg=predef_msg),
            check_object('kit', missing_msg=predef_msg).has_equal_value(incorrect_msg=predef_msg),
            check_object('liv', missing_msg=predef_msg).has_equal_value(incorrect_msg=predef_msg),
            check_object('bed', missing_msg=predef_msg).has_equal_value(incorrect_msg=predef_msg),
            check_object('bath', missing_msg=predef_msg).has_equal_value(incorrect_msg=predef_msg)
        )
    )
)

success_msg("Super! Zoznam je tu oveľa lepší, však?")
```

---

## Vytvorte zoznamy s rôznymi typmi

```yaml
type: NormalExercise
key: 1702a8bcdc
lang: python
xp: 100
skills:
  - 2
```

Hoci to nie je bežné, zoznam môže obsahovať aj kombináciu rôznych typov Python, napríklad reťazce, desatinné čísla a booleovské hodnoty.

Teraz do zoznamu pridáte aj názvy miestností, aby ste pri každej veľkosti hneď videli aj to, o akú miestnosť ide.

Niektorý kód už máte pripravený, aby ste mohli jednoducho pokračovať. Dávajte pozor: `"bathroom"` je reťazec, zatiaľ čo `bath` je premenná, ktorá predstavuje desatinné číslo `9.50` zadané skôr.

`@instructions`
- Dokončite kód, ktorý vytvára zoznam `areas`. Zostavte ho tak, aby obsahoval najprv názov každej miestnosti ako reťazec a hneď za ním jej veľkosť. Inými slovami, pridajte na správne miesta reťazce `"hallway"`, `"kitchen"` a `"bedroom"`.
- Znova vypíšte `areas` – je výpis tentoraz výstižnejší?

`@hint`
- Prvé štyri prvky zoznamu `areas` sú zapísané ako `["hallway", hall, "kitchen", kit, ...`.
- Reťazec musí byť v úvodzovkách `""`.

`@pre_exercise_code`
```{python}

```

`@sample_code`
```{python}
hall = 11.25
kit = 18.0
liv = 20.0
bed = 10.75
bath = 9.50

# Adapt list areas
areas = [____, hall, ____, kit, "living room", liv, ____, bed, "bathroom", bath]

# Print areas
____
```

`@solution`
```{python}
hall = 11.25
kit = 18.0
liv = 20.0
bed = 10.75
bath = 9.50

# Adapt list areas
areas = ["hallway", hall, "kitchen", kit, "living room", liv, "bedroom", bed, "bathroom", bath]

# Print areas
print(areas)
```

`@sct`
```{python}
objs = ["hall", "kit", "liv", "bed", "bath"]
predef_msg = "Neodstraňujte ani needitujte preddefinované premenné!"
areas_msg = "Nepriradili ste správnu hodnotu premennej `areas`. Pozrite sa znova na pokyny. Uistite sa, že vždy umiestnite názov miestnosti pred premennú obsahujúcu danú plochu. Na poradí tu záleží! Dávajte pozor na preklepy."

Ex().check_correct(
  check_object("areas").has_equal_value(incorrect_msg = areas_msg),
  multi([ check_object(obj, missing_msg = predef_msg).has_equal_value(incorrect_msg = predef_msg) for obj in objs])
)

Ex().has_printout(0, not_printed_msg = "__JINJA__:Použili ste `{{sol_call}}` na vypísanie zoznamu `areas` na konci svojho skriptu?")

success_msg("Výborne! Tento zoznam obsahuje reťazce aj desatinné čísla, no pre Python to nie je problém!")
```

---

## Zoznam zoznamov

```yaml
type: NormalExercise
key: 9158c577b0
lang: python
xp: 100
skills:
  - 2
```

V praxi dátovej vedy budete často pracovať s veľkým množstvom dát, a bude dávať zmysel niektoré z nich zoskupiť.

Namiesto vytvárania zoznamu obsahujúceho reťazce a desatinné čísla, ktoré predstavujú názvy a plochy miestností vo vašom dome, môžete vytvoriť zoznam zoznamov.

Pripomeňme si: `"hallway"` je reťazec, zatiaľ čo `hall` je premenná, ktorá predstavuje desatinné číslo `11.25`, ktoré ste zadali skôr.

`@instructions`
- Doplňte zoznam zoznamov tak, aby obsahoval aj údaje o spálni a kúpeľni. Dbajte na to, aby ste ich zadali v správnom poradí!
- Vypíšte `house` – dáva vám tento spôsob štruktúrovania dát väčší zmysel?

`@hint`
- Pridajte _podzoznamy_ do zoznamu `house` tak, že do hranatých zátvoriek vložíte `["bedroom", bed]` a `["bathroom", bath]`.
- Nezabudnite za každý podzoznam pridať čiarku `,`.
- Ak chcete vypísať premennú `x`, napíšte na nový riadok `print(x)`.

`@pre_exercise_code`
```{python}

```

`@sample_code`
```{python}
hall = 11.25
kit = 18.0
liv = 20.0
bed = 10.75
bath = 9.50

# House information as list of lists
house = [["hallway", hall],
         ["kitchen", kit],
         ["living room", liv],
        ____,
        ____]

# Print out house
____
```

`@solution`
```{python}
hall = 11.25
kit = 18.0
liv = 20.0
bed = 10.75
bath = 9.50

# House information as list of lists
house = [["hallway", hall],
         ["kitchen", kit],
         ["living room", liv],
         ["bedroom", bed],
         ["bathroom", bath]]

# Print out house
print(house)
```

`@sct`
```{python}
predef_msg = "Neodstraňujte ani needitujte preddefinované premenné!"
house_msg = "Nepriradili ste správnu hodnotu premennej `house`. Pozrite sa znova na zadanie. Rozšírte zoznam zoznamov tak, aby obsahoval zoznam pre každý pár názvu miestnosti a jej plochy. Dávajte pozor na poradie a preklepy!"

Ex().check_correct(
    check_object("house").has_equal_value(incorrect_msg = house_msg),
    multi(
        check_object('hall', missing_msg=predef_msg).has_equal_value(incorrect_msg=predef_msg),
        check_object('kit', missing_msg=predef_msg).has_equal_value(incorrect_msg=predef_msg),
        check_object('liv', missing_msg=predef_msg).has_equal_value(incorrect_msg=predef_msg),
        check_object('bed', missing_msg=predef_msg).has_equal_value(incorrect_msg=predef_msg),
        check_object('bath', missing_msg=predef_msg).has_equal_value(incorrect_msg=predef_msg)
    )
)

Ex().has_printout(0, not_printed_msg = "__JINJA__:Použili ste `{{sol_call}}` na vypísanie obsahu premennej `house`?")

success_msg("Výborne! Pripravte sa naučiť sa o výbere prvkov zo zoznamu!")
```

---

## Podmnožiny zoznamov

```yaml
type: VideoExercise
key: c076b5a69c
xp: 50
```

`@projector_key`
fc15ba5cb9485456df8589130b519ea3

---

## Vyberte a zvíťazte

```yaml
type: NormalExercise
key: c3ce582e32
lang: python
xp: 100
skills:
  - 2
```

Výber podmnožiny z python-ovských zoznamov je hračka. Pozrite sa na ukážku kódu nižšie, ktorá vytvorí zoznam `x` a následne z neho vyberie „b". Nezabudnite, že ide o druhý prvok, takže má index 1. Môžete použiť aj záporné indexovanie.

```
x = ["a", "b", "c", "d"]
x[1]
x[-3] # rovnaký výsledok!
```

Pamätáte si na zoznam `areas` z predchádzajúcej časti, ktorý obsahuje reťazce aj desatinné čísla? Jeho definícia je už v skripte. Dokážete doplniť správny kód na výber podmnožiny v Pythone?

`@instructions`
- Vypíšte druhý prvok zoznamu `areas` (má hodnotu `11.25`).
- Vyberte a vypíšte posledný prvok zoznamu `areas`, teda `9.50`. Tu sa oplatí použiť záporný index!
- Vyberte číslo predstavujúce výmeru obývačky (`20.0`) a vypíšte ho.

`@hint`
- Pomocou `x[1]` vyberiete druhý prvok zoznamu `x`.
- Pomocou `x[-1]` vyberiete posledný prvok zoznamu `x`.
- Nezabudnite operácie výberu podmnožiny obaliť volaním `print()`.
- Číslo predstavujúce výmeru obývačky je 6. prvok zoznamu, takže tu budete potrebovať `[5]`. `area[4]` by zobrazilo reťazec!

`@pre_exercise_code`
```{python}

```

`@sample_code`
```{python}
# Create the areas list
areas = ["hallway", 11.25, "kitchen", 18.0, "living room", 20.0, "bedroom", 10.75, "bathroom", 9.50]

# Print out second element from areas
print(areas[____])

# Print out last element from areas
print(areas[____])

# Print out the area of the living room
print(areas[____])
```

`@solution`
```{python}
# Create the areas list
areas = ["hallway", 11.25, "kitchen", 18.0, "living room", 20.0, "bedroom", 10.75, "bathroom", 9.50]

# Print out second element from areas
print(areas[1])

# Print out last element from areas
print(areas[-1])

# Print out the area of the living room
print(areas[5])
```

`@sct`
```{python}
msg = "Neodstraňujte ani needitujte preddefinovaný zoznam `areas`."
Ex().check_object("areas", missing_msg = msg).has_equal_value(incorrect_msg = msg)
Ex().has_printout(0, not_printed_msg = "Znovu sa pozrite na svoj kód a vypíšte druhý prvok v `areas`, ktorý sa nachádza na indexe `1`.")
Ex().has_printout(1, not_printed_msg = "Znovu sa pozrite na svoj kód a vypíšte posledný prvok v `areas`, ktorý sa nachádza na indexe `-1`.")
Ex().has_printout(2, not_printed_msg = "Znovu sa pozrite na svoj kód a vypíšte rozlohu obývačky. Nachádza sa na indexe `5`.")
success_msg("Výborne!")
```

---

## Krájanie zoznamu

```yaml
type: NormalExercise
key: 7f08642d18
lang: python
xp: 100
skills:
  - 2
```

Výber jednej hodnoty zo zoznamu je len časť príbehu. Zoznam môžete aj _rozkrájať_ – teda vybrať z neho viacero prvkov naraz. Použite túto syntax:

```
my_list[start:end]
```

Index `start` sa do výberu zahrnie, index `end` _nie_. Tieto indexy však nemusíte uvádzať vždy. Ak nezadáte index `start`, Python usúdi, že chcete výrez začať od začiatku zoznamu.

`@instructions`
- Pomocou krájania vytvorte zoznam `downstairs`, ktorý obsahuje prvých 6 prvkov zoznamu `areas`.
- Vytvorte `upstairs` ako posledné `4` prvky zoznamu `areas`. Tentoraz si krájanie zjednodušte vynechaním indexu `end`.
- Pomocou funkcie `print()` vypíšte `downstairs` aj `upstairs`.

`@hint`
- Pomocou hranatých zátvoriek `[0:6]` získate prvých šesť prvkov zoznamu.
- Ak chcete zo zoznamu `l` získať všetko okrem prvých 5 prvkov, použite `l[5:]`.
- Pridajte dve volania `print()`, ktoré vypíšu `downstairs` a `upstairs`.

`@pre_exercise_code`
```{python}

```

`@sample_code`
```{python}
# Create the areas list
areas = ["hallway", 11.25, "kitchen", 18.0, "living room", 20.0, "bedroom", 10.75, "bathroom", 9.50]

# Use slicing to create downstairs
downstairs = areas[____]

# Use slicing to create upstairs
upstairs = areas[____]

# Print out downstairs and upstairs
____
____
```

`@solution`
```{python}
# Create the areas list
areas = ["hallway", 11.25, "kitchen", 18.0, "living room", 20.0, "bedroom", 10.75, "bathroom", 9.50]

# Use slicing to create downstairs
downstairs = areas[0:6]

# Use slicing to create upstairs
upstairs = areas[6:]

# Print out downstairs and upstairs
print(downstairs)
print(upstairs)
```

`@sct`
```{python}
msg = "Neodstraňujte ani needitujte preddefinovaný zoznam `areas`."
Ex().check_object("areas", missing_msg = msg).has_equal_value(incorrect_msg = msg)

patt = "`%s` je nesprávne. Použite `areas[%s]` a výber pomocou rezov (slicing) na výber požadovaných prvkov, prípadne niečo ekvivalentné."
Ex().check_object("downstairs").has_equal_value(incorrect_msg = patt % ('downstairs', '0:6'))
Ex().check_object("upstairs").has_equal_value(incorrect_msg = patt % ("upstairs",":6"))

Ex().has_printout(0, not_printed_msg="Vypísali ste `downstairs` po jeho výpočte?")
Ex().has_printout(1, not_printed_msg="Vypísali ste `upstairs` po jeho výpočte?")

success_msg("Výborne!")
```

---

## Vytváranie podmnožín zo zoznamov zoznamov

```yaml
type: NormalExercise
key: dbbbd306cf
xp: 100
```

Python zoznam môže obsahovať aj iné zoznamy.

Ak chcete vytvoriť podmnožinu zo zoznamu zoznamov, môžete použiť rovnakú techniku ako predtým: hranaté zátvorky. Pre zoznam `house` by to vyzeralo takto:

```
house[2][0]
```

`@instructions`
- Vytvorte podmnožinu zo zoznamu `house`, aby ste získali desatinné číslo `9.5`.

`@hint`
- Rozdeľte si to na jednotlivé kroky. Najprv potrebujete získať posledný prvok zoznamu, `["bathroom", 9.50]`. Pripomeňme si, že index posledného prvku je `-1`.
- Potom potrebujete získať druhý prvok z `["bathroom", 9.50]`, ktorý má index `1`.

`@pre_exercise_code`
```{python}

```

`@sample_code`
```{python}
house = [["hallway", 11.25],
         ["kitchen", 18.0],
         ["living room", 20.0],
         ["bedroom", 10.75],
         ["bathroom", 9.50]]

# Subset the house list
house___
```

`@solution`
```{python}
house = [["hallway", 11.25],
         ["kitchen", 18.0],
         ["living room", 20.0],
         ["bedroom", 10.75],
         ["bathroom", 9.50]]

# Subset the house list
house[-1][1]
```

`@sct`
```{python}
Ex().check_or(
  has_code("house[-1][1]", pattern=False),
  has_code("house[4][1]", pattern=False)
)

success_msg("Presne tak! Poslednou súčasťou skladačky zoznamov je manipulácia.")
```

---

## Manipulácia so zoznamami

```yaml
type: VideoExercise
key: d7fe818b3a
xp: 50
```

`@projector_key`
355ed52d2fb0d67508c6a311b7cbc6d3

---

## Nahradenie prvkov zoznamu

```yaml
type: NormalExercise
key: 4e1bba1b55
lang: python
xp: 100
skills:
  - 2
```

Ak chcete nahradiť prvky zoznamu, vytvorte jeho podmnožinu a priraďte jej nové hodnoty. Môžete vybrať jednotlivé prvky, alebo naraz zmeniť celé časti zoznamu (slices).

V tomto aj nasledujúcich cvičeniach budete ďalej pracovať so zoznamom `areas`, ktorý obsahuje názvy a plochy jednotlivých miestností v dome.

`@instructions`
- Pomocou záporného indexovania aktualizujte plochu kúpeľne z `9.50` na `10.50` štvorcových metrov.
- Urobte zoznam `areas` trendovejším! Zmeňte `"living room"` na `"chill zone"`. Tentoraz nepoužívajte záporné indexovanie.

`@hint`
- Ak chcete aktualizovať plochu kúpeľne, nájdite podmnožinu zodpovedajúcu ploche kúpeľne (je to posledná položka zoznamu!).
- Potom priraďte tejto podmnožine novú hodnotu plochy kúpeľne.
- Rovnakým spôsobom aktualizujte aj názov `"living room"`, ktorý sa nachádza na indexe 4.

`@pre_exercise_code`
```{python}

```

`@sample_code`
```{python}
# Create the areas list
areas = ["hallway", 11.25, "kitchen", 18.0, "living room", 20.0, "bedroom", 10.75, "bathroom", 9.50]

# Correct the bathroom area


# Change "living room" to "chill zone"

```

`@solution`
```{python}
# Create the areas list
areas = ["hallway", 11.25, "kitchen", 18.0, "living room", 20.0, "bedroom", 10.75, "bathroom", 9.50]

# Correct the bathroom area
areas[-1] = 10.50

# Change "living room" to "chill zone"
areas[4] = "chill zone"
```

`@sct`
```{python}
bathroom_msg = 'Môžete použiť `areas[-1] = 10.50` na aktualizáciu plochy kúpeľne.'
chillzone_msg = 'Môžete použiť `areas[4] = "chill zone"` na aktualizáciu názvu obývačky.'
Ex().check_correct(
  check_object('areas').has_equal_value(incorrect_msg = 'Vaše úpravy premennej `areas` nepriniesli správny zoznam. Ste si istí, že ste použili správne operácie výberu podmnožiny? Ak si nie ste istí, môžete použiť pomôcku (hint)!'),
  multi(
    has_equal_value(expr_code='areas[-1]', override=10.50, incorrect_msg = bathroom_msg),
    has_equal_value(expr_code='areas[4]', override='chill zone', incorrect_msg = chillzone_msg),
  )
)
success_msg('Výborne! Ako ukázala ukážka kódu, zoznam môžete aj rozdeliť na časti (slice) a nahradiť ho iným zoznamom, aby ste jedným príkazom aktualizovali viacero prvkov.')
```

---

## Rozšírenie zoznamu

```yaml
type: NormalExercise
key: ff0fe8d967
lang: python
xp: 100
skills:
  - 2
```

Keď už viete meniť prvky v zozname, určite budete chcieť vedieť aj pridávať prvky doň, však? Na to môžete použiť operátor `+`:

```
x = ["a", "b", "c", "d"]
y = x + ["e", "f"]
```

Vyhrali ste v lotérii, skvelé! Rozhodnete sa postaviť bazénový domček a garáž. Dokážete pridať tieto informácie do zoznamu `areas`?

`@instructions`
- Pomocou operátora `+` pripojte zoznam `["poolhouse", 24.5]` na koniec zoznamu `areas`. Výsledný zoznam uložte ako `areas_1`.
- Zoznam `areas_1` ešte rozšírte o údaje o svojej garáži. Pridajte reťazec `"garage"` a desatinné číslo `15.45`. Výsledný zoznam pomenujte `areas_2`.

`@hint`
- Postupujte podľa ukážky kódu v zadaní. `x` je tu `areas` a `["e", "f"]` zodpovedá `["poolhouse", 24.5]`.
- Ak chcete pridať ďalšie prvky do `areas_1`, použite `areas_1 + ["element", 123]`.

`@pre_exercise_code`
```{python}

```

`@sample_code`
```{python}
# Create the areas list and make some changes
areas = ["hallway", 11.25, "kitchen", 18.0, "chill zone", 20.0,
         "bedroom", 10.75, "bathroom", 10.50]

# Add poolhouse data to areas, new list is areas_1
areas_1 = ____

# Add garage data to areas_1, new list is areas_2
areas_2 = ____
```

`@solution`
```{python}
# Create the areas list (updated version)
areas = ["hallway", 11.25, "kitchen", 18.0, "chill zone", 20.0,
         "bedroom", 10.75, "bathroom", 10.50]

# Add poolhouse data to areas, new list is areas_1
areas_1 = areas + ["poolhouse", 24.5]

# Add garage data to areas_1, new list is areas_2
areas_2 = areas_1 + ["garage", 15.45]
```

`@sct`
```{python}
msg = "Nemažte ani needitujte preddefinovaný zoznam `areas`."
Ex().check_object("areas", missing_msg = msg).has_equal_value(incorrect_msg = msg)
Ex().check_object("areas_1").has_equal_value(incorrect_msg = "Použite `areas + [\"poolhouse\", 24.5]` na vytvorenie `areas_1`. Dajte si pozor na preklepy!")
Ex().check_object("areas_2").has_equal_value(incorrect_msg = "Použite `areas_1 + [\"garage\", 15.45]` na vytvorenie `areas_2`. Dajte si pozor na preklepy!")
success_msg("Skvelé! Zoznam sa pekne formuje!")
```

---

## odstránenie prvkov zoznamu

```yaml
type: NormalExercise
key: 85f792356e
xp: 100
```

prvky zo zoznamu môžete nakoniec aj odstrániť. môžete na to použiť príkaz `del`:

```
x = ["a", "b", "c", "d"]
del x[1]
```

pozor: hneď ako odstránite prvok zo zoznamu, zmenia sa indexy všetkých prvkov, ktoré po ňom nasledujú!

suma, ktorú ste vyhrali v lotérii, bohužiaľ nie je taká vysoká, ako ste dúfali, a bazénový domček sa teda nekoná. budete ho musieť zo zoznamu odstrániť. rozhodnete sa odstrániť zodpovedajúci reťazec a desatinné číslo zo zoznamu `areas`.

`@instructions`
- odstráňte reťazec a desatinné číslo pre `"poolhouse"` zo svojho zoznamu `areas`.
- vypíšte aktualizovaný zoznam `areas`.

`@hint`
- na vymazanie dvoch prvkov budete musieť dvakrát použiť `del`. dajte si však pozor na zmenu indexov!

`@pre_exercise_code`
```{python}

```

`@sample_code`
```{python}
areas = ["hallway", 11.25, "kitchen", 18.0,
        "chill zone", 20.0, "bedroom", 10.75,
         "bathroom", 10.50, "poolhouse", 24.5,
         "garage", 15.45]

# Delete the poolhouse items from the list


# Print the updated list

```

`@solution`
```{python}
areas = ["hallway", 11.25, "kitchen", 18.0,
        "chill zone", 20.0, "bedroom", 10.75,
         "bathroom", 10.50, "poolhouse", 24.5,
         "garage", 15.45]

# Delete the poolhouse items from the list
del areas[10]
del areas[10]

# Print the updated list
print(areas)
```

`@sct`
```{python}
Ex().check_or(
  multi(
    has_code("del areas[10]", pattern=False),
    has_code("del areas[10]", pattern=False)
  ),
  has_code("del areas[-4:-2]", pattern=False),
  has_code("del(areas[-4:-2])", pattern=False),
  multi(
    has_code("del(areas[10])", pattern=False),
    has_code("del(areas[10])", pattern=False)
  ),
  has_code("del areas[10:12]", pattern=False),
  has_code("del(areas[10:12])", pattern=False),
  multi(
    has_code("del areas[-4]", pattern=False),
    has_code("del areas[-3]", pattern=False)
  ),
  multi(
    has_code("del(areas[-4])", pattern=False),
    has_code("del(areas[-3])", pattern=False)
  )
)

Ex().has_printout(0, not_printed_msg="Vytlačili ste `areas` po odstránení reťazca poolhouse a desatinného čísla?")
success_msg("Správne! Neskôr sa naučíte jednoduchšie spôsoby, ako odstrániť konkrétne prvky zo zoznamu v jazyku Python.")
```

---

## Vnútorné fungovanie zoznamov

```yaml
type: NormalExercise
key: af72db9915
lang: python
xp: 100
skills:
  - 2
```

V tomto cvičení je pre vás pripravený kód: zoznam s názvom `areas` a jeho kópia s názvom `areas_copy`.

v aktuálnom kóde sa zmení prvý prvok zoznamu `areas_copy` a následne sa vypíše zoznam `areas`. ak spustíte kód, uvidíte, že hoci ste zmenili `areas_copy`, zmena sa prejaví aj v zozname `areas`. je to preto, že `areas` a `areas_copy` odkazujú na ten istý zoznam.

ak chcete zabrániť tomu, aby sa zmeny v `areas_copy` prejavili aj v `areas`, musíte vytvoriť explicitnú kópiu zoznamu `areas` pomocou `list()` alebo pomocou `[:]`.

`@instructions`
- upravte druhý príkaz, ktorý vytvára premennú `areas_copy`, tak, aby `areas_copy` bola explicitná kópia `areas`. po úprave by zmeny vykonané v `areas_copy` nemali ovplyvniť `areas`. overte to odoslaním odpovede.

`@hint`
- upravte príkaz `areas_copy = areas`. namiesto priradenia `areas` môžete priradiť `list(areas)` alebo `areas[:]`.

`@pre_exercise_code`
```{python}

```

`@sample_code`
```{python}
# Create list areas
areas = [11.25, 18.0, 20.0, 10.75, 9.50]

# Change this command
areas_copy = areas

# Change areas_copy
areas_copy[0] = 5.0

# Print areas
print(areas)
```

`@solution`
```{python}
# Create list areas
areas = [11.25, 18.0, 20.0, 10.75, 9.50]

# Change this command
areas_copy = list(areas)

# Change areas_copy
areas_copy[0] = 5.0

# Print areas
print(areas)
```

`@sct`
```{python}
Ex().check_correct(
  check_object("areas_copy").has_equal_value(incorrect_msg = "Zdá sa, že `areas_copy` nebol správne aktualizovaný."),
  check_function("list", missing_msg = "Uistite sa, že na vytvorenie `areas_copy` používate `list(areas)`.")
)

mmsg = "Neodstraňujte preddefinovaný zoznam `areas`."
imsg = "Uistite sa, že upravujete IBA kópiu, nie pôvodný zoznam `areas`. Ak si nie ste istí, ako vytvoriť kópiu, pozrite sa znova na zadanie cvičenia."
Ex().check_correct(
  check_object("areas", missing_msg = mmsg).has_equal_value(incorrect_msg = imsg),
  check_function("list", missing_msg = "Uistite sa, že na vytvorenie `areas_copy` používate `list(areas)`.")
)

success_msg("Výborne! Rozdiel medzi explicitnými kópiami a kópiami založenými na referenciách je jemný, no môže byť naozaj dôležitý. Snažte sa mať na pamäti, ako je zoznam uložený v pamäti počítača.")
```
