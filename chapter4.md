---
title_meta: 4. fejezet
title: NumPy
description: >-
  A NumPy egy alapvető Python-csomag, amellyel hatékonyan végezhetsz
  adattudományi munkát. Megismerkedsz a NumPy-tömb erőteljes eszközeivel, és
  belevágsz az adatfeltárásba.
attachments:
  slides_link: 'https://projector-video-pdf-converter.datacamp.com/735/chapter4.pdf'
lessons:
  - nb_of_exercises: 5
    title: NumPy
  - nb_of_exercises: 5
    title: 2D NumPy-tömbök
  - nb_of_exercises: 3
    title: 'NumPy: alapvető statisztika'
---

## NumPy

```yaml
type: VideoExercise
key: f4545baa53
xp: 50
```

`@projector_key`
a0487c26210f6b71ea98f917734cea3a

---

## Az első NumPy-tömböd

```yaml
type: NormalExercise
key: 84cab9d170
lang: python
xp: 100
skills:
  - 2
```

Most belevágunk a baseball világába. Közben megismerkedsz a `numpy` alapjaival, amely egy hatékony csomag az adattudományi munkához.

A Python-szkriptben már létrehoztunk egy `baseball` nevű listát, amely néhány baseballjátékos magasságát tartalmazza centiméterben. Ki tudod egészíteni a kódot úgy, hogy létrehozz belőle egy `numpy` tömböt?

`@instructions`
- Importáld a `numpy` csomagot `np` néven, hogy a `numpy`-ra `np`-ként hivatkozhass.
- Hozz létre egy `numpy` tömböt a `baseball` listából az `np.array()` segítségével. Nevezd el ezt a tömböt `np_baseball`-nak.
- Írasd ki az `np_baseball` típusát, hogy ellenőrizd, jól csináltad-e.

`@hint`
- Az `import numpy as np` megoldja a feladatot. Ezután `np.fun_name()` formában hívhatod meg a `numpy` függvényeit.
- A `np.array()` bemeneteként adja meg a `baseball` listát. A függvényhívás eredményét rendeld hozzá az `np_baseball` nevű változóhoz.
- Egy `x` változó típusának kiíratásához egyszerűen írd be: `print(type(x))`.

`@pre_exercise_code`
```{python}
import numpy as np
```

`@sample_code`
```{python}
# Import the numpy package as np


baseball = [180, 215, 210, 210, 188, 176, 209, 200]

# Create a numpy array from baseball: np_baseball


# Print out type of np_baseball

```

`@solution`
```{python}
# Import the numpy package as np
import numpy as np

baseball = [180, 215, 210, 210, 188, 176, 209, 200]

# Create a NumPy array from baseball: np_baseball
np_baseball = np.array(baseball)

# Print out type of np_baseball
print(type(np_baseball))
```

`@sct`
```{python}
predef_msg = "Nem kell megváltoztatnia vagy eltávolítania az előre definiált változókat."
Ex().has_import("numpy")
Ex().check_correct(
  check_object("np_baseball"),
  multi(
    check_object("baseball", missing_msg=predef_msg).has_equal_value(incorrect_msg=predef_msg),
    check_function("numpy.array").check_args(0).has_equal_ast()
  )
)

Ex().has_printout(0)
success_msg("Szép munka!")
```

---

## Baseballjátékosok magassága

```yaml
type: NormalExercise
key: e7e25a89ea
lang: python
xp: 100
skills:
  - 2
```

Nagy baseballrajongó vagy. Elhatározod, hogy felhívod az MLB-t (Major League Baseball), és érdeklődsz a legfontosabb játékosok testmagasságára vonatkozó statisztikák után. Ők át is küldenek egy adatsort több mint ezer játékosról, amely egy hagyományos Python-listában, a `height_in`-ben van tárolva. A magasság hüvelykben van megadva. El tudod készíteni belőle a `numpy` tömböt, és át tudod váltani az értékeket méterre?

