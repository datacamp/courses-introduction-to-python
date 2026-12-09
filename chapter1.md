---
title_meta: 1. fejezet
title: Python alapok
description: >-
  Bevezetés a Python alapfogalmaiba. Megtanulod, hogyan használd a Pythont
  interaktívan és szkript formájában. Létrehozod az első változóidat, és
  megismerkedsz a Python alapvető adattípusaival.
attachments:
  slides_link: 'https://projector-video-pdf-converter.datacamp.com/735/chapter1.pdf'
free_preview: true
lessons:
  - nb_of_exercises: 3
    title: 'Helló, Python!'
  - nb_of_exercises: 5
    title: Változók és típusok
---

## Hello Python!

```yaml
type: VideoExercise
key: f644a48d5d
xp: 50
```

`@projector_key`
d8fcd4c930027fa4e1c3870c7e7e0ff1

---

## Az első Python-kódod

```yaml
type: NormalExercise
key: bdc52f0e19
lang: python
xp: 100
skills:
  - 2
```

Itt az idő, hogy lefuttasd az első Python-kódodat!

Menj a kódhoz, és nyomd meg a kód futtatása gombot a kimenet megtekintéséhez.

`@instructions`
- Nyomd meg a kód futtatása gombot a `print(5 / 8)` kimenetének megtekintéséhez.

`@hint`
- A válaszod beküldése előtt futtasd le a kódot, hogy legyen időd megvizsgálni a kimenetet.

`@pre_exercise_code`
```{python}

```

`@sample_code`
```{python}
# Hit run code to see the output!
print(5 / 8)
```

`@solution`
```{python}
# Hit run code to see the output!
print(5 / 8)
```

`@sct`
```{python}
Ex().has_printout(0, not_printed_msg = "__JINJA__:Használta a `{{sol_call}}` kódot az `5 / 8` kiíratásához?")
success_msg("Nagyszerű! Jöhet a következő!")
```

---

## A Python mint számológép

```yaml
type: NormalExercise
key: 0f7c039428
lang: python
xp: 100
skills:
  - 2
```

A Python tökéletesen alkalmas alapvető számítások elvégzésére. Képes összeadni, kivonni, szorozni és osztani.

A szkriptben található kód néhány példát mutat erre.

Most rajtad a sor, hogy gyakorolj, és magad is írj némi kódot.

`@instructions`
- A `# Subtraction` alatt a `print()` segítségével jelenítsd meg `5` és `5` kivonásának eredményét.
- A `# Multiplication` alatt jelenítsd meg `3` és `5` szorzásának eredményét.

`@hint`
- A kimenet megjelenítéséhez a `print()` függvényt kell használnod.
- Kivonáshoz a `-`, szorzáshoz a `*` jelet használhatod.

`@pre_exercise_code`
```{python}
 
```

`@sample_code`
```{python}
# Addition and division
print(4 + 5)
print(10 / 2)

# Subtraction
print()

# Multiplication

```

`@solution`
```{python}
# Addition and division
print(4 + 5)
print(10 / 2)

# Subtraction
print(5 - 5)

# Multiplication
print(3 * 5)
```

`@sct`
```{python}
Ex().has_printout(0, not_printed_msg = "Használta a `print(4 + 5)` parancsot az összeadás eredményének kiírásához?")

Ex().has_printout(1, not_printed_msg = "Használta a `print(5 - 5)` parancsot a kivonás eredményének kiírásához?")

Ex().has_printout(2, not_printed_msg = "Használta a `print(3 * 5)` parancsot a szorzás eredményének kiírásához?")

Ex().has_printout(3, not_printed_msg = "Használta a `print(10 / 2)` parancsot az osztás eredményének kiírásához?")

success_msg("Ez helyes! A Python segít a számításokban, ami hasznos tulajdonság lesz, ahogy fejlesztjük adatelemzési készségeinket.")
```

---

## Változók és típusok

```yaml
type: VideoExercise
key: c2e396792e
xp: 50
```

`@projector_key`
433dcfcfedaee070cbf440491c402e3b

---

## Változó létrehozása

```yaml
type: NormalExercise
key: 4bf65ad83e
lang: python
xp: 100
skills:
  - 2
```

Pythonban egy változóval egy névhez rendelhetsz egy értéket. Ahhoz, hogy létrehozz egy `x` nevű változót `5` értékkel, az `=` jelet kell használnod, például így:

```
x = 5
```

Ettől kezdve a változó nevét, vagyis az `x`-et használhatod a tényleges érték, az `5` helyett.

Ne feledd, az `=` Pythonban _értékadást_ jelent, nem egyenlőséget vizsgál! Próbáld ki a gyakorlatban: cseréld le a `____` részt a saját kódodra.

`@instructions`
- Hozz létre egy `savings` nevű változót `100` értékkel.
- Nézd meg ezt a változót úgy, hogy beírod a `print(savings)` kódot a szkriptbe.

