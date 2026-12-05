---
title_meta: 2. fejezet
title: Python-listák
description: >-
  Megtanulod, hogyan tárolj, érj el és kezelj adatokat listákban – ez az első
  lépés ahhoz, hogy hatékonyan dolgozz hatalmas mennyiségű adattal.
attachments:
  slides_link: 'https://projector-video-pdf-converter.datacamp.com/735/chapter2.pdf'
lessons:
  - nb_of_exercises: 4
    title: Python-listák
  - nb_of_exercises: 4
    title: Listák részhalmazainak kiválasztása
  - nb_of_exercises: 5
    title: Listák módosítása
---

## Python-listák

```yaml
type: VideoExercise
key: a5886d213f
xp: 50
```

`@projector_key`
a0530c4542f10988847b2dbb91f717c3

---

## Lista létrehozása

```yaml
type: NormalExercise
key: e6c527bf41
lang: python
xp: 100
skills:
  - 2
```

A lista egy **összetett adattípus**: segítségével értékeket csoportosíthatsz, így:

```
a = "is"
b = "nice"
my_list = ["my", "list", a, b]
```

Miután megmérted a családtagjaid magasságát, úgy döntesz, hogy összegyűjtesz néhány adatot a házról is, amelyben élsz. A ház különböző részeinek alapterülete külön változókban van tárolva a gyakorlatban.

`@instructions`
- Hozz létre egy `areas` nevű listát, amely ebben a sorrendben tartalmazza az előszoba (`hall`), a konyha (`kit`), a nappali (`liv`), a hálószoba (`bed`) és a fürdőszoba (`bath`) alapterületét. Használd az előre megadott változókat.
- Írasd ki az `areas` listát a `print()` függvénnyel.

`@hint`
- A lista felépítéséhez használhatod a már létrehozott változókat: `areas = [hall, kit, ...]`.
- Ügyelj arra, hogy szögletes zárójelet `[]` használj a kerek zárójel `()` helyett.
- Nincs szükség idézőjelekre, ha változókat tárolsz egy listában.
- A beküldéskor írd be a `print(areas)` parancsot a lista kiíratásához.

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
predef_msg = "Ne távolítsa el, és ne módosítsa az előre definiált változókat!"
areas_msg = "Definiálja az `areas` nevű listát, amely az összes területváltozót tartalmazza a megfelelő sorrendben: `[hall, kit, liv, bed, bath]`. Figyeljen az elgépelésekre. A lista ne tartalmazzon semmi mást!"