A `height_in` már rendelkezésre áll, és a `numpy` csomag is be van töltve, szóval rögtön neki is láthatsz (forrás: stat.ucla.edu).

`@instructions`
- Hozz létre egy `numpy` tömböt a `height_in`-ből. Nevezd el ezt az új tömböt `np_height_in`-nek.
- Írasd ki a `np_height_in` tömböt.
- Szorozd meg a `np_height_in`-t `0.0254`-del, hogy a magasságértékeket hüvelykről méterre váltsd. Az új értékeket tárold egy új tömbben, `np_height_m` néven.
- Írasd ki a `np_height_m` tömböt, és ellenőrizd, hogy az eredmény értelmesnek tűnik-e.

`@hint`
- Használd a `np.array()` függvényt, és add át neki a `height` listát. Az eredményt tárold a `np_height_in` változóban.
- Egy `x` változó kiírásához írd be a `print(x)` parancsot a Python-szkriptbe.
- Végezd el a számítást úgy, mintha a `np_height_in` egyetlen szám lenne: a `np_height_in * conversion_factor` a válasz része.
- Egy `x` változó kiírásához írd be a `print(x)` parancsot a Python-szkriptbe.

`@pre_exercise_code`
```{python}
import pandas as pd
mlb = pd.read_csv("https://assets.datacamp.com/course/intro_to_python/baseball.csv")
height_in = mlb['Height'].tolist()
import numpy as np
```

`@sample_code`
```{python}
# Import numpy
import numpy as np

# Create a numpy array from height_in: np_height_in


# Print out np_height_in


# Convert np_height_in to m: np_height_m


# Print np_height_m

```

`@solution`
```{python}
# Import numpy
import numpy as np

# Create a numpy array from height_in: np_height_in
np_height_in = np.array(height_in)

# Print out np_height_in
print(np_height_in)

# Convert np_height_in to m: np_height_m
np_height_m = np_height_in * 0.0254

# Print np_height_m
print(np_height_m)
```

`@sct`
```{python}
Ex().has_import("numpy", same_as = False)

Ex().check_correct(
  has_printout(0),
  check_correct(
    check_object('np_height_in').has_equal_value(),
    check_function('numpy.array').check_args(0).has_equal_ast()
  )
)

Ex().check_correct(
  has_printout(1),
  check_object("np_height_m").has_equal_value(incorrect_msg = "Használja a `np_height_in * 0.0254` kifejezést a `np_height_m` kiszámításához.")
)

success_msg("Szép munka! Egy szempillantás alatt a `numpy` elvégzi a szorzásokat több mint 1000 magasságmérésen.")
```

---

## NumPy mellékhatások

```yaml
type: MultipleChoiceExercise
key: 3662ff6637
lang: python
xp: 50
skills:
  - 2
```

A `numpy` kiválóan alkalmas vektoros műveletek elvégzésére. Ha azonban összehasonlítod a működését a hagyományos Python-listákéval, néhány dolog eltér.

Egyrészt a `numpy` tömbök nem tartalmazhatnak különböző típusú elemeket. Ha kevered a típusokat, például a logikai és egész értékeket, a `numpy` automatikusan közös típusra konvertálja őket. A `True` és `False` logikai értékeket számokkal kombinálva 1-ként és 0-ként kezeli, így a tömb egészekből álló tömbbé válik.

Másrészt a megszokott aritmetikai operátorok, mint például a `+`, `-`, `*` és `/`, mást jelentenek a hagyományos Python-listák és a `numpy` tömbök esetében.

Válaszd ki azt a kódot, amely a következő kimenetet eredményezi:

```
np.array([True, 1, 2]) + np.array([3, 4, False])
```

A `numpy` csomag már importálva van `np` néven. Az egyes lehetőségeket az IPython Shellben futtatva megnézheted a kimenetet.

