---
title_meta: 1. kapitola
title: Základy Pythonu
description: >-
  Úvod do základných konceptov Pythonu. Naučíte sa pracovať s Pythonom
  interaktívne aj pomocou skriptu. Vytvoríte si prvé premenné a spoznáte
  základné dátové typy Pythonu.
attachments:
  slides_link: 'https://projector-video-pdf-converter.datacamp.com/735/chapter1.pdf'
free_preview: true
lessons:
  - nb_of_exercises: 3
    title: 'Ahoj, Python!'
  - nb_of_exercises: 5
    title: Premenné a dátové typy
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

## Váš prvý kód v Pythone

```yaml
type: NormalExercise
key: bdc52f0e19
lang: python
xp: 100
skills:
  - 2
```

Je čas spustiť svoj prvý kód v Pythone!

Prejdite ku kódu a kliknutím na tlačidlo Spustiť kód zobrazte výstup.

`@instructions`
- Kliknutím na tlačidlo Spustiť kód zobrazte výstup kódu `print(5 / 8)`.

`@hint`
- Pred odoslaním odpovede najprv spustite kód, aby ste mali čas preskúmať výstup.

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
Ex().has_printout(0, not_printed_msg = "__JINJA__:Použili ste `{{sol_call}}` na vypísanie `5 / 8`?")
success_msg("Výborne! Poďme na ďalšiu úlohu!")
```

---

## Python ako kalkulačka

```yaml
type: NormalExercise
key: 0f7c039428
lang: python
xp: 100
skills:
  - 2
```

Python je ako stvorený na základné výpočty. Dokáže sčítať, odčítať, násobiť aj deliť.

Kód v skripte uvádza niekoľko príkladov.

Teraz je na vás, aby ste si napísanie kódu vyskúšali sami.

`@instructions`
- Pod `# Subtraction` pomocou `print()` vypíšte výsledok odčítania `5` od `5`.
- Pod `# Multiplication` vypíšte výsledok násobenia `3` číslom `5`.

`@hint`
- Na vygenerovanie výstupu budete potrebovať `print()`.
- Odčítať môžete pomocou `-` a násobiť pomocou `*`.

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
Ex().has_printout(0, not_printed_msg = "Použili ste `print(4 + 5)` na vypísanie výsledku vášho súčtu?")

Ex().has_printout(1, not_printed_msg = "Použili ste `print(5 - 5)` na vypísanie výsledku vášho rozdielu?")

Ex().has_printout(2, not_printed_msg = "Použili ste `print(3 * 5)` na vypísanie výsledku vášho súčinu?")

Ex().has_printout(3, not_printed_msg = "Použili ste `print(10 / 2)` na vypísanie výsledku vášho podielu?")

success_msg("Správne! Python vám pomôže počítať, čo vám bude užitočné pri analýze, ako budeme ďalej rozvíjať vaše zručnosti v práci s dátami.")
```

---

## Premenné a typy

```yaml
type: VideoExercise
key: c2e396792e
xp: 50
```

`@projector_key`
433dcfcfedaee070cbf440491c402e3b

---

## Priraďovanie premenných

```yaml
type: NormalExercise
key: 4bf65ad83e
lang: python
xp: 100
skills:
  - 2
```

V Pythone vám premenná umožňuje odkazovať sa na hodnotu pomocou názvu. Ak chcete vytvoriť premennú `x` s hodnotou `5`, použijete `=`, ako v tomto príklade:

```
x = 5
```

Názov tejto premennej, `x`, teraz môžete použiť namiesto skutočnej hodnoty, `5`.

Pamätajte, že `=` v Pythone znamená _priradenie_, netestuje rovnosť! Vyskúšajte si to v cvičení tak, že nahradíte `____` svojím kódom.

`@instructions`
- Vytvorte premennú `savings` s hodnotou `100`.
- Pozrite si túto premennú tak, že do skriptu napíšete `print(savings)`.

`@hint`
- Napíšte `savings = 100`, aby ste vytvorili premennú `savings`.
- Po vytvorení premennej `savings` môžete napísať `print(savings)`.
- Finálny kód by nemal obsahovať žiadne `____`.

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
Ex().check_object("savings").has_equal_value(incorrect_msg="Priraďte `100` k premennej `savings`.")
Ex().has_printout(0, not_printed_msg = "Vypíšte `savings`, premennú, ktorú ste vytvorili, pomocou `print(savings)`.")
success_msg("Skvelé! Skúsme teraz s touto premennou urobiť nejaké výpočty!")
```

---

## Výpočty s premennými

```yaml
type: NormalExercise
key: ff06cedeb4
lang: python
xp: 100
skills:
  - 2
```

teraz ste si vytvorili premennú savings, takže sa pustime do sporenia!

namiesto počítania s konkrétnymi hodnotami môžete použiť premenné.

koľko peňazí by ste mali našetrené o štyri mesiace, ak by ste si každý mesiac odložili 10 dolárov?

`@instructions`
- vytvorte premennú `monthly_savings` rovnú `10` a premennú `num_months` rovnú `4`.
- vynásobte `monthly_savings` a `num_months` a výsledok priraďte do `new_savings`.
- vypíšte hodnotu `new_savings`.