`@hint`
- Írd be, hogy `savings = 100`, hogy létrehozd a `savings` változót.
- Miután létrehoztad a `savings` változót, beírhatod, hogy `print(savings)`.
- A végleges kódodban nem maradhat `____`.

`@pre_exercise_code`
```{python}
 
```

`@sample_code`
```{python}
# Create a variable savings
____

# Print out savings
____
```

`@solution`
```{python}
# Create a variable savings
savings = 100

# Print out savings
print(savings)
```

`@sct`
```{python}
Ex().check_object("savings").has_equal_value(incorrect_msg="Rendeld a `100` értéket a `savings` változóhoz.")
Ex().has_printout(0, not_printed_msg = "Írasd ki a `savings` változót, amelyet létrehoztál, a `print(savings)` paranccsal.")
success_msg("Nagyszerű! Most próbáljunk meg néhány számítást végezni ezzel a változóval!")
```

---

## Számítások változókkal

```yaml
type: NormalExercise
key: ff06cedeb4
lang: python
xp: 100
skills:
  - 2
```

Most, hogy létrehoztál egy savings nevű változót, kezdjünk el spórolni!

Ahelyett, hogy a tényleges értékekkel számolnál, használhatsz változókat is.

Mennyi pénzt tudnál megspórolni négy hónap alatt, ha havonta 10 dollárt tennél félre?

`@instructions`
- Hozz létre egy `monthly_savings` nevű változót, amelynek értéke `10`, valamint egy `num_months` nevűt, amelynek értéke `4`.
- Szorozd meg a `monthly_savings`-t a `num_months`-szal, és add az eredményt a `new_savings` változónak.
- Írasd ki a `new_savings` értékét.

`@hint`
- A változókkal ugyanúgy tudsz számolni, mint a számokkal, szóval a `10 * 4` helyett egyszerűen cseréld ki a számokat a változókra!
- Használd a `print()` függvényt, hogy megnézd a `new_savings`-ban lévő összeget.
- Ügyelj rá, hogy helyesen írd a változók nevét!

`@pre_exercise_code`
```{python}

```

`@sample_code`
```{python}
# Create the variables monthly_savings and num_months



# Multiply monthly_savings and num_months
new_savings = ____

# Print new_savings

```

`@solution`
```{python}
# Create the variables monthly_savings and num_months
monthly_savings = 10
num_months = 4

# Multiply monthly_savings and num_months
new_savings = monthly_savings * num_months

# Print new_savings
print(new_savings)
```

`@sct`
```{python}
Ex().check_object("monthly_savings").has_equal_value(incorrect_msg = "Elmentetted a `10` értéket a `monthly_savings` változóba a `monthly_savings = 10` használatával?")
Ex().check_object("num_months").has_equal_value(incorrect_msg = "Elmentetted a `4` értéket a `num_months` változóba a `num_months = 4` használatával?")
Ex().check_object("new_savings").has_equal_value(incorrect_msg = "A megfelelő változókat és szimbólumokat használtad a szorzáshoz? A `monthly_savings * num_months` kifejezést vártuk, de valami mást kaptunk.")
# Ex().check_object("total_savings").has_equal_value(incorrect_msg = "A megfelelő változókat és szimbólumokat használtad az összeadáshoz? A `savings + new_savings` kifejezést vártuk, de valami mást kaptunk.")

Ex().has_printout(0, not_printed_msg="Ne felejtsd el kiíratni a `new_savings` értékét a szkript végén.")

success_msg("40 dollárod van az új megtakarításodban!")
```

---

## Egyéb változótípusok

```yaml
type: NormalExercise
key: 006b48561f
lang: python
xp: 100
skills:
  - 2
```

Az előző gyakorlatban az egész szám Python adattípussal dolgoztál:

- `int`, vagyis egész szám: olyan szám, amelynek nincs törtrésze. A `savings`, amelynek értéke `100`, egy egész szám például.

A numerikus adattípusok mellett van még három nagyon gyakori adattípus:

- `float`, vagyis lebegőpontos szám: olyan szám, amelynek egész és törtrésze is van, pont választja el őket egymástól. Az `1.1` egy lebegőpontos szám például.
- `str`, vagyis string: szöveg megjelenítésére szolgáló típus. Stringek létrehozásához használhatsz egyszeres vagy kétszeres idézőjelet.
- `bool`, vagyis logikai érték: logikai értékek megjelenítésére szolgáló típus. Csak `True` vagy `False` lehet (a nagybetűs írásmód számít!).

`@instructions`
- Hozz létre egy új lebegőpontos számot `half` néven, `0.5` értékkel.
- Hozz létre egy új stringet `intro` néven, `"Hello! How are you?"` értékkel.
- Hozz létre egy új logikai értéket `is_good` néven, `True` értékkel.

`@hint`
- Ahhoz, hogy egy változót létrehozz Pythonban, használd a(z) `=` jelet. Ügyelj rá, hogy a stringet egyszeres vagy kétszeres idézőjelbe tedd.
- Pythonban csak kétféle logikai érték létezik: `True` és `False`. A `TRUE`, `true`, `FALSE`, `false` és egyéb változatok nem lesznek elfogadva.