`@possible_answers`
- `np.array([True, 1, 2, 3, 4, False])`
- `np.array([4, 3, 0]) + np.array([0, 2, 2])`
- `np.array([1, 1, 2]) + np.array([3, 4, -1])`
- `np.array([0, 1, 2, 3, 4, 5])`

`@hint`
- Másold ki a különböző kódrészleteket, és illeszd be őket az IPython Shellbe. Nyomj entert a kód futtatásához, és nézd meg, melyik kimenet egyezik a `np.array([True, 1, 2]) + np.array([3, 4, False])` által generálttal.

`@pre_exercise_code`
```{python}
import numpy as np
```

`@sct`
```{python}
msg1 = msg3 = msg4 = "Helytelen. Próbálja ki a különböző kódrészleteket, és nézze meg, melyik egyezik a célként megadott kódrészlettel."
msg2 = "Szép munka! A `True` 1-re, a `False` pedig 0-ra lesz konvertálva."
Ex().has_chosen(2, [msg1, msg2, msg3, msg4])
```

---

## NumPy tömbök részhalmazainak kiválasztása

```yaml
type: NormalExercise
key: fcb2a9007b
lang: python
xp: 100
skills:
  - 2
```

A részhalmaz-kiválasztás (a szögletes zárójeles jelölés listákon vagy tömbökön) listák és tömbök esetén is pontosan ugyanúgy működik.

Ebben a gyakorlatban már be van töltve két lista, a `height_in` és a `weight_lb`, amelyek az MLB-játékosok magasságát és testsúlyát tartalmazzák hagyományos listaként. Emellett két `numpy` tömb, a `np_weight_lb` és a `np_height_in` is elő van készítve neked.

`@instructions`
- Válaszd ki a `np_weight_lb` 50. indexű elemét, és írasd ki.
- Írasd ki a `np_height_in` egy résztömbjét, amely a 100. indextől a 110. indexig **(bezárólag)** tartalmazza az elemeket.

`@hint`
- Ügyelj arra, hogy a kiválasztási műveletek köré egy `print()` hívást illessz.
- Használd a `[100:111]`-et, hogy megkapd a 100. indextől a 110. indexig (bezárólag) terjedő elemeket.

`@pre_exercise_code`
```{python}
import pandas as pd
mlb = pd.read_csv("https://assets.datacamp.com/course/intro_to_python/baseball.csv")
height_in = mlb['Height'].tolist()
weight_lb = mlb['Weight'].tolist()
```

`@sample_code`
```{python}
import numpy as np

np_weight_lb = np.array(weight_lb)
np_height_in = np.array(height_in)

# Print out the weight at index 50


# Print out sub-array of np_height_in: index 100 up to and including index 110

```

`@solution`
```{python}
import numpy as np

np_weight_lb = np.array(weight_lb)
np_height_in = np.array(height_in)

# Print out the weight at index 50
print(np_weight_lb[50])

# Print out sub-array of np_height_in: index 100 up to and including index 110
print(np_height_in[100:111])
```

`@sct`
```{python}
Ex().has_import("numpy", same_as=False)
msg = "Nem szükséges megváltoztatnia vagy eltávolítania az előre definiált változókat."
Ex().multi(
    check_object("np_height_in", missing_msg=msg).has_equal_value(incorrect_msg = msg),
    check_object("np_weight_lb", missing_msg=msg).has_equal_value(incorrect_msg = msg)
)

Ex().has_printout(0)
Ex().has_printout(1)

success_msg("Szép munka! Itt az ideje, hogy valami újat tanuljon: 2D NumPy tömbök!")
```

---

## 2D NumPy-tömbök

```yaml
type: VideoExercise
key: 1241efac7a
xp: 50
```

`@projector_key`
ae3238dcc7feb9adecfee0c395fc8dc8

---

## Az első 2D NumPy tömböd

```yaml
type: NormalExercise
key: 5cb045bb13
lang: python
xp: 100
skills:
  - 2
```

Mielőtt nekikezdenénk a valódi MLB-adatoknak, próbáljunk meg létrehozni egy 2D `numpy` tömböt egy kis listákból álló listából.

