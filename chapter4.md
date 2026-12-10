---
title_meta: 4. kapitola
title: NumPy
description: >-
  NumPy je kľúčový balík Pythonu na efektívnu prácu v dátovej vede. Naučíte sa
  pracovať s výkonnými nástrojmi poľa NumPy a urobíte prvé kroky v prieskume
  dát.
attachments:
  slides_link: 'https://projector-video-pdf-converter.datacamp.com/735/chapter4.pdf'
lessons:
  - nb_of_exercises: 5
    title: NumPy
  - nb_of_exercises: 5
    title: 2D polia NumPy
  - nb_of_exercises: 3
    title: 'NumPy: základná štatistika'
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

## Vaše prvé pole NumPy

```yaml
type: NormalExercise
key: 84cab9d170
lang: python
xp: 100
skills:
  - 2
```

teraz sa pustíte do sveta baseballu. popri tom sa oboznámite so základmi `numpy`, mocného balíka na prácu s dátovou vedou.

v pythonovom skripte je už vytvorený zoznam `baseball`, ktorý predstavuje výšku niekoľkých baseballových hráčov v centimetroch. dokážete z neho pomocou pár riadkov kódu vytvoriť pole `numpy`?

`@instructions`
- importujte balík `numpy` ako `np`, aby ste sa naň mohli odvolávať pomocou `np`.
- pomocou `np.array()` vytvorte z `baseball` pole numpy. pomenujte ho `np_baseball`.
- vypíšte typ `np_baseball`, aby ste si overili, že ste to urobili správne.

`@hint`
- Pomôže vám `import numpy as np`. Potom stačí vždy, keď chcete použiť funkciu z `numpy`, napísať `np.fun_name()`.
- Funkcia `np.array()` by mala na vstupe dostať `baseball`. Výsledok volania funkcie priraďte do `np_baseball`.
- Ak chcete vypísať typ premennej `x`, jednoducho napíšte `print(type(x))`.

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
predef_msg = "Preddefinované premenné nemusíte meniť ani odstraňovať."
Ex().has_import("numpy")
Ex().check_correct(
  check_object("np_baseball"),
  multi(
    check_object("baseball", missing_msg=predef_msg).has_equal_value(incorrect_msg=predef_msg),
    check_function("numpy.array").check_args(0).has_equal_ast()
  )
)

Ex().has_printout(0)
success_msg("Výborne!")
```

---

## Výška hráčov bejzbalu

```yaml
type: NormalExercise
key: e7e25a89ea
lang: python
xp: 100
skills:
  - 2
```

Ste veľký fanúšik bejzbalu. Rozhodnete sa zavolať do MLB (Major League Baseball) a vypýtať si ďalšie štatistiky o výške hlavných hráčov. Pošlú vám údaje o viac než tisíc hráčoch, uložené v bežnom pythonovskom zozname: `height_in`. Výška je vyjadrená v palcoch. Dokážete z neho vytvoriť pole `numpy` a previesť jednotky na metre?

`height_in` už máte k dispozícii a balík `numpy` je načítaný, takže môžete začať rovno (zdroj: stat.ucla.edu).

`@instructions`
- Vytvorte pole `numpy` z `height_in`. Toto nové pole pomenujte `np_height_in`.
- Vypíšte `np_height_in`.
- Vynásobte `np_height_in` číslom `0,0254`, čím prevediete všetky namerané výšky z palcov na metre. Nové hodnoty uložte do nového poľa `np_height_m`.
- Vypíšte `np_height_m` a skontrolujte, či výstup dáva zmysel.

`@hint`
- Použite `np.array()` a odovzdajte mu `height`. Výsledok uložte do `np_height_in`.
- Ak chcete vypísať premennú `x`, do python skriptu napíšte `print(x)`.
- Počítajte s `np_height_in` tak, ako keby išlo o jedno číslo: `np_height_in * conversion_factor` je súčasťou odpovede.
- Ak chcete vypísať premennú `x`, do python skriptu napíšte `print(x)`.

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
  check_object("np_height_m").has_equal_value(incorrect_msg = "Použite `np_height_in * 0.0254` na výpočet `np_height_m`.")
)

success_msg("Výborne! V okamihu `numpy` vykoná násobenie na viac ako 1000 meraniach výšky.")
```