`@hint`
- s premennými môžete počítať rovnako ako s číslami, takže namiesto `10 * 4` jednoducho nahraďte čísla premennými!
- pomocou `print()` zobrazíte hodnotu v `new_savings`.
- dávajte pozor, aby ste premenné zapísali správne!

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
Ex().check_object("monthly_savings").has_equal_value(incorrect_msg = "Uložili ste `10` do `monthly_savings` pomocou `monthly_savings = 10`?")
Ex().check_object("num_months").has_equal_value(incorrect_msg = "Uložili ste `4` do `num_months` pomocou `num_months = 4`?")
Ex().check_object("new_savings").has_equal_value(incorrect_msg = "Použili ste správne premenné a symboly na násobenie? Očakávalo sa `monthly_savings * num_months`, ale získalo sa niečo iné.")
# Ex().check_object("total_savings").has_equal_value(incorrect_msg = "Použili ste správne premenné a symboly na sčítanie? Očakávalo sa `savings + new_savings`, ale získalo sa niečo iné.")

Ex().has_printout(0, not_printed_msg="Nezabudnite na konci skriptu vypísať `new_savings`.")

success_msg("Máte $40 v nových úsporách!")
```

---

## ďalšie typy premenných

```yaml
type: NormalExercise
key: 006b48561f
lang: python
xp: 100
skills:
  - 2
```

v predchádzajúcom cvičení ste pracovali s dátovým typom integer:

- `int`, čiže celé číslo: číslo bez desatinnej časti. premenná `savings` s hodnotou `100` je príkladom celého čísla.

okrem číselných dátových typov existujú ešte tri ďalšie veľmi bežné typy:

- `float`, čiže desatinné číslo: číslo, ktoré má celú aj desatinnú časť oddelenú bodkou. príkladom desatinného čísla je `1.1`.
- `str`, čiže reťazec: typ na reprezentáciu textu. reťazec môžete vytvoriť pomocou jednoduchých alebo dvojitých úvodzoviek.
- `bool`, čiže logická hodnota: typ na reprezentáciu logických hodnôt. môže nadobúdať iba hodnotu `True` alebo `False` (záleží na veľkosti písmen!).

`@instructions`
- vytvorte nové desatinné číslo `half` s hodnotou `0.5`.
- vytvorte nový reťazec `intro` s hodnotou `"Hello! How are you?"`.
- vytvorte novú logickú premennú `is_good` s hodnotou `True`.

`@hint`
- ak chcete v pythone vytvoriť premennú, použite `=`. reťazec nezabudnite uzavrieť do jednoduchých alebo dvojitých úvodzoviek.
- v pythone existujú iba dve logické hodnoty: `True` a `False`. varianty `TRUE`, `true`, `FALSE`, `false` a podobné nebudú akceptované.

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
Ex().check_object("half").has_equal_value(incorrect_msg = "Uložili ste do premennej `half` desatinné číslo `0.5`?")

Ex().check_object("intro").has_equal_value(incorrect_msg = "Hmm, v premennej `intro` je niečo nesprávne. Skontrolujte pravopis a uistite sa, že ste použili úvodzovky.")

Ex().check_object("is_good").has_equal_value(incorrect_msg = "Zapísali ste booleovskú hodnotu s veľkým začiatočným písmenom? Nezabudnite, že tu nie je potrebné použiť úvodzovky.")

success_msg("Výborne!")
```

---

## Operácie s inými typmi

```yaml
type: BulletExercise
key: 4d0d83cc02
xp: 100
```

Premenné v Pythone majú rôzne typy. Typ premennej zistíte pomocou `type()`. Ak chcete napríklad zistiť typ premennej `a`, spustite: `type(a)`.

Rôzne typy sa v Pythone správajú rôzne. Keď sčítate dva reťazce, výsledok bude iný, než keď sčítate dve celé čísla alebo dve booleovské hodnoty.

skúste si to teraz sami.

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
- sčítajte `savings` a `new_savings` a výsledok priraďte do `total_savings`.
- pomocou `type()` vypíšte výsledný typ `total_savings`.

`@hint`
- priraďte `savings + new_savings` do novej premennej `total_savings`.
- ak chcete vypísať typ premennej `x`, použite `print(type(x))`.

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
msg = "Nemusíte meniť ani odstraňovať preddefinované premenné."

Ex().multi(
    check_object('savings', missing_msg=msg).has_equal_value(incorrect_msg=msg),
    check_object('new_savings', missing_msg=msg).has_equal_value(incorrect_msg=msg)
)

Ex().multi(
    check_object("total_savings").has_equal_value(incorrect_msg="Sčítajte `savings` a `new_savings`, aby ste vytvorili premennú `total_savings`."),
    has_printout(1, not_printed_msg = "__JINJA__:Použite `{{sol_call}}` na vypísanie typu `total_savings`.")
)
```

***

```yaml
type: NormalExercise
key: f54fbf9bd9
xp: 50
```

`@instructions`
- vypočítajte súčet `intro` a `intro` a výsledok priraďte do `doubleintro`.
- vypíšte `doubleintro`. zodpovedá výsledok tomu, čo ste očakávali?

`@hint`
- priraďte `intro + intro` do novej premennej `doubleintro`.
- ak chcete vypísať premennú `x`, napíšte do skriptu `print(x)`.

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
msg = "Nemusíte meniť ani odstraňovať preddefinované premenné."

Ex().check_object('intro', missing_msg=msg).has_equal_value(incorrect_msg=msg)

Ex().multi(
    check_object("doubleintro").has_equal_value(incorrect_msg  = "Uložili ste výsledok `intro + intro` do premennej `doubleintro`?"),
    has_printout(0, not_printed_msg = "Nezabudnite vypísať `doubleintro`.")
)

success_msg("Výborne. Všimnite si, ako `intro + intro` spôsobí, že `\"Hello! How are you?\"` a `\"Hello! How are you?\"` sa spoja dohromady.")
```