Ebben a gyakorlatban a `baseball` egy listákból álló lista. A fő lista 4 elemet tartalmaz. Ezek mindegyike egy-egy lista, amely 4 baseballjátékos magasságát és súlyát tartalmazza, ebben a sorrendben. A `baseball` már elő van készítve a szkriptben.

`@instructions`
- Használd a `np.array()` függvényt, hogy létrehozz egy 2D `numpy` tömböt a `baseball`-ból. Nevezd el `np_baseball`-nak.
- Írasd ki az `np_baseball` típusát.
- Írasd ki az `np_baseball` `shape` attribútumát. Használd az `np_baseball.shape`-et.

`@hint`
- A `baseball` már elő van készítve a szkriptben. Hívd meg rá a `np.array()` függvényt, és az eredményül kapott 2D `numpy` tömböt tárold az `np_baseball` változóban.
- A második utasításhoz használd a `print()`-et a `type()`-pal együtt.
- Az `np_baseball.shape` megadja az `np_baseball` dimenzióit. Ne felejtsd el `print()`-be csomagolni.

`@pre_exercise_code`
```{python}

```

`@sample_code`
```{python}
import numpy as np

baseball = [[180, 78.4],
            [215, 102.7],
            [210, 98.5],
            [188, 75.2]]

# Create a 2D numpy array from baseball: np_baseball


# Print out the type of np_baseball


# Print out the shape of np_baseball

```

`@solution`
```{python}
import numpy as np

baseball = [[180, 78.4],
            [215, 102.7],
            [210, 98.5],
            [188, 75.2]]

# Create a 2D numpy array from baseball: np_baseball
np_baseball = np.array(baseball)

# Print out the type of np_baseball
print(type(np_baseball))

# Print out the shape of np_baseball
print(np_baseball.shape)
```

`@sct`
```{python}
msg = "Nem kell megváltoztatnia vagy eltávolítania az előre definiált változókat."
Ex().check_object("baseball", missing_msg=msg).has_equal_value(incorrect_msg = msg)
Ex().has_import("numpy", same_as = False)

Ex().check_correct(
    multi(
        has_printout(0),
        has_printout(1)
    ),
    check_correct(
        check_object('np_baseball').has_equal_value(),
        check_function('numpy.array').check_args(0).has_equal_ast()
    )
)

success_msg("Nagyszerű! Most már készen áll arra, hogy az MLB tényleges adatait egy 2D `numpy` tömbbé alakítsa!")
```

---

## Baseballadatok 2D formában

```yaml
type: NormalExercise
key: 5df25d0b7b
lang: python
xp: 100
skills:
  - 2
```

Rájössz, hogy jobban megéri ezt az információt egy 2D `numpy` tömbbé átalakítani.

Adott egy listákból álló Python-lista. Ebben a listák listájában minden egyes allista egy adott baseballjátékos magasságát és testsúlyát tartalmazza. Ennek a listának a neve `baseball`, és már be van töltve neked (bár nem látod).

Tárold az adatokat 2D tömbként, hogy kihasználhasd a `numpy` extra funkcióit.

`@instructions`
- Hozz létre egy 2D `numpy` tömböt a `baseball`-ból az `np.array()` használatával. Nevezd el `np_baseball`-nak.
- Írasd ki az `np_baseball` `shape` attribútumát.

`@hint`
- A `baseball` már elérhető a Python-környezetben. Hívd meg rá az `np.array()` függvényt, és tárold a kapott 2D `numpy` tömböt az `np_baseball` változóban.
- Az `np_baseball.shape` megadja az `np_baseball` dimenzióit. Ne felejtsd el `print()`-be csomagolni.

`@pre_exercise_code`
```{python}
import pandas as pd
baseball = pd.read_csv("https://assets.datacamp.com/course/intro_to_python/baseball.csv")[['Height', 'Weight']].to_numpy().tolist()
import numpy as np
```

