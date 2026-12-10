---
title_meta: 3. kapitola
title: Funkcie a balíky
description: >-
  Naučíte sa používať funkcie, metódy a balíky a efektívne tak využívať kód,
  ktorý napísali skvelí vývojári Pythonu. Cieľom je znížiť množstvo kódu, ktorý
  potrebujete na riešenie náročných problémov!
attachments:
  slides_link: 'https://projector-video-pdf-converter.datacamp.com/735/chapter3.pdf'
lessons:
  - nb_of_exercises: 4
    title: Funkcie
  - nb_of_exercises: 4
    title: Metódy
  - nb_of_exercises: 4
    title: Balíky
---

## Funkcie

```yaml
type: VideoExercise
key: 5c5f365930
xp: 50
```

`@projector_key`
1204d914b0e53100529827e07441ee6c

---

## Známe funkcie

```yaml
type: NormalExercise
key: c422ee929b
lang: python
xp: 100
skills:
  - 2
```

Python ponúka hneď po nainštalovaní množstvo zabudovaných funkcií, ktoré vám ako dátovému vedcovi uľahčia prácu. Dve z nich už poznáte: `print()` a `type()`. Existujú aj funkcie ako `str()`, `int()`, `bool()` a `float()`, ktoré slúžia na prevod medzi dátovými typmi. Viac o nich nájdete [tu.](https://docs.python.org/3/library/functions.html) Aj tie patria medzi zabudované funkcie.

Volanie funkcie je jednoduché. Ak chcete zistiť typ `3.0` a uložiť výstup do novej premennej `result`, môžete použiť nasledujúci kód:

```
result = type(3.0)
```

`@instructions`
- Pomocou `print()` v kombinácii s `type()` vypíšte typ `var1`.
- Pomocou `len()` zistite [dĺžku zoznamu](https://docs.python.org/3/library/functions.html#len) `var1`. Zabaľte ju do volania `print()`, aby ste ju rovno vypísali.
- Pomocou `int()` prevedte `var2` na [celé číslo](https://docs.python.org/3/library/functions.html#int). Výstup uložte do premennej `out2`.

`@hint`
- Zavolajte funkciu `type()` takto: `type(var1)`.
- Zavolajte `print()` tak, ako ste to už mnohokrát urobili predtým. Premennú, ktorú chcete vypísať, jednoducho vložte do zátvoriek.
- `int(x)` prevedie `x` na celé číslo.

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
msg = "Preddefinované premenné nemusíte meniť ani odstraňovať."
Ex().check_object("var1", missing_msg=msg).has_equal_value(incorrect_msg=msg)
Ex().check_object("var2", missing_msg=msg).has_equal_value(incorrect_msg=msg)

patt = "__JINJA__:Uistite sa, že vypíšete %s premennej `var1` pomocou `{{sol_call}}`."
Ex().has_printout(0, not_printed_msg = patt % 'type')
Ex().has_printout(1, not_printed_msg = patt % 'length')

int_miss_msg = "Použili ste `int()` na vytvorenie celého čísla z `var2`?"
int_incorr_msg = "Odovzdali ste `var2` funkcii `int()`?"
Ex().check_correct(
  check_object("out2").has_equal_value(incorrect_msg="Funkciu `int()` ste zavolali správne; teraz sa uistite, že výsledok tohto volania priradíte do `out2`."),
  check_function("int", missing_msg=int_miss_msg).has_equal_value(incorrect_msg=int_incorr_msg)
)
success_msg("Výborne! Funkcia `len()` je mimoriadne užitočná; funguje aj na reťazcoch na počítanie počtu znakov!")
```

---

## Pomoc!

```yaml
type: MultipleChoiceExercise
key: 679b852978
lang: python
xp: 50
skills:
  - 2
```

Možno už poznáte názov nejakej funkcie v Pythone, no stále musíte zistiť, ako ju používať. Paradoxne, informácie o funkcii musíte získať pomocou inej funkcie: `help()`. Konkrétne v IPythone môžete pred názvom funkcie použiť aj `?`.

ak chcete získať pomoc k funkcii `max()`, môžete napríklad použiť jedno z týchto volaní:

```
help(max)
?max
```

v IPython shelli otvorte [dokumentáciu](https://docs.python.org/3/library/functions.html#pow) k funkcii `pow()`. urobte to tak, že napíšete `?pow` alebo `help(pow)` a stlačíte **Enter**.

ktoré z nasledujúcich tvrdení je pravdivé?

`@possible_answers`
- `pow()` prijíma tri argumenty: `base`, `exp` a `mod`. bez `mod` funkcia vráti chybu.
- `pow()` prijíma tri povinné argumenty: `base`, `exp` a `None`.
- `pow()` vyžaduje argumenty `base` a `exp`; `mod` je nepovinný.
- `pow()` prijíma dva argumenty: `exp` a `mod`. ak chýba `exp`, nastane chyba.

`@hint`
- Nepovinné argumenty sa nastavujú pomocou `=` na predvolenú hodnotu, ktorú funkcia použije, ak tento argument nezadáte.

`@pre_exercise_code`
```{python}

```

`@sct`
```{python}
msg1 = "Nie celkom. `mod` má predvolenú hodnotu, ktorá sa použije, ak nešpecifikujete inú hodnotu."
msg2 = "Nesprávne. `None` je predvolená hodnota pre argument `mod`."
msg3 = "Výborne! Používanie `help()` vám môže pomôcť pochopiť, ako funkcie fungujú, a naplno využiť ich potenciál!"
msg4 = "Nesprávne. `pow()` prijíma tri argumenty, z ktorých jeden má predvolenú hodnotu."
Ex().has_chosen(3, [msg1, msg2, msg3, msg4])
```

---

## Viacero argumentov

```yaml
type: NormalExercise
key: e30486d7c1
lang: python
xp: 100
skills:
  - 2
```

V predchádzajúcom cvičení ste pomocou `help()` zistili voliteľné argumenty funkcie zobrazením jej dokumentácie. Teraz to využijete na zmenu správania funkcie `sorted()`.

Pozrite sa na [dokumentáciu](https://docs.python.org/3/library/functions.html#sorted) funkcie `sorted()` – zadajte `help(sorted)` do konzoly IPython Shell.

Uvidíte, že `sorted()` prijíma tri argumenty: `iterable`, `key` a `reverse`. V tomto cvičení budete špecifikovať iba `iterable` a `reverse`, nie `key`.

Máte k dispozícii dva pripravené zoznamy.

Dokážete ich spojiť a zoradiť zostupne?

`@instructions`
- Pomocou `+` spojte obsah `first` a `second` do nového zoznamu `full`.
- Zavolajte `sorted()` na `full` a nastavte argument `reverse` na `True`. Zoradený zoznam uložte ako `full_sorted`.
- Nakoniec vypíšte `full_sorted`.

`@hint`
- Spočítajte `first` a `second`, akoby to boli dve čísla, a výsledok priraďte do `full`.
- Použite `sorted()` s dvoma vstupmi: `full` a `reverse=True`.
- Ak chcete vypísať premennú, použite `print()`.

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
msg = "Nemusíte meniť ani odstraňovať už existujúce premenné `first` a `second`."
Ex().multi(
  check_object("first", missing_msg=msg).has_equal_value(incorrect_msg=msg),
  check_object("second", missing_msg=msg).has_equal_value(incorrect_msg=msg)
)
Ex().check_correct(
  check_object("full_sorted").has_equal_value(incorrect_msg="Uistite sa, že priraďujete výsledok volania `sorted()` do premennej `full_sorted`."),
  check_function("sorted").multi(
    check_args(0).has_equal_value(),
    check_args('reverse').has_equal_value()
  )
)

success_msg("Skvelé! Teraz prejdite na video o metódach v Pythone.")
```

---

## Metódy

```yaml
type: VideoExercise
key: 2b66cb66b1
xp: 50
```

`@projector_key`
8e387776f3a264a745128b68aa8d8f83

---

## Metódy reťazcov

```yaml
type: NormalExercise
key: 4039302ee0
lang: python
xp: 100
skills:
  - 2
```

Reťazce majú k dispozícii množstvo metód. Postupujte podľa pokynov a objavte niektoré z nich. Ak si ich chcete preštudovať podrobnejšie, môžete kedykoľvek zadať `help(str)` v shelli IPython.

Na experimentovanie máte už pripravenú reťazcovú premennú `place`.

`@instructions`
- Na `place` použite [metódu](https://docs.python.org/3/library/stdtypes.html#str.upper) `.upper()` a výsledok uložte do `place_up`. Použite syntax na volanie metód, ktorú ste sa naučili v predchádzajúcom videu.
- Vypíšte `place` a `place_up`. Zmenili sa obe?
- Vypíšte počet písmen o v premennej `place` zavolaním `.count()` na `place` a odovzdaním písmena `'o'` ako vstupu metóde. Hovoríme o premennej `place`, nie o slove `"place"`!

`@hint`
- Metódu `.upper()` môžete na `place` zavolať bez akýchkoľvek ďalších vstupov.
- Ak chcete vypísať premennú `x`, môžete napísať `print(x)`.
- Nezabudnite zabaliť volanie `place.count(____)` do funkcie `print()`, aby ste výsledok vypísali.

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
msg = "Preddefinované premenné nemusíte meniť ani odstraňovať."
Ex().check_object("place", missing_msg=msg).has_equal_value(incorrect_msg=msg)

patt = "Nezabudnite vypísať `%s`."
Ex().has_printout(0, not_printed_msg=patt % "place")
Ex().check_correct(
    has_printout(1, not_printed_msg=patt % "place_up"),
    check_correct(
        check_object("place_up").has_equal_value(incorrect_msg="Priraďte výsledok volania `place.upper()` do `place_up`."),
        check_function("place.upper", signature=False)
    )
)    

# check count of place
Ex().check_correct(
  has_printout(2, not_printed_msg = "Počet písmen o v `place` ste vypočítali správne; teraz sa uistite, že volanie `place.count('o')` zabalíte do funkcie `print()`, aby sa výsledok vypísal."),
  check_function("place.count", signature=False).check_args(0).has_equal_value()
)

success_msg("Výborne! Z výpisov si môžete všimnúť, že metóda `upper()` nemení objekt, na ktorom je volaná. V nasledujúcom cvičení to bude pri zoznamoch iné!")
```

---

## Metódy zoznamu

```yaml
type: NormalExercise
key: 0dbe8ed695
lang: python
xp: 100
skills:
  - 2
```

Reťazce nie sú jediným typom v Pythone, ktorý má priradené metódy. Zoznamy, desatinné čísla, celé čísla a booleovské hodnoty sú tiež typy, ktoré majú k dispozícii množstvo užitočných metód. V tomto cvičení si vyskúšate:

- `.index()`, na získanie indexu prvého prvku v zozname, ktorý sa zhoduje so zadanou hodnotou, a
- `.count()`, na zistenie, koľkokrát sa daný prvok v zozname vyskytuje.

Budete pracovať so zoznamom `areas`, ktorý obsahuje výmery jednotlivých častí domu.

`@instructions`
- Use the `.index()` method to get the index of the element in `areas` that is equal to `20.0`. Print out this index.
- Call `.count()` on `areas` to find out how many times `9.50` appears in the list. Again, simply print out this number.

`@hint`
- Ak chcete vypísať index, vložte volanie `areas.index(___)` do funkcie `print()`.
- Ak chcete vypísať počet výskytov prvku `x` v zozname, vložte volanie `areas.count(___)` do funkcie `print()`.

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
predef_msg = "Preddefinovaný zoznam `areas` nemusíte meniť ani odstraňovať."

Ex().check_object("areas", missing_msg=predef_msg).has_equal_value(incorrect_msg=predef_msg)

Ex().check_function("print", index=0).check_args(0).check_function('areas.index', signature=False).check_args(0).has_equal_value()


Ex().check_function("print", index=1).check_args(0).check_function('areas.count', signature=False).has_equal_value()

success_msg("Výborne! Toto boli príklady metód `list`, ktoré nezmenili zoznam, na ktorom boli volané.")
```

---

## Metódy zoznamov (2)

```yaml
type: NormalExercise
key: 1fbeab82d0
lang: python
xp: 100
skills:
  - 2
```

Väčšina metód zoznamov zmení zoznam, na ktorom sú zavolané. Príklady:

- `.append()` pridá prvok do zoznamu, na ktorom je zavolaná,
- `.remove()` [odstráni](https://docs.python.org/3/library/stdtypes.html#typesseq-mutable) prvý prvok zoznamu, ktorý sa zhoduje so zadanou hodnotou, a
- `.reverse()` [obráti](https://docs.python.org/3/library/stdtypes.html#typesseq-mutable) poradie prvkov v zozname, na ktorom je zavolaná.

Budete pracovať so zoznamom obsahujúcim výmery jednotlivých častí domu: `areas`.

`@instructions`
- Pomocou `.append()` dvakrát pridajte veľkosť bazénového domčeka a garáže: `24.5` a `15.45`. Dbajte na to, aby ste ich pridali v tomto poradí.
- Vypíšte `areas`.
- Pomocou metódy `.reverse()` obráťte poradie prvkov v `areas`.
- Ešte raz vypíšte `areas`.

`@hint`
- Pri prvom pokyne použite dvakrát volanie `areas.append(___)`.
- Ak chcete vypísať premennú `x`, jednoducho napíšte `print(x)`.
- Metóda `.reverse()` nevyžaduje žiadne ďalšie vstupy; stačí použiť bodkovú notáciu s prázdnymi zátvorkami: `.reverse()`.
- Ak chcete vypísať premennú `x`, jednoducho napíšte `print(x)`.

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

success_msg("Výborne!")
```

---

## Balíky

```yaml
type: VideoExercise
key: ab96a17c5e
xp: 50
```

`@projector_key`
cedcfb34350be8545599768f96695cdd

---

## Import balíka

```yaml
type: NormalExercise
key: 7432a6376f
lang: python
xp: 100
skills:
  - 2
```

Predstavte si, že chcete vypočítať obvod a obsah kruhu. Takto vyzerajú príslušné vzorce:

$$C = 2 \pi r$$
$$A = \pi r^2 $$

Namiesto zadávania čísla pre `pi` môžete použiť balík `math`, ktorý toto číslo obsahuje.

Pre upresnenie, `**` je symbol pre umocňovanie. Napríklad `3**4` je `3` umocnené na `4` a výsledkom je `81`.

`@instructions`
- Importujte balík `math`.
- Pomocou `math.pi` vypočítajte obvod kruhu a uložte ho do `C`.
- Pomocou `math.pi` vypočítajte obsah kruhu a uložte ho do `A`.

`@hint`
- Stačí použiť `import math` a na `pi` sa odkázať pomocou `math.pi`.
- Na výpočet `C` použite vzorec zo zadania. Použite `*`
- Na výpočet `A` použite vzorec zo zadania. Použite `*` a `**`.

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
patt = "Váš výpočet `%s` nie je úplne správny. Uistite sa, že používate `math.pi`."
Ex().multi(
  has_import('math', same_as=False),
  check_object('C').has_equal_value(incorrect_msg=patt%'C'),
  check_object('A').has_equal_value(incorrect_msg=patt%'A')
)

Ex().multi(
  has_printout(0, not_printed_msg = "__JINJA__:Ponechajte `{{sol_call}}` tam, aby sa vypísal obvod."),
  has_printout(1, not_printed_msg = "__JINJA__:Ponechajte `{{sol_call}}` tam, aby sa vypísal obsah.")
)

success_msg("Výborne! Ak viete, ako pracovať s funkciami z balíkov, máte na dosah ruky silu mnohých programátorov v Pythone!")
```

---

## Selektívny import

```yaml
type: NormalExercise
key: fe65eff50a
lang: python
xp: 100
skills:
  - 2
```

Všeobecné importy, ako `import math`, vám sprístupnia **všetky** funkcionality z balíka `math`. Ak sa však rozhodnete použiť len konkrétnu časť balíka, import môžete urobiť selektívnejšie:

```
from math import pi
```

Skúste to isté znova, no tentoraz použite iba `pi`.

`@instructions`
- Vykonajte selektívny import z balíka `math`, kde naimportujete iba funkciu `pi`.
- Pomocou `pi` vypočítajte obvod kruhu a uložte ho do `C`.
- Pomocou `pi` vypočítajte obsah kruhu a uložte ho do `A`.

`@hint`
- Na selektívny import použite `from math import pi`.
- Teraz môžete `pi` používať samostatne!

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
patt = "Váš výpočet `%s` nie je celkom správny. Uistite sa, že používate iba `pi`."

Ex().has_import("math.pi", not_imported_msg = "Uistite sa, že ste importovali `pi` z balíka `math`. Mali by ste použiť zápis `from ___ import ___`.",)

Ex().multi(
  check_object('C').has_equal_value(incorrect_msg=patt%'C'),
  check_object('A').has_equal_value(incorrect_msg=patt%'A')
)

Ex().multi(
  has_printout(0, not_printed_msg = "__JINJA__:Ponechajte `{{sol_call}}`, aby sa vypísal obvod."),
  has_printout(1, not_printed_msg = "__JINJA__:Ponechajte `{{sol_call}}`, aby sa vypísala plocha.")
)

success_msg("Výborne! Prejdite na ďalšie cvičenie.")
```

---

## Rôzne spôsoby importovania

```yaml
type: MultipleChoiceExercise
key: f1b2675a2a
lang: python
xp: 50
skills:
  - 2
```

Existuje viacero spôsobov, ako importovať balíky a moduly do Pythonu. V závislosti od spôsobu importu budete musieť použiť iný kód v jazyku Python.

Predpokladajme, že chcete použiť [funkciu](https://docs.scipy.org/doc/scipy/reference/generated/scipy.linalg.inv.html) `inv()`, ktorá sa nachádza v podbalíku `linalg` balíka `scipy`. Chcete túto funkciu použiť takto:

```
my_inv([[1,2], [3,4]])
```

Ktorý príkaz `import` budete potrebovať, aby sa vyššie uvedený kód spustil bez chyby?

`@possible_answers`
- `import scipy`
- `import scipy.linalg`
- `from scipy.linalg import my_inv`
- `from scipy.linalg import inv as my_inv`

`@hint`
- Vyskúšajte v shelli IPython rôzne príkazy import a zistite, ktorý z nich spôsobí, že riadok `my_inv([[1, 2], [3, 4]])` sa spustí bez chyby. Stlačením klávesu **enter** spustite kód, ktorý ste napísali.

`@pre_exercise_code`
```{python}

```

`@sct`
```{python}
msg1 = msg2 = msg3 = "Nesprávne, skúste to znova. Vyskúšajte rôzne importné príkazy v shelli IPython a zistite, ktorý z nich spôsobí, že riadok `my_inv([[1, 2], [3, 4]])` sa spustí bez chýb."
msg4 = "Správne! Slovo `as` vám umožňuje vytvoriť lokálny názov pre funkciu, ktorú importujete: `inv()` je teraz dostupná ako `my_inv()`."
Ex().has_chosen(4, [msg1, msg2, msg3, msg4])
```