Ex().check_correct(
    has_printout(0, not_printed_msg = "__JINJA__:Használta a `{{sol_call}}` parancsot az `areas` lista kiíratásához a szkript végén?"),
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

success_msg("Szép munka! Egy lista sokkal jobb itt, nem igaz?")
```

---

## Hozz létre listákat különböző típusokkal

```yaml
type: NormalExercise
key: 1702a8bcdc
lang: python
xp: 100
skills:
  - 2
```

Bár nem túl gyakori, egy lista Python-típusok keverékét is tartalmazhatja, beleértve a karakterláncokat, lebegőpontos számokat és logikai értékeket.

Most hozzáadod a szobák neveit a listádhoz, hogy egyszerre lásd a szoba nevét és méretét is.

A kód egy részét már megkapod, hogy könnyebben elindulj. Figyelj jól: a `"bathroom"` egy karakterlánc, míg a `bath` egy változó, amely a korábban megadott `9.50` lebegőpontos számot jelöli.

`@instructions`
- Fejezd be az `areas` listát létrehozó kódot. Úgy építsd fel a listát, hogy először minden szoba neve szerepeljen karakterláncként, utána pedig a mérete. Vagyis add hozzá a `"hallway"`, `"kitchen"` és `"bedroom"` karakterláncokat a megfelelő helyeken.
- Írasd ki ismét az `areas` listát! Informatívabb lett-e a kiírás ezúttal?

`@hint`
- Az `areas` lista első négy eleme így néz ki: `["hallway", hall, "kitchen", kit, ...`.
- A karakterláncot idézőjelbe `""` kell tenni.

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
predef_msg = "Ne távolítsd el és ne módosítsd az előre definiált változókat!"
areas_msg = "Nem a megfelelő értéket rendelted hozzá az `areas` változóhoz. Nézd át újra az utasításokat. Ügyelj arra, hogy minden alkalommal a szoba nevét helyezd el a területet tartalmazó változó elé. A sorrend itt számít! Figyelj az elgépelésekre."

Ex().check_correct(
  check_object("areas").has_equal_value(incorrect_msg = areas_msg),
  multi([ check_object(obj, missing_msg = predef_msg).has_equal_value(incorrect_msg = predef_msg) for obj in objs])
)

Ex().has_printout(0, not_printed_msg = "__JINJA__:Használtad a `{{sol_call}}` parancsot, hogy kiírasd az `areas` listát a szkripted végén?")

success_msg("Szép munka! Ez a lista tartalmaz karakterláncokat és lebegőpontos számokat is, de ez nem jelent problémát a Python számára!")
```

---

## Listák listája

```yaml
type: NormalExercise
key: 9158c577b0
lang: python
xp: 100
skills:
  - 2
```

Adattudósként gyakran sok adattal fogsz dolgozni, és érdemes lesz csoportosítanod ezek egy részét.

Ahelyett, hogy egy olyan listát hoznál létre, amely stringeket és lebegőpontos számokat tartalmaz a házad szobáinak neveit és alapterületeit reprezentálva, létrehozhatsz egy listák listáját is.

Ne feledd: a `"hallway"` egy string, míg a `hall` egy változó, amely a korábban megadott `11.25` lebegőpontos számot reprezentálja.

`@instructions`
- Fejezd be a listák listáját úgy, hogy tartalmazza a hálószoba és a fürdőszoba adatait is. Ügyelj rá, hogy ezeket a megfelelő sorrendben add meg!
- Írasd ki a `house` listát! Így értelmesebbnek tűnik számodra az adatok ilyen módon történő strukturálása?

`@hint`
- Adj hozzá _allistákat_ a `house` listához a `["bedroom", bed]` és a `["bathroom", bath]` beillesztésével a szögletes zárójeleken belül.
- Ne felejts el vesszőt `,` tenni minden allista után.
- Egy `x` változó kiíratásához írd be a `print(x)` parancsot egy új sorba.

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
predef_msg = "Ne távolítsa el és ne szerkessze az előre definiált változókat!"
house_msg = "Nem a megfelelő értéket rendelte a `house` változóhoz. Nézze át újra az utasításokat. Bővítse a listák listáját úgy, hogy az tartalmazzon egy listát minden szobanév és szobaterület párhoz. Ügyeljen a sorrendre és az elgépelésekre!"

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

Ex().has_printout(0, not_printed_msg = "__JINJA__:Használta a `{{sol_call}}` kódot a `house` tartalmának kiírásához?")

success_msg("Szép munka! Készüljön fel, hogy megismerje a listák indexelését!")
```

---

## Listák leválogatása

```yaml
type: VideoExercise
key: c076b5a69c
xp: 50
```

`@projector_key`
fc15ba5cb9485456df8589130b519ea3

---

## Válaszd ki és uralkodj

```yaml
type: NormalExercise
key: c3ce582e32
lang: python
xp: 100
skills:
  - 2
```

A Python-listák elemeinek kiválasztása gyerekjáték. Nézd meg az alábbi kódrészletet, amely létrehoz egy `x` listát, majd kiválasztja belőle a „b" elemet. Ne feledd, hogy ez a második elem, tehát az indexe 1. Negatív indexelést is használhatsz.

```
x = ["a", "b", "c", "d"]
x[1]
x[-3] # ugyanaz az eredmény!
```

Emlékszel még a korábbi `areas` listára, amely szövegeket és lebegőpontos számokat egyaránt tartalmazott? A definíciója már szerepel a szkriptben. Hozzá tudod adni a megfelelő kódot, hogy kipróbáld a Python-listák kiválasztását?

`@instructions`
- Írasd ki az `areas` lista második elemét (az értéke `11.25`).
- Válaszd ki és írasd ki az `areas` utolsó elemét, ami `9.50`. Itt jól jöhet a negatív indexelés!
- Válaszd ki a nappali alapterületét jelző számot (`20.0`), és írasd ki.

`@hint`
- Az `x[1]` segítségével kiválaszthatod egy `x` lista második elemét.
- Az `x[-1]` segítségével kiválaszthatod egy `x` lista utolsó elemét.
- Ügyelj arra, hogy a kiválasztást egy `print()` hívásba foglald bele.
- A nappali alapterületét jelző szám a lista 6. eleme, tehát itt az `[5]` indexre lesz szükséged. Az `area[4]` a szöveges elemet mutatná!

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
msg = "Ne távolítsd el és ne szerkeszd az előre definiált `areas` listát."
Ex().check_object("areas", missing_msg = msg).has_equal_value(incorrect_msg = msg)
Ex().has_printout(0, not_printed_msg = "Nézd meg újra a kódodat, hogy kiírasd az `areas` lista második elemét, amely az `1` indexen található.")
Ex().has_printout(1, not_printed_msg = "Nézd meg újra a kódodat, hogy kiírasd az `areas` lista utolsó elemét, amely a `-1` indexen található.")
Ex().has_printout(2, not_printed_msg = "Nézd meg újra a kódodat, hogy kiírasd a nappali alapterületét. Az `5` indexen található.")
success_msg("Szép munka!")
```

---

## Szeletelés és darabolás

```yaml
type: NormalExercise
key: 7f08642d18
lang: python
xp: 100
skills:
  - 2
```

Egyetlen érték kiválasztása egy listából csak a történet egy része. Lehetőséged van a lista _szeletelésére_ is, vagyis több elem egyszerre történő kiválasztására. Ehhez a következő szintaxist használd:

```
my_list[start:end]
```

A `start` index beleszámít a szeletbe, az `end` index viszont _nem_. Az is lehetséges, hogy ezeket az indexeket nem adod meg. Ha nem adod meg a `start` indexet, a Python magától érti, hogy a lista elejétől szeretnéd kezdeni a szeletet.

`@instructions`
- Szeleteléssel hozz létre egy `downstairs` nevű listát, amely az `areas` első 6 elemét tartalmazza.
- Hozd létre az `upstairs` listát az `areas` utolsó 4 eleméből. Ezúttal egyszerűsítsd a szeletelést úgy, hogy elhagyod az `end` indexet.
- Írd ki a `downstairs` és az `upstairs` listát is a `print()` függvénnyel.

`@hint`
- A `[0:6]` szögletes zárójelekkel kérheted le egy lista első hat elemét.
- Ahhoz, hogy egy `l` lista összes eleme megjelenjen az első 5 kivételével, használd az `l[5:]` szintaxist.
- Adj hozzá két `print()` hívást, hogy kiírd a `downstairs` és az `upstairs` változót.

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
msg = "Kérjük, ne távolítsa el, és ne módosítsa az előre definiált `areas` listát."
Ex().check_object("areas", missing_msg = msg).has_equal_value(incorrect_msg = msg)

patt = "A(z) `%s` helytelen. Használja a `areas[%s]` kifejezést és szeletelést a kívánt elemek kiválasztásához, vagy valami ezzel egyenértékűt."
Ex().check_object("downstairs").has_equal_value(incorrect_msg = patt % ('downstairs', '0:6'))
Ex().check_object("upstairs").has_equal_value(incorrect_msg = patt % ("upstairs",":6"))

Ex().has_printout(0, not_printed_msg="Kiírta a `downstairs` változót, miután kiszámította?")
Ex().has_printout(1, not_printed_msg="Kiírta az `upstairs` változót, miután kiszámította?")

success_msg("Nagyszerű!")
```

---

## Listákból álló listák indexelése

```yaml
type: NormalExercise
key: dbbbd306cf
xp: 100
```

Egy Python lista más listákat is tartalmazhat.

A listákból álló listák indexeléséhez ugyanazt a technikát használhatod, mint korábban: a szögletes zárójeleket. Ez egy `house` nevű lista esetén valahogy így nézne ki:

```
house[2][0]
```

`@instructions`
- Indexeld a `house` listát úgy, hogy megkapd a `9.5` lebegőpontos számot.

`@hint`
- Bontsd lépésekre a feladatot. Először érd el a lista utolsó elemét, a `["bathroom", 9.50]`-t. Ne feledd, az utolsó elem indexe `-1`.
- Ezután kérd le a `["bathroom", 9.50]` második elemét, amely az `1`-es indexen van.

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

success_msg("Helyes! A listás kirakós utolsó darabkája a manipuláció.")
```

---

## Listák módosítása

```yaml
type: VideoExercise
key: d7fe818b3a
xp: 50
```

`@projector_key`
355ed52d2fb0d67508c6a311b7cbc6d3

---

## Listaelemek cseréje

```yaml
type: NormalExercise
key: 4e1bba1b55
lang: python
xp: 100
skills:
  - 2
```

Listaelemek cseréjéhez részhalmazt képezel a listából, majd új értékeket rendelsz hozzá a részhalmazhoz. Kiválaszthatsz egyetlen elemet, de akár egész listaszeleteket is megváltoztathatsz egyszerre.

Ebben és a következő gyakorlatokban az `areas` listával dolgozol tovább, amely egy ház különböző helyiségeinek nevét és területét tartalmazza.

`@instructions`
- Frissítsd a fürdőszoba területét `9.50` négyzetméterről `10.50` négyzetméterre, negatív indexeléssel.
- Tedd az `areas` listát még divatosabbá! Változtasd meg a `"living room"` elemet `"chill zone"`-ra. Ezúttal ne használj negatív indexelést.

`@hint`
- A fürdőszoba területének frissítéséhez határozd meg a fürdőszoba területének részhalmazát (ez a lista utolsó eleme!).
- Ezután cseréld le az értéket az új fürdőszoba-területre úgy, hogy hozzárendeled ehhez a részhalmazhoz.
- Ugyanígy frissítsd a `"living room"` nevet is, amely a 4-es indexen található.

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
bathroom_msg = 'A `areas[-1] = 10.50` kóddal frissítheted a fürdőszoba területét.'
chillzone_msg = 'A `areas[4] = "chill zone"` kóddal frissítheted a nappali nevét.'
Ex().check_correct(
  check_object('areas').has_equal_value(incorrect_msg = 'Az `areas`-on végrehajtott módosításaid nem a helyes listát eredményezték. Biztos, hogy a megfelelő részlista-műveleteket használtad? Ha kétségeid vannak, használhatsz egy tippet!'),
  multi(
    has_equal_value(expr_code='areas[-1]', override=10.50, incorrect_msg = bathroom_msg),
    has_equal_value(expr_code='areas[4]', override='chill zone', incorrect_msg = chillzone_msg),
  )
)
success_msg('Szuper! Ahogy a kódpélda is mutatta, egy listát ki is szeletelhetsz, és helyettesítheted egy másik listával, hogy egyetlen paranccsal több elemet is frissíthess.')
```

---

## Lista bővítése

```yaml
type: NormalExercise
key: ff0fe8d967
lang: python
xp: 100
skills:
  - 2
```

Ha egy lista elemeit meg tudod változtatni, biztosan szeretnél tudni elemeket is hozzáadni hozzá, nem? Ehhez használhatod a `+` operátort:

```
x = ["a", "b", "c", "d"]
y = x + ["e", "f"]
```

Megnyerted a lottót, szuper! Elhatározod, hogy építesz egy medenceházat és egy garázst. Hozzá tudod adni ezt az információt az `areas` listához?

`@instructions`
- Használd a `+` operátort, hogy a `["poolhouse", 24.5]` listát az `areas` lista végéhez fűzd. Az eredményül kapott listát nevezd el `areas_1`-nek.
- Bővítsd tovább az `areas_1`-et a garázsodra vonatkozó adatokkal. Add hozzá a `"garage"` karakterláncot és a `15.45` lebegőpontos számot. Az eredményül kapott listát nevezd el `areas_2`-nek.

`@hint`
- Kövesd a feladatban szereplő kódmintát: az `x` itt az `areas`, a `["e", "f"]` pedig a `["poolhouse", 24.5]`.
- Ha további elemeket szeretnél hozzáadni az `areas_1`-hez, használd az `areas_1 + ["element", 123]` kódot.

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
msg = "Ne távolítsa el és ne szerkessze az előre definiált `areas` listát."
Ex().check_object("areas", missing_msg = msg).has_equal_value(incorrect_msg = msg)
Ex().check_object("areas_1").has_equal_value(incorrect_msg = "Használja az `areas + [\"poolhouse\", 24.5]` kifejezést az `areas_1` létrehozásához. Ügyeljen az elgépelésekre!")
Ex().check_object("areas_2").has_equal_value(incorrect_msg = "Használja az `areas_1 + [\"garage\", 15.45]` kifejezést az `areas_2` létrehozásához. Ügyeljen az elgépelésekre!")
success_msg("Remek! A lista szépen alakul!")
```

---

## Listaelemek törlése

```yaml
type: NormalExercise
key: 85f792356e
xp: 100
```

Végül listából elemeket is eltávolíthatsz. Ehhez a `del` utasítást használhatod:

```
x = ["a", "b", "c", "d"]
del x[1]
```

Figyelj ide: amint eltávolítasz egy elemet a listából, a törölt elem utáni összes elem indexe megváltozik!

Sajnos a lottón nyert összeg mégsem akkora, és úgy néz ki, a medencés ház mégsem jön össze. El kell távolítanod a listából. Úgy döntesz, hogy törlöd a hozzá tartozó szöveget és lebegőpontos számot az `areas` listából.

`@instructions`
- Töröld a `"poolhouse"`-hoz tartozó szöveget és lebegőpontos számot az `areas` listából.
- Írasd ki a frissített `areas` listát.

`@hint`
- A `del` parancsot kétszer kell használnod két elem törléséhez. Figyelj oda, hogy az indexek közben változnak!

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

Ex().has_printout(0, not_printed_msg="Kiírta a `areas`-t a medencés ház string és a lebegőpontos szám eltávolítása után?")
success_msg("Helyes! Később megismerkedik az egyszerűbb módszerekkel is, amelyekkel konkrét elemeket lehet eltávolítani a Python listákból.")
```

---

## A listák működése a háttérben

```yaml
type: NormalExercise
key: af72db9915
lang: python
xp: 100
skills:
  - 2
```

Ehhez a gyakorlathoz már adtunk egy kis kódot: egy `areas` nevű listát és egy `areas_copy` nevű másolatot.

Jelenleg az `areas_copy` lista első eleme megváltozik, majd az `areas` lista kiíródik. Ha megnyomod a kód futtatása gombot, látni fogod, hogy bár az `areas_copy`-t változtattad meg, a változás az `areas` listában is érvényesül. Ez azért van, mert az `areas` és az `areas_copy` ugyanarra a listára mutat.

Ha azt szeretnéd, hogy az `areas_copy`-n végzett módosítások ne érintsék az `areas`-t, akkor az `areas` listáról egy explicit másolatot kell készítened a `list()` függvénnyel vagy a `[:]` jelöléssel.

`@instructions`
- Módosítsd a második parancsot, amely létrehozza az `areas_copy` változót, úgy, hogy az `areas_copy` az `areas` egy explicit másolata legyen. A módosítás után az `areas_copy`-n végzett változtatások ne érintsék az `areas`-t. Küldd be a választ, hogy ellenőrizd.

`@hint`
- Módosítsd az `areas_copy = areas` sort. Ahelyett, hogy az `areas`-t rendelnéd hozzá, használhatod a `list(areas)`-t vagy az `areas[:]`-t.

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
  check_object("areas_copy").has_equal_value(incorrect_msg = "Úgy tűnik, hogy az `areas_copy` nem lett megfelelően frissítve."),
  check_function("list", missing_msg = "Győződjön meg róla, hogy a `list(areas)` segítségével hozza létre az `areas_copy`-t.")
)

mmsg = "Ne távolítsa el az előre definiált `areas` listát."
imsg = "Ügyeljen rá, hogy KIZÁRÓLAG a másolatot szerkessze, ne az eredeti `areas` listát. Ha bizonytalan abban, hogyan kell másolatot létrehozni, nézze át még egyszer a feladat leírását."
Ex().check_correct(
  check_object("areas", missing_msg = mmsg).has_equal_value(incorrect_msg = imsg),
  check_function("list", missing_msg = "Győződjön meg róla, hogy a `list(areas)` segítségével hozza létre az `areas_copy`-t.")
)

success_msg("Szép munka! A különbség az explicit és a referencia alapú másolatok között finom, de nagyon fontos lehet. Próbálja szem előtt tartani, hogyan tárolódik egy lista a számítógép memóriájában.")
```