`@pre_exercise_code`
```{python}

```

`@sample_code`
```{python}
# Create a variable half


# Create a variable intro


# Create a variable is_good

```

`@solution`
```{python}
# Create a variable half
half = 0.5

# Create a variable intro
intro = "Hello! How are you?"

# Create a variable is_good
is_good = True
```

`@sct`
```{python}
Ex().check_object("half").has_equal_value(incorrect_msg = "Elmentette a `0.5` lebegőpontos számot a `half` változóba?")

Ex().check_object("intro").has_equal_value(incorrect_msg = "Hmm, valami nem megfelelő az `intro` változójában. Ellenőrizze a helyesírást, és győződjön meg róla, hogy idézőjeleket használt.")

Ex().check_object("is_good").has_equal_value(incorrect_msg = "Nagybetűvel írta a logikai értéket? Ne feledje, itt nincs szükség idézőjelek használatára.")

success_msg("Szép munka!")
```

---

## Műveletek más típusokkal

```yaml
type: BulletExercise
key: 4d0d83cc02
xp: 100
```

A Pythonban a változóknak különböző típusai lehetnek. Egy változó típusát a `type()` segítségével nézheted meg. Például `a` típusának megtekintéséhez futtasd ezt: `type(a)`.

A különböző típusok eltérően viselkednek a Pythonban. Ha például két szöveges karakterláncot adsz össze, más eredményt kapsz, mintha két egész számot vagy két logikai (`boolean`) értéket adnál össze.

Itt az idő, hogy ezt ki is próbáld.

`@pre_exercise_code`
```{python}

```

***

```yaml
type: NormalExercise
key: f4e91c4ae9
xp: 50
```

`@instructions`
- Add össze a `savings` és a `new_savings` változókat, és rendeld hozzá az eredményt a `total_savings` változóhoz.
- A `type()` segítségével írasd ki a `total_savings` eredményül kapott típusát.

`@hint`
- Rendeld hozzá a `savings + new_savings` kifejezést egy új, `total_savings` nevű változóhoz.
- Egy `x` változó típusának kiírásához használd a `print(type(x))` parancsot.

`@sample_code`
```{python}
savings = 100
new_savings = 40

# Calculate total_savings using savings and new_savings
____
print(total_savings)

# Print the type of total_savings
print(____)
```

`@solution`
```{python}
savings = 100
new_savings = 40

# Calculate total_savings using savings and new_savings
total_savings = savings + new_savings
print(total_savings)

# Print the type of total_savings
print(type(total_savings))
```

`@sct`
```{python}
# predefined
msg = "Nem kell megváltoztatnia vagy eltávolítania az előre definiált változókat."

Ex().multi(
    check_object('savings', missing_msg=msg).has_equal_value(incorrect_msg=msg),
    check_object('new_savings', missing_msg=msg).has_equal_value(incorrect_msg=msg)
)

Ex().multi(
    check_object("total_savings").has_equal_value(incorrect_msg="Adja össze a `savings` és `new_savings` változókat a `total_savings` változó létrehozásához."),
    has_printout(1, not_printed_msg = "__JINJA__:Használja a `{{sol_call}}` parancsot a `total_savings` típusának kiírásához.")
)
```

***

```yaml
type: NormalExercise
key: f54fbf9bd9
xp: 50
```

`@instructions`
- Számítsd ki az `intro` és `intro` összegét, és rendeld az eredményt a `doubleintro` változóhoz.
- Írasd ki a `doubleintro` értékét. Erre számítottál?

`@hint`
- Rendeld hozzá az `intro + intro` kifejezést egy új, `doubleintro` nevű változóhoz.
- Egy `x` változó kiírásához írd be a `print(x)` parancsot a szkriptbe.

`@sample_code`
```{python}
intro = "Hello! How are you?"

# Assign sum of intro and intro to doubleintro
____

# Print out doubleintro
print(____)
```

`@solution`
```{python}
intro = "Hello! How are you?"

# Assign sum of intro and intro to doubleintro
doubleintro = intro + intro

# Print out doubleintro
print(doubleintro)
```

`@sct`
```{python}
# predefined
msg = "Nem kell megváltoztatnia vagy eltávolítania az előre definiált változókat."

Ex().check_object('intro', missing_msg=msg).has_equal_value(incorrect_msg=msg)

Ex().multi(
    check_object("doubleintro").has_equal_value(incorrect_msg  = "Eltárolta az `intro + intro` eredményét a `doubleintro` változóban?"),
    has_printout(0, not_printed_msg = "Ne felejtse el kiíratni a `doubleintro` változót.")
)

success_msg("Szép! Figyelje meg, hogy az `intro + intro` hogyan illeszti össze a `\"Hello! How are you?\"` és a `\"Hello! How are you?\"` szövegeket.")
```