---

## zvláštnosti numpy

```yaml
type: MultipleChoiceExercise
key: 3662ff6637
lang: python
xp: 50
skills:
  - 2
```

`numpy` je skvelý na vektorovú aritmetiku. ak však jeho fungovanie porovnáte s bežnými python listami, niektoré veci sa líšia.

po prvé, polia `numpy` nemôžu obsahovať prvky rôznych typov. ak skombinujete rôzne typy, napríklad booleovské hodnoty a celé čísla, `numpy` ich automaticky prevedie na spoločný typ. booleovské hodnoty `True` a `False` sa pri kombinácii s číslami považujú za `1` a `0`, takže výsledné pole bude obsahovať celé čísla.

po druhé, bežné aritmetické operátory, ako `+`, `-`, `*` a `/`, majú pre obyčajné python listy a polia `numpy` odlišný význam.

vyberte kód, ktorý vedie k nasledujúcemu výstupu:

```
np.array([True, 1, 2]) + np.array([3, 4, False])
```

balík `numpy` je už importovaný ako `np`. každú možnosť si môžete vyskúšať spustiť v IPython Shell a pozrieť si výstup.

`@possible_answers`
- `np.array([True, 1, 2, 3, 4, False])`
- `np.array([4, 3, 0]) + np.array([0, 2, 2])`
- `np.array([1, 1, 2]) + np.array([3, 4, -1])`
- `np.array([0, 1, 2, 3, 4, 5])`

`@hint`
- skopírujte jednotlivé časti kódu a vložte ich do IPython Shell. stlačením klávesu **enter** kód spustite a zistite, ktorý výstup zodpovedá tomu, ktorý vygeneruje `np.array([True, 1, 2]) + np.array([3, 4, False])`.

`@pre_exercise_code`
```{python}
import numpy as np
```

`@sct`
```{python}
msg1 = msg3 = msg4 = "Nesprávne. Vyskúšajte si rôzne úseky kódu a zistite, ktorý zodpovedá cieľovému úseku kódu."
msg2 = "Výborne! `True` sa konvertuje na 1, `False` sa konvertuje na 0."
Ex().has_chosen(2, [msg1, msg2, msg3, msg4])
```

---

## Výber podmnožín z polí NumPy

```yaml
type: NormalExercise
key: fcb2a9007b
lang: python
xp: 100
skills:
  - 2
```

Výber podmnožín (pomocou zápisu s hranatými zátvorkami na zoznamoch alebo poliach) funguje úplne rovnako pri zoznamoch aj poliach.

V tomto cvičení sú pre vás na pozadí už pripravené dva zoznamy, `height_in` a `weight_lb`. Obsahujú výšku a hmotnosť hráčov MLB ako bežné zoznamy. Okrem toho sú pripravené aj dve polia `numpy`, `np_weight_lb` a `np_height_in`.

`@instructions`
- Vyberte podmnožinu z `np_weight_lb` vypísaním prvku na indexe 50.
- Vypíšte podpole z `np_height_in`, ktoré obsahuje prvky od indexu 100 až po index 110 **vrátane**.

`@hint`
- Nezabudnite výsledky podmnožín obaliť volaním funkcie `print()`.
- Pomocou `[100:111]` získate prvky od indexu 100 až po index 110 vrátane.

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
msg = "Nemusíte meniť ani odstraňovať preddefinované premenné."
Ex().multi(
    check_object("np_height_in", missing_msg=msg).has_equal_value(incorrect_msg = msg),
    check_object("np_weight_lb", missing_msg=msg).has_equal_value(incorrect_msg = msg)
)

Ex().has_printout(0)
Ex().has_printout(1)

success_msg("Výborne! Je čas naučiť sa niečo nové: 2D polia NumPy!")
```

---

## 2D polia NumPy

```yaml
type: VideoExercise
key: 1241efac7a
xp: 50
```

`@projector_key`
ae3238dcc7feb9adecfee0c395fc8dc8

---

## vaše prvé 2D pole NumPy

```yaml
type: NormalExercise
key: 5cb045bb13
lang: python
xp: 100
skills:
  - 2