`@sample_code`
```{python}
import numpy as np

# Create a 2D numpy array from baseball: np_baseball
np_baseball = 

# Print out the shape of np_baseball

```

`@solution`
```{python}
import numpy as np

# Create a 2D numpy array from baseball: np_baseball
np_baseball = np.array(baseball)

# Print out the shape of np_baseball
print(np_baseball.shape)
```

`@sct`
```{python}
Ex().has_import("numpy", same_as = False)

Ex().check_correct(
    has_printout(0),
    check_correct(
        check_object('np_baseball').has_equal_value(),
        check_function('numpy.array').check_args(0).has_equal_ast()
    )
)

success_msg("Szuper! Itt az ideje megmutatni néhány ütős funkciót a többdimenziós `numpy` tömbökkel kapcsolatban!")
```

---

## Kétdimenziós NumPy tömbök részhalmazainak kiválasztása

```yaml
type: NormalExercise
key: aeca4977f0
lang: python
xp: 100
skills:
  - 2
```

Ha a kétdimenziós `numpy` tömböd szabályos szerkezetű, vagyis minden sor és oszlop ugyanannyi értéket tartalmaz, akkor a bonyolultabb részhalmaz-kiválasztási módszerek is nagyon egyszerűvé válnak. Nézd meg az alábbi kódot, amelyben az `"a"` és `"c"` elemeket emeljük ki egy listákból álló listából.

```
# numpy
import numpy as np
np_x = np.array(x)
np_x[:, 0]
```

A vessző előtti indexek a sorokra, a vessző utáni indexek pedig az oszlopokra vonatkoznak. A `:` jel a szeletelést jelöli; ebben a példában azt jelenti, hogy a Python az összes sort vegye figyelembe.

`@instructions`
- Írasd ki a `np_baseball` 50. sorát.
- Hozz létre egy új, `np_weight_lb` nevű változót, amely a `np_baseball` teljes második oszlopát tartalmazza.
- Válaszd ki a 124. baseballjátékos magasságát (első oszlop) a `np_baseball`-ban, és írasd ki.

`@hint`
- Az első feladatban a 49-es sorindexre lesz szükséged! Pontosabban a `[49, :]` kifejezést kell használnod.
- A teljes második oszlop kiválasztásához a `[:, 1]` kifejezésre lesz szükséged.
- Az utolsó feladatnál használd a `[123, 0]` kifejezést; és ne felejtsd el az egészet egy `print()` utasításba foglalni.

`@pre_exercise_code`
```{python}
import pandas as pd
baseball = pd.read_csv("https://assets.datacamp.com/course/intro_to_python/baseball.csv")[['Height', 'Weight']].to_numpy().tolist()
import numpy as np
```

`@sample_code`
```{python}
import numpy as np

np_baseball = np.array(baseball)

# Print out the 50th row of np_baseball


# Select the entire second column of np_baseball: np_weight_lb


# Print out height of 124th player

```

`@solution`
```{python}
import numpy as np

np_baseball = np.array(baseball)

# Print out the 50th row of np_baseball
print(np_baseball[49,:])

# Select the entire second column of np_baseball: np_weight_lb
np_weight_lb = np_baseball[:,1]

# Print out height of 124th player
print(np_baseball[123, 0])
```

`@sct`
```{python}
msg = "Nem kell megváltoztatnia vagy eltávolítania az előre definiált változókat."
Ex().multi(
    has_import("numpy", same_as = False),
    check_object("np_baseball", missing_msg=msg).has_equal_value(incorrect_msg = msg)
)

Ex().has_printout(0)

Ex().check_object('np_weight_lb').has_equal_value(incorrect_msg = "A `np_baseball[:,1]` segítségével definiálhatja a `np_weight_lb` változót. Ez kiválasztja a teljes első oszlopot.")

Ex().has_printout(1)

success_msg("Ez nagyon jól megy!")
```

---

## 2D aritmetika

