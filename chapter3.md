---
title_meta: 3. fejezet
title: Függvények és csomagok
description: >-
  Megtanulod, hogyan használj függvényeket, metódusokat és csomagokat, hogy
  hatékonyan kiaknázhasd a kiváló Python-fejlesztők által megírt kódot. A cél
  az, hogy kevesebb kóddal is megoldhasd a kihívást jelentő feladatokat!
attachments:
  slides_link: 'https://projector-video-pdf-converter.datacamp.com/735/chapter3.pdf'
lessons:
  - nb_of_exercises: 4
    title: Függvények
  - nb_of_exercises: 4
    title: Metódusok
  - nb_of_exercises: 4
    title: Csomagok
---

## Függvények

```yaml
type: VideoExercise
key: 5c5f365930
xp: 50
```

`@projector_key`
1204d914b0e53100529827e07441ee6c

---

## Ismerős függvények

```yaml
type: NormalExercise
key: c422ee929b
lang: python
xp: 100
skills:
  - 2
```

A Python eleve rengeteg beépített függvényt kínál, amelyek megkönnyítik az adatelemzők dolgát. Már két ilyen függvényt ismersz: a `print()` és a `type()` függvényt. Emellett léteznek olyan függvények is, mint a `str()`, az `int()`, a `bool()` és a `float()`, amelyekkel adattípusok között válthatsz. Ezekről [itt](https://docs.python.org/3/library/functions.html) olvashatsz bővebben. Ezek is beépített függvények.

Egy függvényt nagyon egyszerű meghívni. Ha szeretnéd lekérni a `3.0` típusát, és az eredményt egy új változóban, `result` néven eltárolni, ezt írhatod:

```
result = type(3.0)
```

`@instructions`
- Használd a `print()` függvényt a `type()` függvénnyel együtt, hogy kiírasd a `var1` típusát.
- Használd a `len()` függvényt, hogy lekérd a `var1` [lista hosszát](https://docs.python.org/3/library/functions.html#len). Csomagold a `print()` függvénybe, hogy rögtön ki is írasd.
- Használd az `int()` függvényt, hogy [egész számmá](https://docs.python.org/3/library/functions.html#int) alakítsd a `var2`-t. Az eredményt tárold el `out2` néven.

`@hint`
- Hívd meg a `type()` függvényt így: `type(var1)`.
- Hívd meg a `print()` függvényt úgy, ahogy már korábban is sokszor tetted. Egyszerűen tedd a kinyomtatni kívánt változót a zárójelbe.
- Az `int(x)` egész számmá alakítja `x`-et.

`@pre_exercise_code`
```{python}

```

`@sample_code`
```{python}
# Create variables var1 and var2
var1 = [1, 2, 3, 4]
var2 = True

# Print out type of var1
____

# Print out length of var1
____

# Convert var2 to an integer: out2
out2 = ____
```

`@solution`
```{python}
# Create variables var1 and var2
var1 = [1, 2, 3, 4]
var2 = True

# Print out type of var1
print(type(var1))

# Print out length of var1
print(len(var1))

# Convert var2 to an integer: out2
out2 = int(var2)
```

`@sct`
```{python}
msg = "Az előre definiált változókat nem kell megváltoztatnia vagy eltávolítania."
Ex().check_object("var1", missing_msg=msg).has_equal_value(incorrect_msg=msg)
Ex().check_object("var2", missing_msg=msg).has_equal_value(incorrect_msg=msg)

patt = "__JINJA__:Ügyeljen arra, hogy a `{{sol_call}}` segítségével kiírja a `var1` %s értékét."
Ex().has_printout(0, not_printed_msg = patt % 'type')
Ex().has_printout(1, not_printed_msg = patt % 'length')

int_miss_msg = "Használta az `int()` függvényt, hogy egész számmá alakítsa a `var2`-t?"
int_incorr_msg = "Átadta a `var2`-t az `int()` függvénynek?"
Ex().check_correct(
  check_object("out2").has_equal_value(incorrect_msg="Helyesen hívta meg az `int()` függvényt; most ügyeljen arra, hogy a hívás eredményét hozzárendelje az `out2` változóhoz."),
  check_function("int", missing_msg=int_miss_msg).has_equal_value(incorrect_msg=int_incorr_msg)
)
success_msg("Szép munka! A `len()` függvény rendkívül hasznos; karakterláncokon is működik, hogy megszámolja a karakterek számát!")
```

---

## Segítség!

```yaml
type: MultipleChoiceExercise
key: 679b852978
lang: python
xp: 50
skills:
  - 2
```

Előfordulhat, hogy már ismered egy Python-függvény nevét, de még mindig ki kell derítened, hogyan kell használni. Elég ironikus, de egy függvényről egy másik függvény segítségével kérhetsz információt: a `help()` függvénnyel. IPython-ban kifejezetten használhatod a `?` jelet is a függvény neve előtt.

Ha például a `max()` függvényről szeretnél segítséget kapni, az alábbi hívások egyikét használhatod:

```
help(max)
?max
```

Nyisd meg az IPython Shellben a `pow()` [dokumentációját](https://docs.python.org/3/library/functions.html#pow). Ehhez írd be, hogy `?pow` vagy `help(pow)`, majd nyomd meg az **Enter** billentyűt.

Az alábbi állítások közül melyik igaz?

`@possible_answers`
- A `pow()` három argumentumot vár: `base`, `exp` és `mod`. A `mod` nélkül a függvény hibát ad vissza.
- A `pow()` három kötelező argumentumot vár: `base`, `exp` és `None`.
- A `pow()`-hoz szükség van a `base` és az `exp` argumentumra; a `mod` opcionális.
- A `pow()` két argumentumot vár: `exp` és `mod`. Az `exp` hiánya hibát eredményez.

`@hint`
- Az opcionális argumentumokhoz `=` jellel egy alapértelmezett értéket rendelünk, amelyet a függvény akkor használ, ha az adott argumentumot nem adjuk meg.

`@pre_exercise_code`
```{python}

```

`@sct`
```{python}
msg1 = "Nem egészen. A `mod` paraméternek van egy alapértelmezett értéke, amelyet akkor használ a rendszer, ha nem ad meg értéket."
msg2 = "Helytelen. A `None` az alapértelmezett érték a `mod` argumentumhoz."
msg3 = "Kiváló! A `help()` használata segíthet megérteni a függvények működését, kihasználva azok teljes potenciálját!"
msg4 = "Helytelen. A `pow()` három argumentumot vár, amelyek közül az egyiknek van alapértelmezett értéke."
Ex().has_chosen(3, [msg1, msg2, msg3, msg4])
```

---

## Több argumentum

```yaml
type: NormalExercise
key: e30486d7c1
lang: python
xp: 100
skills:
  - 2
```

Az előző gyakorlatban a `help()` segítségével megnézted a dokumentációt, és azonosítottad az opcionális argumentumokat. Most ezt fogod felhasználni a `sorted()` függvény működésének megváltoztatására.

Nézd meg a `sorted()` [dokumentációját](https://docs.python.org/3/library/functions.html#sorted) úgy, hogy az IPython Shellbe beírod a `help(sorted)` parancsot.

Látni fogod, hogy a `sorted()` három argumentumot vár: `iterable`, `key` és `reverse`. Ebben a gyakorlatban csak az `iterable` és a `reverse` argumentumot kell megadnod, a `key`-t nem.

Már létrehoztunk neked két listát.

Össze tudod fűzni őket, és csökkenő sorrendbe tudod rendezni az eredményt?

`@instructions`
- A `+` segítségével fűzd össze a `first` és a `second` tartalmát egy új listába: `full`.
- Hívd meg a `sorted()` függvényt a `full`-on, és add meg a `reverse` argumentumot `True` értékkel. Mentsd el a rendezett listát `full_sorted` néven.
- Zárd a feladatot a `full_sorted` kiírásával.

`@hint`
- Add össze a `first` és a `second` listát, mintha két szám lenne, és az eredményt mentsd el `full` néven.
- Használd a `sorted()` függvényt két bemenettel: `full` és `reverse=True`.
- Egy változó kiírásához használd a `print()` függvényt.

`@pre_exercise_code`
```{python}

```

`@sample_code`
```{python}
# Create lists first and second
first = [11.25, 18.0, 20.0]
second = [10.75, 9.50]

# Paste together first and second: full
full = ____ + ____

# Sort full in descending order: full_sorted
full_sorted = ____

# Print out full_sorted
____
```

`@solution`
```{python}
# Create lists first and second
first = [11.25, 18.0, 20.0]
second = [10.75, 9.50]

# Paste together first and second: full
full = first + second

# Sort full in descending order: full_sorted
full_sorted = sorted(full, reverse=True)

# Print out full_sorted
print(full_sorted)
```

`@sct`
```{python}
msg = "Nem kell megváltoztatnia vagy eltávolítania a már meglévő `first` és `second` változókat."
Ex().multi(
  check_object("first", missing_msg=msg).has_equal_value(incorrect_msg=msg),
  check_object("second", missing_msg=msg).has_equal_value(incorrect_msg=msg)
)
Ex().check_correct(
  check_object("full_sorted").has_equal_value(incorrect_msg="Győződjön meg arról, hogy a `sorted()` hívás eredményét a `full_sorted` változóhoz rendeli."),
  check_function("sorted").multi(
    check_args(0).has_equal_value(),
    check_args('reverse').has_equal_value()
  )
)

success_msg("Remek! Nézze meg a Python metódusokról szóló videót.")
```

---

## Metódusok

```yaml
type: VideoExercise
key: 2b66cb66b1
xp: 50
```

`@projector_key`
8e387776f3a264a745128b68aa8d8f83

---

## String metódusok

```yaml
type: NormalExercise
key: 4039302ee0
lang: python
xp: 100
skills:
  - 2
```

A stringekhez rengeteg metódus tartozik. Kövesd figyelmesen az utasításokat, hogy felfedezz közülük néhányat! Ha részletesebben szeretnéd megismerni őket, bármikor beírhatod a `help(str)` parancsot az IPython Shellbe.

Már létrehoztunk neked egy `place` nevű stringet, amivel kísérletezhetsz.

`@instructions`
- Alkalmazd a `.upper()` [metódust](https://docs.python.org/3/library/stdtypes.html#str.upper) a `place`-en, és az eredményt tárold a `place_up` változóban! Használd a metódushívás szintaxisát, amit az előző videóban tanultál.
- Írasd ki a `place` és a `place_up` értékét! Mindkettő megváltozott?
- Írasd ki, hány `o` betű van a `place` változóban: hívd meg a `.count()` metódust a `place`-en, és add át neki az `'o'` betűt bemenetként! A `place` változóról beszélünk, nem a `"place"` szóról!

`@hint`
- A `.upper()` metódust meghívhatod a `place`-en bármilyen további bemenet nélkül.
- Egy `x` változó kiíratásához ezt írhatod: `print(x)`.
- Ügyelj arra, hogy a `place.count(____)` hívást egy `print()` függvénybe ágyazd, hogy ki is írasd az eredményt!

`@pre_exercise_code`
```{python}

```

`@sample_code`
```{python}
# string to experiment with: place
place = "poolhouse"

# Use upper() on place
place_up = 

# Print out place and place_up



# Print out the number of o's in place

```

`@solution`
```{python}
# string to experiment with: place
place = "poolhouse"

# Use upper() on place
place_up = place.upper()

# Print out place and place_up
print(place)
print(place_up)

# Print out the number of o's in place
print(place.count('o'))
```

`@sct`
```{python}
msg = "Nem kell megváltoztatnia vagy eltávolítania az előre definiált változókat."
Ex().check_object("place", missing_msg=msg).has_equal_value(incorrect_msg=msg)

patt = "Ne felejtse el kiíratni a(z) `%s` értékét."
Ex().has_printout(0, not_printed_msg=patt % "place")
Ex().check_correct(
    has_printout(1, not_printed_msg=patt % "place_up"),
    check_correct(
        check_object("place_up").has_equal_value(incorrect_msg="Rendelje hozzá a `place.upper()` hívás eredményét a `place_up` változóhoz."),
        check_function("place.upper", signature=False)
    )
)    

# check count of place
Ex().check_correct(
  has_printout(2, not_printed_msg = "Helyesen kiszámolta az 'o' betűk számát a `place` változóban; most ügyeljen arra, hogy a `place.count('o')` hívást egy `print()` függvénybe ágyazza, hogy kiírja az eredményt."),
  check_function("place.count", signature=False).check_args(0).has_equal_value()
)

success_msg("Szép munka! A kiírásokból látható, hogy az `upper()` metódus nem változtatja meg azt az objektumot, amelyen meghívásra kerül. Ez a következő gyakorlatban a listák esetében másképp lesz!")
```

---

## Listák metódusai

```yaml
type: NormalExercise
key: 0dbe8ed695
lang: python
xp: 100
skills:
  - 2
```

Nem csak a karakterláncokhoz (stringekhez) tartoznak metódusok a Pythonban. A listák, a lebegőpontos számok, az egész számok és a logikai értékek is számos hasznos metódussal rendelkeznek. Ebben a gyakorlatban a következőkkel fogsz kísérletezni:

- a `.index()`-szel, amely megadja a listában az első olyan elem indexét, amely megegyezik a bemenettel, és
- a `.count()`-tal, amely megadja, hányszor fordul elő egy elem a listában.

A ház különböző részeinek területét tartalmazó `areas` listával fogsz dolgozni.

`@instructions`
- Használd a `.index()` metódust, hogy megkapd az `areas` listában a `20.0` értékkel egyenlő elem indexét. Írd ki ezt az indexet.
- Hívd meg a `.count()` metódust az `areas` listán, hogy megtudd, hányszor fordul elő benne a `9.50` érték. Ezt a számot is egyszerűen írd ki.

`@hint`
- Az index kiírásához csomagold be az `areas.index(___)` hívást egy `print()` függvénybe.
- Ahhoz, hogy kiírd, hányszor fordul elő egy adott `x` elem a listában, csomagold be az `areas.count(___)` hívást egy `print()` függvénybe.

`@pre_exercise_code`
```{python}

```

`@sample_code`
```{python}
# Create list areas
areas = [11.25, 18.0, 20.0, 10.75, 9.50]

# Print out the index of the element 20.0


# Print out how often 9.50 appears in areas

```

`@solution`
```{python}
# Create list areas
areas = [11.25, 18.0, 20.0, 10.75, 9.50]

# Print out the index of the element 20.0
print(areas.index(20.0))

# Print out how often 9.50 appears in areas
print(areas.count(9.50))
```

`@sct`
```{python}
predef_msg = "Nem kell megváltoztatnia vagy eltávolítania az előre definiált `areas` listát."

Ex().check_object("areas", missing_msg=predef_msg).has_equal_value(incorrect_msg=predef_msg)

Ex().check_function("print", index=0).check_args(0).check_function('areas.index', signature=False).check_args(0).has_equal_value()


Ex().check_function("print", index=1).check_args(0).check_function('areas.count', signature=False).has_equal_value()

success_msg("Szép munka! Ezek olyan `list` metódusokra voltak példák, amelyek nem változtatták meg azt a listát, amelyre meghívták őket.")
```

---

## Lista metódusok (2)

```yaml
type: NormalExercise
key: 1fbeab82d0
lang: python
xp: 100
skills:
  - 2
```

A legtöbb listametódus megváltoztatja azt a listát, amelyen meghívod őket. Néhány példa:

- `.append()`, amely új elemet ad a listához, amelyen meghívod,
- `.remove()`, amely [eltávolítja](https://docs.python.org/3/library/stdtypes.html#typesseq-mutable) a lista első olyan elemét, amely megegyezik a megadott bemenettel, és
- `.reverse()`, amely [megfordítja](https://docs.python.org/3/library/stdtypes.html#typesseq-mutable) a lista elemeinek sorrendjét, amelyen meghívod.

A ház különböző részeinek területét tartalmazó listával fogsz dolgozni: `areas`.

`@instructions`
- Használd kétszer a `.append()` metódust, hogy újra hozzáadd a medenceház és a garázs méretét: `24.5`-öt és `15.45`-öt. Ügyelj arra, hogy ebben a sorrendben add hozzá őket.
- Írasd ki az `areas`-t.
- Használd a `.reverse()` metódust, hogy megfordítsd az `areas` elemeinek sorrendjét.
- Írasd ki még egyszer az `areas`-t.

`@hint`
- Az első feladathoz használd kétszer az `areas.append(___)` hívást.
- Egy `x` változó kiíratásához egyszerűen írd be: `print(x)`.
- A `.reverse()` metódushoz nincs szükség bemenetre, csak pontozott jelöléssel, üres zárójellel használd: `.reverse()`.
- Egy `x` változó kiíratásához egyszerűen írd be: `print(x)`.

`@pre_exercise_code`
```{python}

```

`@sample_code`
```{python}
# Create list areas
areas = [11.25, 18.0, 20.0, 10.75, 9.50]

# Use append twice to add poolhouse and garage size



# Print out areas


# Reverse the orders of the elements in areas


# Print out areas

```

`@solution`
```{python}
# Create list areas
areas = [11.25, 18.0, 20.0, 10.75, 9.50]

# Use append twice to add poolhouse and garage size
areas.append(24.5)
areas.append(15.45)

# Print out areas
print(areas)

# Reverse the orders of the elements in areas
areas.reverse()

# Print out areas
print(areas)
```

`@sct`
```{python}
Ex().multi(
  check_function("areas.append", index=0, signature=False).check_args(0).has_equal_value(),
  check_function("areas.append", index=1, signature=False).check_args(0).has_equal_value(),
  check_function("print", index=0).check_args(0).has_equal_ast(),
  check_function("areas.reverse", index=0, signature=False),
  check_function("print", index=1).check_args(0).has_equal_ast()
)

success_msg("Szép munka!")
```

---

## Csomagok

```yaml
type: VideoExercise
key: ab96a17c5e
xp: 50
```

`@projector_key`
cedcfb34350be8545599768f96695cdd

---

## Csomag importálása

```yaml
type: NormalExercise
key: 7432a6376f
lang: python
xp: 100
skills:
  - 2
```

Tegyük fel, hogy ki szeretnéd számítani egy kör kerületét és területét! Ezek a képletek:

$$C = 2 \pi r$$
$$A = \pi r^2 $$

Ahelyett, hogy beírnád a `pi` számértékét, használhatod a `math` csomagot, amely tartalmazza ezt a számot.

Referenciaként: a `**` a hatványozás jele. Például a `3**4` a `3` negyedik hatványát jelenti, és az eredménye `81`.

`@instructions`
- Importáld a `math` csomagot!
- A `math.pi` segítségével számítsd ki a kör kerületét, és tárold a `C` változóban!
- A `math.pi` segítségével számítsd ki a kör területét, és tárold az `A` változóban!

`@hint`
- Egyszerűen használhatod az `import math` parancsot, majd a `math.pi` segítségével hivatkozhatsz a `pi`-re.
- A `C` kiszámításához használd a feladat szövegében szereplő képletet. Használd a `*` jelet!
- Az `A` kiszámításához használd a feladat szövegében szereplő képletet. Használd a `*` és a `**` jeleket!

`@pre_exercise_code`
```{python}

```

`@sample_code`
```{python}
# Import the math package
import ____

# Calculate C
C = 2 * 0.43 * ____

# Calculate A
A = ____ * 0.43 ** 2

print("Circumference: " + str(C))
print("Area: " + str(A))
```

`@solution`
```{python}
# Import the math package
import math

# Calculate C
C = 2 * 0.43 * math.pi

# Calculate A
A = math.pi * 0.43 ** 2

print("Circumference: " + str(C))
print("Area: " + str(A))
```

`@sct`
```{python}
patt = "A(z) `%s` kiszámítása nem egészen helyes. Győződjön meg arról, hogy a `math.pi`-t használja."
Ex().multi(
  has_import('math', same_as=False),
  check_object('C').has_equal_value(incorrect_msg=patt%'C'),
  check_object('A').has_equal_value(incorrect_msg=patt%'A')
)

Ex().multi(
  has_printout(0, not_printed_msg = "__JINJA__:Hagyja meg a(z) `{{sol_call}}` kódot, hogy kiírja a kerületet."),
  has_printout(1, not_printed_msg = "__JINJA__:Hagyja meg a(z) `{{sol_call}}` kódot, hogy kiírja a területet.")
)

success_msg("Szép munka! Ha tudja, hogyan kell bánni a csomagokból származó függvényekkel, számos Python-programozó ereje áll majd a rendelkezésére!")
```

---

## Szelektív import

```yaml
type: NormalExercise
key: fe65eff50a
lang: python
xp: 100
skills:
  - 2
```

Az általános importálás, mint például az `import math`, a `math` csomag **összes** funkcióját elérhetővé teszi számodra. Ha azonban úgy döntesz, hogy egy csomagnak csak egy bizonyos részét szeretnéd használni, az importálást mindig szelektívebbé teheted:

```
from math import pi
```

Próbáld ki ugyanezt újra, de ezúttal csak a `pi`-t használd.

`@instructions`
- Végezz szelektív importálást a `math` csomagból úgy, hogy csak a `pi` függvényt importálod.
- Számítsd ki a kör kerületét a `pi` segítségével, és tárold az eredményt a `C` változóban.
- Számítsd ki a kör területét a `pi` segítségével, és tárold az eredményt az `A` változóban.

`@hint`
- A `from math import pi` paranccsal végezheted el a szelektív importálást.
- Ezután már önmagában is használhatod a `pi`-t!

`@pre_exercise_code`
```{python}

```

`@sample_code`
```{python}
# Import pi function of math package
from math import ____

# Calculate C
C = 2 * 0.43 * ____

# Calculate A
A = ____ * 0.43 ** 2

print("Circumference: " + str(C))
print("Area: " + str(A))
```

`@solution`
```{python}
# Import pi function of math package
from math import pi

# Calculate C
C = 2 * 0.43 * pi

# Calculate A
A = pi * 0.43 ** 2

print("Circumference: " + str(C))
print("Area: " + str(A))
```

`@sct`
```{python}
patt = "A(z) `%s` kiszámítása nem egészen helyes. Győződjön meg róla, hogy csak a `pi`-t használja."

Ex().has_import("math.pi", not_imported_msg = "Ügyeljen arra, hogy importálja a `pi`-t a `math` csomagból. Használja a `from ___ import ___` jelölést.",)

Ex().multi(
  check_object('C').has_equal_value(incorrect_msg=patt%'C'),
  check_object('A').has_equal_value(incorrect_msg=patt%'A')
)

Ex().multi(
  has_printout(0, not_printed_msg = "__JINJA__:Hagyja bent a `{{sol_call}}` kódot a kerület kiíratásához."),
  has_printout(1, not_printed_msg = "__JINJA__:Hagyja bent a `{{sol_call}}` kódot a terület kiíratásához.")
)

success_msg("Szép munka! Lépjen tovább a következő gyakorlatra.")
```

---

## A csomagimportálás különböző módjai

```yaml
type: MultipleChoiceExercise
key: f1b2675a2a
lang: python
xp: 50
skills:
  - 2
```

Többféle módon is importálhatsz csomagokat és modulokat Pythonban. Az import módjától függően eltérő Python-kódra lesz szükséged.

Tegyük fel, hogy a `scipy` csomag `linalg` alcsomagjában található [függvényt](https://docs.scipy.org/doc/scipy/reference/generated/scipy.linalg.inv.html), az `inv()`-et szeretnéd használni. Ezt a következőképpen szeretnéd meghívni:

```
my_inv([[1,2], [3,4]])
```

Melyik `import` utasításra lesz szükséged ahhoz, hogy a fenti kód hiba nélkül lefusson?

`@possible_answers`
- `import scipy`
- `import scipy.linalg`
- `from scipy.linalg import my_inv`
- `from scipy.linalg import inv as my_inv`

`@hint`
- Próbáld ki a különböző `import` utasításokat az IPython-shellben, és nézd meg, melyikkel fut le hibátlanul a `my_inv([[1, 2], [3, 4]])` sor. Nyomd meg az **enter** billentyűt a beírt kód futtatásához.

`@pre_exercise_code`
```{python}

```

`@sct`
```{python}
msg1 = msg2 = msg3 = "Helytelen, próbálja újra. Próbálja ki a különböző import utasításokat az IPython shellben, és nézze meg, melyik teszi lehetővé, hogy a `my_inv([[1, 2], [3, 4]])` sor hiba nélkül fusson le."
msg4 = "Helyes! Az `as` szó lehetővé teszi, hogy helyi nevet adjon az importált függvénynek: az `inv()` most már `my_inv()` néven érhető el."
Ex().has_chosen(4, [msg1, msg2, msg3, msg4])
```