```

skôr než začnete pracovať so skutočnými dátami MLB, skúste vytvoriť 2D pole `numpy` z malého zoznamu zoznamov.

v tomto cvičení je `baseball` zoznam zoznamov. hlavný zoznam obsahuje 4 prvky. každý z nich je zoznam obsahujúci výšku a hmotnosť 4 hráčov baseballu, v tomto poradí. premenná `baseball` je už pripravená v skripte.

`@instructions`
- pomocou `np.array()` vytvorte 2D pole `numpy` z `baseball`. nazvite ho `np_baseball`.
- vypíšte typ `np_baseball`.
- vypíšte atribút `shape` pre `np_baseball`. použite `np_baseball.shape`.

`@hint`
- premenná `baseball` je už pripravená v skripte. Zavolajte na ňu `np.array()` a výsledné 2D pole `numpy` uložte do `np_baseball`.
- v druhej inštrukcii použite `print()` v kombinácii s `type()`.
- `np_baseball.shape` vám dá rozmery `np_baseball`. Nezabudnite ho obaliť volaním `print()`.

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
msg = "Nemusíte meniť ani odstraňovať preddefinované premenné."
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

success_msg("Výborne! Teraz ste pripravení previesť skutočné dáta MLB do 2D `numpy` poľa!")
```

---

## Baseballové dáta v 2D forme

```yaml
type: NormalExercise
key: 5df25d0b7b
lang: python
xp: 100
skills:
  - 2
```

Uvedomíte si, že má väčší zmysel preusporiadať všetky tieto informácie do 2D poľa `numpy`.

Máte python-ovský zoznam zoznamov. V tomto zozname zoznamov predstavuje každý podzoznam výšku a hmotnosť jedného baseballového hráča. Tento zoznam sa volá `baseball` a je už pre vás načítaný (hoci ho nevidíte).

Uložte dáta ako 2D pole, aby ste odomkli ďalšie možnosti knižnice `numpy`.

`@instructions`
- Pomocou `np.array()` vytvorte z `baseball` 2D pole `numpy`. Nazvite ho `np_baseball`.
- Vypíšte atribút `shape` pre `np_baseball`.

`@hint`
- `baseball` je už dostupný v pracovnom prostredí Pythonu. Zavolajte naň `np.array()` a výsledné 2D pole `numpy` uložte do `np_baseball`.
- `np_baseball.shape` vám poskytne rozmery `np_baseball`. Nezabudnite ho obaliť volaním `print()`.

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

success_msg("Výborne! Je čas predviesť niektoré skvelé funkcie viacrozmerných polí `numpy`!")
```

---

## Výber podmnožín z 2D polí NumPy

```yaml
type: NormalExercise
key: aeca4977f0
lang: python
xp: 100
skills:
  - 2
```

Ak má vaše 2D pole `numpy` pravidelnú štruktúru, teda každý riadok a stĺpec obsahuje rovnaký počet hodnôt, aj zložitejšie spôsoby výberu podmnožín sa stávajú veľmi jednoduchými. Pozrite sa na kód nižšie, kde sa zo zoznamu zoznamov vyberajú prvky `"a"` a `"c"`.

```
# numpy
import numpy as np
np_x = np.array(x)
np_x[:, 0]
```

Indexy pred čiarkou označujú riadky, zatiaľ čo tie za čiarkou označujú stĺpce. Znak `:` slúži na výrez (slicing); v tomto príklade hovorí Pythonu, aby zahrnul všetky riadky.

`@instructions`
- Vypíšte 50. riadok poľa `np_baseball`.
- Vytvorte novú premennú `np_weight_lb`, ktorá bude obsahovať celý druhý stĺpec poľa `np_baseball`.
- Vyberte výšku (prvý stĺpec) 124. hráča baseballu v poli `np_baseball` a vypíšte ju.

`@hint`
- V prvom pokyne potrebujete riadok s indexom 49! Konkrétnejšie použijete `[49, :]`.
- Ak chcete vybrať celý druhý stĺpec, použite `[:, 1]`.
- V poslednom pokyne použite `[123, 0]`; nezabudnite to celé vložiť do príkazu `print()`.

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
msg = "Preddefinované premenné nemusíte meniť ani odstraňovať."
Ex().multi(
    has_import("numpy", same_as = False),
    check_object("np_baseball", missing_msg=msg).has_equal_value(incorrect_msg = msg)
)

Ex().has_printout(0)

Ex().check_object('np_weight_lb').has_equal_value(incorrect_msg = "Na definovanie `np_weight_lb` môžete použiť `np_baseball[:,1]`. Tým sa vyberie celý prvý stĺpec.")

Ex().has_printout(1)

success_msg("Ide vám to dobre!")
```