```yaml
type: NormalExercise
key: 1c2378b677
lang: python
xp: 100
skills:
  - 2
```

A 2D `numpy` tömbök elemenként végzik a számításokat, csakúgy, mint a `numpy` tömbök.

Az `np_baseball` már meg van írva neked; ismét egy 2D `numpy` tömb, amely 3 oszlopot tartalmaz: testmagasság (hüvelykben), testsúly (fontban) és életkor (évben). A `baseball` normál listák listájaként érhető el, az `updated` pedig 2D `numpy` tömbként.

`@instructions`
- Sikerült megszerezned az összes baseballjátékos testmagasságában, testsúlyában és életkorában bekövetkezett változásokat. Ezek egy 2D `numpy` tömbként, `updated` néven érhetők el. Add össze az `np_baseball`-t és az `updated`-et, majd írasd ki az eredményt.
- Szeretnéd a testmagasság és a testsúly mértékegységét metrikus rendszerre (méterre, illetve kilogrammra) átváltani. Első lépésként hozz létre egy `numpy` tömböt három értékkel: `0.0254`, `0.453592` és `1`. Nevezd el ezt a tömböt `conversion`-nek.
- Szorozd meg az `np_baseball`-t a `conversion`-nel, majd írasd ki az eredményt.

`@hint`
- Az `np_baseball + updated` elemenkénti összeadást végez a két `numpy` tömbön.
- Hozz létre egy `numpy` tömböt a `np.array()` segítségével; a bemenet egy normál Python lista három elemmel.
- Az `np_baseball * conversion` minden további nélkül működni fog. Próbáld ki! Ne felejtsd el egy `print()` hívásba csomagolni.

`@pre_exercise_code`
```{python}
import pandas as pd
import numpy as np
baseball = pd.read_csv("https://assets.datacamp.com/course/intro_to_python/baseball.csv")[['Height', 'Weight', 'Age']].to_numpy().tolist()
n = len(baseball)
updated = np.array(pd.read_csv("https://assets.datacamp.com/course/intro_to_python/update.csv", header = None))
import numpy as np
```

`@sample_code`
```{python}
import numpy as np

np_baseball = np.array(baseball)

# Print out addition of np_baseball and updated


# Create numpy array: conversion


# Print out product of np_baseball and conversion

```

`@solution`
```{python}
import numpy as np

np_baseball = np.array(baseball)

# Print out addition of np_baseball and updated
print(np_baseball + updated)

# Create numpy array: conversion
conversion = np.array([0.0254, 0.453592, 1])

# Print out product of np_baseball and conversion
print(np_baseball * conversion)
```

`@sct`
```{python}
Ex().has_import("numpy")

msg = "Nem kell megváltoztatnia vagy eltávolítania az előre definiált változókat."
Ex().check_object("np_baseball", missing_msg=msg).has_equal_value(incorrect_msg = msg)

Ex().has_printout(0)

Ex().check_correct(
    has_printout(1),
    check_correct(
        check_object('conversion').has_equal_value(),
        check_function('numpy.array', index = 1).check_args(0).has_equal_value()
    )    
)

success_msg("Szép munka! Figyelje meg, hogy milyen kevés kóddal meg tudja változtatni az összes értéket a `numpy` adatszerkezetében egy nagyon specifikus módon. Ez nagyon hasznos lesz az Ön jövőbeli adatkutatói pályafutása során!")
```

---

## NumPy: alapstatisztika

```yaml
type: VideoExercise
key: 287995e488
xp: 50
```

`@projector_key`
34495ba457d74296794d2a122c9b6e19

---

## Átlag kontra medián

```yaml
type: NormalExercise
key: 509c588eb6
lang: python
xp: 100
skills:
  - 2
```

Most már tudod, hogyan használhatod a `numpy` függvényeit ahhoz, hogy jobban megismerd az adataidat.

