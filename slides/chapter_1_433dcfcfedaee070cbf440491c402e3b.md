---
title: Insert title here
key: 433dcfcfedaee070cbf440491c402e3b
video_link:
  mp3: >-
    https://videos.datacamp.com/mp3/translations/course_735/sk-SK/1c2a8e74-9892-4e4f-9155-65ad8aa25e1e-8ac90f481da971b33a23ede8bc4fcebd.mp3
---

## Premenné a typy

```yaml
type: TitleSlide
key: dc8b62f1c8
```

`@lower_third`
name: Hugo Bowne-Anderson
title: Data Scientist at DataCamp

`@script`
výborne, vitajte späť! je jasné, že Python je skvelá kalkulačka. ak však chcete robiť zložitejšie výpočty, budete chcieť počas programovania hodnoty „uložiť".

---

## Premenná

```yaml
type: FullSlide
key: 36ec318b41
```

`@part1`
- presný, veľkosť písmen rozlišujúci názov

- hodnotu vyvoláte cez názov premennej{{1}}

- 1,79 m - 68,7 kg{{2}}

```py
height = 1.79
weight = 68.7
```{{3}}
```py
height
```{{4}}

```out
1.79
```{{4}}

`@script`
môžete to urobiť tak, že si definujete premennú so špecifickým názvom, pričom záleží na veľkých a malých písmenách. keď takúto premennú vytvoríte (alebo deklarujete), môžete neskôr zistiť jej hodnotu tak, že napíšete názov premennej.

predstavte si, že si odmeriate výšku a váhu v metrických jednotkách: meriate 1,79 metra a vážite 68,7 kilogramu. tieto hodnoty môžete priradiť dvom premenným s názvami height a weight pomocou znamienka rovnosti:

ak teraz napíšete názov premennej height,

Python nájde túto premennú, získa jej hodnotu a vypíše ju.

---

## Výpočet BMI

```yaml
type: TwoColumns
key: fe1b10a93b
code_zoom: 80
```

`@part1`
```py
height = 1.79
weight = 68.7
```
```py
height
```

```out
1.79
```

$$ \text{BMI} = \frac{\text{weight}}{\text{height}^2} $${{1}}

`@part2`
```py
68.7 / 1.79 ** 2
```{{2}}

```out
21.4413
```{{2}}

```py
weight / height ** 2
```{{3}}

```out
21.4413
```{{3}}

```py
bmi = weight / height ** 2
bmi
```{{4}}

```out
21.4413
```{{4}}

`@script`
poďme teraz vypočítať index telesnej hmotnosti, teda BMI, ktorý sa počíta nasledovne, pričom váha je v kilogramoch a výška v metroch. môžete to urobiť so skutočnými hodnotami, ale rovnako dobre môžete použiť aj premenné height a weight, takto. zakaždým, keď napíšete názov premennej, žiadate Python, aby ju nahradil jej skutočnou hodnotou. weight zodpovedá hodnote 68,7 a height hodnote 1,79.

nakoniec táto verzia nechá Python uložiť výsledok do novej premennej bmi. bmi teraz obsahuje rovnakú hodnotu, akú ste si vypočítali predtým.

v Pythone sa premenné používajú neustále. pomáhajú totiž zabezpečiť, aby bol váš kód reprodukovateľný.

---

## Reprodukovateľnosť

```yaml
type: FullSlide
key: 9980f47f9d
```

`@part1`
```py
height = 1.79
weight = 68.7
bmi = weight / height ** 2
print(bmi)
```

```out
21.4413
```

`@script`
predstavte si, že kód na vytvorenie premenných height, weight a bmi máte v skripte, takto. ak teraz chcete prepočítať bmi pre inú váhu,

---

## Reprodukovateľnosť

```yaml
type: FullSlide
key: a4e899f00f
disable_transition: true
```

`@part1`
```py
height = 1.79
weight = 74.2 # <-
bmi = weight / height ** 2
print(bmi)
```

```out
23.1578
```

`@script`
stačí zmeniť deklaráciu premennej weight a skript znova spustiť. bmi sa automaticky prepočíta, pretože sa zmenila aj hodnota premennej weight.

zatiaľ sme pracovali len s číselnými hodnotami, ako sú height a weight.

---

## Typy v Pythone

```yaml
type: FullSlide
key: 9d86084ad4
```

`@part1`
```py
type(bmi)
```{{1}}

```out
float
```{{1}}

```py
day_of_week = 5
type(day_of_week)
```{{2}}

```out
int
```{{2}}

`@script`
v Pythone majú všetky tieto čísla konkrétny typ. typ hodnoty si môžete overiť pomocou funkcie type. ak chcete zistiť typ hodnoty bmi, jednoducho napíšte type a potom bmi do zátvorky. vidíte, že ide o float, čo je spôsob, akým Python reprezentuje reálne číslo, teda číslo, ktoré môže mať celočíselnú aj desatinnú časť. Python má aj typ pre celé čísla: int, ako v tomto príklade.

na dátovú vedu však budete potrebovať viac než len int a float.

---

## Typy v Pythone (2)

```yaml
type: FullSlide
key: d971d34e6a
```

`@part1`
```py
x = "body mass index"
y = 'this works too'
```{{1}}
```py
type(y)
```{{2}}

```out
str
```{{2}}

```py
z = True
type(z)
```{{3}}

```out
bool
```{{3}}

`@script`
Python ponúka množstvo ďalších dátových typov. najbežnejšie z nich sú reťazce a booleovské hodnoty.

reťazec je spôsob, akým Python reprezentuje text. na jeho vytvorenie môžete použiť dvojité aj jednoduché úvodzovky, ako vidíte v týchto príkladoch. ak si vypíšete typ poslednej premennej, uvidíte, že ide o str, teda skratku pre string.

booleovská hodnota je typ, ktorý môže byť buď True, alebo False. môžete si ju predstaviť ako „áno" a „nie" v bežnej reči. booleovské hodnoty sa vám veľmi zídu neskôr, napríklad pri filtrovaní dát.

na dátových typoch v Pythone je niečo zaujímavé.

---

## Typy v Pythone (3)

```yaml
type: FullSlide
key: 24601e2af0
```

`@part1`
```py
2 + 3
```{{1}}

```out
5
```{{1}}

```py
'ab' + 'cd'
```{{2}}

```out
'abcd'
```{{2}}

- iný typ = iné správanie!{{3}}

`@script`
pozrite sa na tento riadok kódu, ktorý sčíta dve celé čísla, a potom na tento riadok, ktorý sčíta dva reťazce.

v prípade celých čísel sa hodnoty sčítali, zatiaľ čo v prípade reťazcov sa reťazce spojili dokopy. operátor plus sa teda pri rôznych dátových typoch správal inak. ide o všeobecný princíp: správanie kódu závisí od typov, s ktorými pracujete.

v nasledujúcich cvičeniach si vytvoríte svoje prvé premenné a vyskúšate si niektoré z dátových typov v Pythone. v ďalšom videu sa uvidíme pri vysvetľovaní zoznamov.

---

## Poďme si to precvičiť!

```yaml
type: FinalSlide
key: b7fc40db4d
```

`@script`
poďme sa teda pustiť do programovania a teším sa na vás v ďalšej kapitole, kde si vytvoríte ešte efektnejšie grafy v Pythone.