---

## 2D polia a aritmetika

```yaml
type: NormalExercise
key: 1c2378b677
lang: python
xp: 100
skills:
  - 2
```

2D polia `numpy` dokážu vykonávať výpočty prvok po prvku, rovnako ako polia `numpy`.

`np_baseball` je už pripravené za vás; opäť ide o 2D pole `numpy` s tromi stĺpcami, ktoré predstavujú výšku (v palcoch), hmotnosť (v librách) a vek (v rokoch). `baseball` je dostupné ako bežný list listov a `updated` je dostupné ako 2D pole numpy.

`@instructions`
- Podarilo sa vám získať zmeny výšky, hmotnosti a veku všetkých hráčov baseballu. Sú dostupné ako 2D pole `numpy` s názvom `updated`. Sčítajte `np_baseball` a `updated` a výsledok vypíšte.
- Chcete previesť jednotky výšky a hmotnosti na metrické (metre a kilogramy). Najprv vytvorte pole `numpy` s tromi hodnotami: `0.0254`, `0.453592` a `1`. Toto pole pomenujte `conversion`.
- Vynásobte `np_baseball` poľom `conversion` a výsledok vypíšte.

`@hint`
- `np_baseball + updated` vykoná prvkové (element-wise) sčítanie oboch polí `numpy`.
- Pole `numpy` vytvorte pomocou `np.array()`; vstupom je bežný python list s tromi prvkami.
- `np_baseball * conversion` bude fungovať bez ďalšej úpravy. Vyskúšajte to! Nezabudnite to zabaliť do volania `print()`.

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

msg = "Preddefinované premenné nemusíte meniť ani odstraňovať."
Ex().check_object("np_baseball", missing_msg=msg).has_equal_value(incorrect_msg = msg)

Ex().has_printout(0)

Ex().check_correct(
    has_printout(1),
    check_correct(
        check_object('conversion').has_equal_value(),
        check_function('numpy.array', index = 1).check_args(0).has_equal_value()
    )    
)

success_msg("Výborne! Všimnite si, že s veľmi malým množstvom kódu môžete zmeniť všetky hodnoty vo svojej dátovej štruktúre `numpy` veľmi špecifickým spôsobom. Toto sa vám v budúcnosti ako dátovému vedcovi určite zíde!")
```

---

## NumPy: základná štatistika

```yaml
type: VideoExercise
key: 287995e488
xp: 50
```

`@projector_key`
34495ba457d74296794d2a122c9b6e19

---

## Priemer verzus medián

```yaml
type: NormalExercise
key: 509c588eb6
lang: python
xp: 100
skills:
  - 2
```

Teraz už viete, ako pomocou funkcií `numpy` lepšie preskúmať svoje dáta. 

Údaje o baseballe sú k dispozícii ako 2D pole `numpy` s 3 stĺpcami (výška, hmotnosť, vek) a 1015 riadkami. Toto pole `numpy` sa volá `np_baseball`. Po reštrukturalizácii dát si však všimnete, že niektoré hodnoty výšky sú nezvyčajne vysoké. Postupujte podľa pokynov a zistite, ktorá súhrnná štatistika je najvhodnejšia, ak pracujete s takzvanými _odľahlými hodnotami_. `np_baseball` je k dispozícii.

`@instructions`
- Vytvorte pole `numpy` s názvom `np_height_in`, ktoré bude rovné prvému stĺpcu `np_baseball`.
- Vypíšte priemer `np_height_in`.
- Vypíšte medián `np_height_in`.

`@hint`
- Použite 2D výber z poľa `numpy`: `[:,0]` je súčasťou riešenia.
- Ak je `numpy` importovaný ako `np`, pomocou `np.mean()` získate priemer poľa NumPy. Nezabudnite pridať aj volanie `print()`.
- V poslednom pokyne použite `np.median()`.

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

Ex().check_object("np_height_in").has_equal_value(incorrect_msg = "Na výber prvého stĺpca z `np_baseball` môžete použiť `np_baseball[:,0]`"),

Ex().check_correct(
    has_printout(0),
    check_function('numpy.mean').has_equal_value()
)

Ex().check_correct(
    has_printout(1),
    check_function('numpy.median').has_equal_value()
)

success_msg("Priemerná výška 1586 palcov, to neznie správne, však? Medián však nie je ovplyvnený odľahlými hodnotami: 74 palcov dáva dokonalý zmysel. Vždy je dobré skontrolovať medián aj priemer, aby ste získali predstavu o celkovom rozdelení celého datasetu.")
```