A baseballos adatok egy 2D `numpy` tömbként állnak rendelkezésre, 3 oszloppal (magasság, testsúly, kor) és 1015 sorral. Ennek a `numpy` tömbnek a neve `np_baseball`. Az adatok átrendezése után azonban azt veszed észre, hogy néhány magasságérték szokatlanul magas. Kövesd az utasításokat, és derítsd ki, melyik összesítő statisztika a legalkalmasabb, ha úgynevezett _kiugró értékekkel_ van dolgod. Az `np_baseball` elérhető.

`@instructions`
- Hozz létre egy `np_height_in` nevű `numpy` tömböt, amely megegyezik az `np_baseball` első oszlopával.
- Írasd ki az `np_height_in` átlagát.
- Írasd ki az `np_height_in` mediánját.

`@hint`
- Használj 2D `numpy` részhalmaz-kijelölést: a `[:,0]` a megoldás egy része.
- Ha a `numpy`-t `np` néven importáltad, a `np.mean()` függvénnyel kiszámíthatod egy NumPy-tömb átlagát. Ne felejts el egy `print()` hívást is beilleszteni.
- Az utolsó utasításhoz használd a `np.median()` függvényt.

`@pre_exercise_code`
```{python}
import pandas as pd
np_baseball = pd.read_csv("https://assets.datacamp.com/course/intro_to_python/baseball.csv")[['Height', 'Weight', 'Age']].to_numpy()
np_baseball[slice(0, 1015, 50), 0] = np_baseball[slice(0, 1015, 50), 0]*1000
import numpy as np
```

`@sample_code`
```{python}
import numpy as np

# Create np_height_in from np_baseball


# Print out the mean of np_height_in


# Print out the median of np_height_in

```

`@solution`
```{python}
import numpy as np

# Create np_height_in from np_baseball
np_height_in = np_baseball[:,0]

# Print out the mean of np_height_in
print(np.mean(np_height_in))

# Print out the median of np_height_in
print(np.median(np_height_in))
```

`@sct`
```{python}
Ex().has_import("numpy", same_as = False)

Ex().check_object("np_height_in").has_equal_value(incorrect_msg = "A `np_baseball[:,0]` kifejezéssel kiválaszthatja az első oszlopot a(z) `np_baseball` tömbből"),

Ex().check_correct(
    has_printout(0),
    check_function('numpy.mean').has_equal_value()
)

Ex().check_correct(
    has_printout(1),
    check_function('numpy.median').has_equal_value()
)

success_msg("Egy 1586 hüvelykes átlagos magasság nem hangzik túl helyesnek, igaz? A medián értéket azonban nem befolyásolják a kiugró értékek: a 74 hüvelyk tökéletesen logikus. Mindig jó ötlet megvizsgálni mind a mediánt, mind az átlagot, hogy képet kapjunk a teljes adathalmaz eloszlásáról.")
```

---

## Fedezd fel a baseballadatokat

```yaml
type: NormalExercise
key: '4409948807'
lang: python
xp: 100
skills:
  - 2
```

Mivel az átlag és a medián annyira eltér egymástól, úgy döntesz, panaszt teszel az MLB-nél. Megtalálják a hibát, és elküldik neked a javított adatokat. Ezek ismét egy kétdimenziós NumPy-tömbként, `np_baseball` néven érhetők el, három oszloppal.

A szerkesztőben lévő Python-szkript már tartalmazza a kódot, amely a különböző összegző statisztikákról informatív üzeneteket ír ki, a `numpy` pedig már be van töltve `np` néven. Be tudod fejezni a feladatot? A(z) `np_baseball` elérhető.

`@instructions`
- Az átlagos magasság kiíratásához szükséges kód már megtalálható. Egészítsd ki a kódot a medián magassághoz is.
- Használd a(z) `np.std()` függvényt a(z) `np_baseball` első oszlopán, hogy kiszámold a(z) `stddev` értékét. 
- Vajon a nagyobb termetű játékosok hajlamosak nehezebbnek lenni? Használd a(z) `np.corrcoef()` függvényt, hogy a(z) `np_baseball` első és második oszlopa közötti korrelációt a(z) `corr` változóban tárold.

`@hint`
- A medián kiszámításához használd a(z) `np.median()` függvényt. Ügyelj rá, hogy előbb a megfelelő oszlopot válaszd ki!
- A szórás kiszámításakor a(z) `np.std()` függvénnyel ugyanazt az oszlopot vedd alapul.
- Az első és második oszlop kiválasztásához használd a(z) `np_baseball[:, 0]` és `np_baseball[:, 1]` kifejezéseket; ezek lesznek a(z) `np.corrcoef()` bemenetei.

`@pre_exercise_code`
```{python}
import pandas as pd
np_baseball = pd.read_csv("https://assets.datacamp.com/course/intro_to_python/baseball.csv")[['Height', 'Weight', 'Age']].to_numpy()
import numpy as np
```

`@sample_code`
```{python}
avg = np.mean(np_baseball[:,0])
print("Average: " + str(avg))

# Print median height
med = ____
print("Median: " + str(med))

# Print out the standard deviation on height
stddev = ____
print("Standard Deviation: " + str(stddev))

# Print out correlation between first and second column
corr = ____
print("Correlation: " + str(corr))
```

`@solution`
```{python}
avg = np.mean(np_baseball[:,0])
print("Average: " + str(avg))

# Print median height
med = np.median(np_baseball[:,0])
print("Median: " + str(med))

# Print out the standard deviation on height
stddev = np.std(np_baseball[:,0])
print("Standard Deviation: " + str(stddev))

# Print out correlation between first and second column
corr = np.corrcoef(np_baseball[:,0], np_baseball[:,1])
print("Correlation: " + str(corr))
```

`@sct`
```{python}
msg = "Ne változtassa meg vagy távolítsa el az előre definiált `avg` változót."
Ex().check_object("avg", missing_msg=msg).has_equal_value(incorrect_msg=msg)

missing = "Használta a `np.median()` függvényt a medián kiszámításához?"
incorrect = "A `med` kiszámításához adja át a `np_baseball` első oszlopát a `numpy.median()` függvénynek. A `np.mean()` példája megmutatja, hogyan kell ezt megtenni."
Ex().check_correct(
  check_object("med").has_equal_value(),
  check_function("numpy.median", index=0, missing_msg=missing).check_args(0).has_equal_value(incorrect_msg=incorrect)
)

missing = "Használta a `np.std()` függvényt a szórás kiszámításához?"
incorrect = "A `stddev` kiszámításához adja át a `np_baseball` első oszlopát a `numpy.std()` függvénynek. A `np.mean()` példája megmutatja, hogyan kell ezt megtenni."
Ex().check_correct(
  check_object("stddev").has_equal_value(),
  check_function("numpy.std", index=0, missing_msg=missing).check_args(0).has_equal_value(incorrect_msg=incorrect)
)

missing = "Használta a `np.corrcoef()` függvényt a korreláció kiszámításához?"
incorrect1 = "A `corr` kiszámításához a `np.corrcoef()` első argumentumának a `np_baseball` első oszlopának kell lennie, hasonlóan ahhoz, ahogyan korábban is tette."
incorrect2 = "A `corr` kiszámításához a `np.corrcoef()` második argumentumának a `np_baseball` második oszlopának kell lennie. A `[:,0]` helyett ezúttal használja a `[:,1]`-et."
Ex().check_correct(
  check_object("corr").has_equal_value(),
  check_function("numpy.corrcoef", index=0, missing_msg=missing).multi(
    check_args(0, missing_msg=incorrect1).has_equal_value(incorrect_msg=incorrect1),
    check_args(1, missing_msg=incorrect2).has_equal_value(incorrect_msg=incorrect2)
  )
)

success_msg("Szép munka! Szilárd alapokat rakott le – most itt az ideje, hogy minden újonnan megszerzett adattudományi készségét felhasználja további kihívások megoldásához, és hatást gyakoroljon.")
```