---

## Preskúmajte dáta o baseballe

```yaml
type: NormalExercise
key: '4409948807'
lang: python
xp: 100
skills:
  - 2
```

keďže priemer a medián sú od seba tak vzdialené, rozhodnete sa podať sťažnosť MLB. Nájdu chybu a pošlú vám opravené dáta. Opäť sú dostupné ako 2D pole NumPy s názvom `np_baseball`, ktoré má tri stĺpce.

Python skript v editore už obsahuje kód, ktorý vypisuje informatívne správy s rôznymi súhrnnými štatistikami, a `numpy` je už načítaný ako `np`. Dokončíte túto úlohu? `np_baseball` je k dispozícii.

`@instructions`
- Kód na vypísanie priemernej výšky je už hotový. Doplňte kód pre medián výšky.
- Na výpočet `stddev` použite `np.std()` na prvom stĺpci `np_baseball`.
- Majú väčší hráči tendenciu byť ťažší? Pomocou `np.corrcoef()` uložte koreláciu medzi prvým a druhým stĺpcom `np_baseball` do `corr`.

`@hint`
- Na výpočet mediánu použite `np.median()`. Najskôr nezabudnite vybrať správny stĺpec!
- Pri výpočte smerodajnej odchýlky pomocou `np.std()` vyberte rovnaký stĺpec.
- Na výber prvého a druhého stĺpca použite `np_baseball[:, 0]` a `np_baseball[:, 1]`; tieto hodnoty sú vstupom pre `np.corrcoef()`.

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
msg = "Nemali by ste meniť alebo odstraňovať preddefinovanú premennú `avg`."
Ex().check_object("avg", missing_msg=msg).has_equal_value(incorrect_msg=msg)

missing = "Použili ste `np.median()` na výpočet mediánu?"
incorrect = "Na výpočet `med` odovzdajte prvý stĺpec `np_baseball` funkcii `numpy.median()`. Príklad s `np.mean()` ukazuje, ako na to."
Ex().check_correct(
  check_object("med").has_equal_value(),
  check_function("numpy.median", index=0, missing_msg=missing).check_args(0).has_equal_value(incorrect_msg=incorrect)
)

missing = "Použili ste `np.std()` na výpočet smerodajnej odchýlky?"
incorrect = "Na výpočet `stddev` odovzdajte prvý stĺpec `np_baseball` funkcii `numpy.std()`. Príklad s `np.mean()` ukazuje, ako na to."
Ex().check_correct(
  check_object("stddev").has_equal_value(),
  check_function("numpy.std", index=0, missing_msg=missing).check_args(0).has_equal_value(incorrect_msg=incorrect)
)

missing = "Použili ste `np.corrcoef()` na výpočet korelácie?"
incorrect1 = "Na výpočet `corr` by mal byť prvým argumentom funkcie `np.corrcoef()` prvý stĺpec `np_baseball`, podobne ako predtým."
incorrect2 = "Na výpočet `corr` by mal byť druhým argumentom funkcie `np.corrcoef()` druhý stĺpec `np_baseball`. Namiesto `[:,0]` tentokrát použite `[:,1]`."
Ex().check_correct(
  check_object("corr").has_equal_value(),
  check_function("numpy.corrcoef", index=0, missing_msg=missing).multi(
    check_args(0, missing_msg=incorrect1).has_equal_value(incorrect_msg=incorrect1),
    check_args(1, missing_msg=incorrect2).has_equal_value(incorrect_msg=incorrect2)
  )
)

success_msg("Výborná práca! Vybudovali ste si pevné základy - teraz je čas využiť všetky svoje nové zručnosti v oblasti dátovej vedy na riešenie ďalších výziev a dosiahnutie reálneho vplyvu.")
```
