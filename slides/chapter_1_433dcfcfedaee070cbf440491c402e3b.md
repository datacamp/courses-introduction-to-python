---
title: Insert title here
key: 433dcfcfedaee070cbf440491c402e3b
video_link:
  mp3: >-
    https://videos.datacamp.com/mp3/translations/course_735/hu-HU/19b358fc-d40b-4677-b7a2-c207646695b6-b75a3ccc18dca9fee82e3b8644701d7b.mp3
---

## Változók és típusok

```yaml
type: TitleSlide
key: dc8b62f1c8
```

`@lower_third`
name: Hugo Bowne-Anderson
title: Data Scientist at DataCamp

`@script`
Szép munka, és jó, hogy újra itt vagy! Egyértelmű, hogy a Python kiváló számológép. Ha viszont bonyolultabb számításokat szeretnél végezni, érdemes "elmenteni" az értékeket kódolás közben.

---

## Változó

```yaml
type: FullSlide
key: 36ec318b41
```

`@part1`
- Egyedi, kis- és nagybetűre érzékeny név

- Az érték elérése a változónéven keresztül{{1}}

- 1.79 m - 68.7 kg{{2}}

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
Ezt úgy teheted meg, hogy létrehozol egy változót, egy adott, kis- és nagybetűket megkülönböztető névvel. Ha egyszer létrehoztad, vagyis deklaráltad ezt a változót, később a nevének beírásával bármikor előhívhatod az értékét.

Tegyük fel, hogy megméred a magasságodat és a testsúlyodat metrikus mértékegységben. A magasságod egy egész hetvenkilenc század méter, a súlyod pedig hatvannyolc egész hét tized kilogramm. Ezeket az értékeket egyenlőségjellel hozzárendelheted két változóhoz, amelyeket height és weight névre keresztelsz.

Ha most beírod a height változó nevét,

a Python megkeresi a változó nevét, előhívja az értékét, és kiírja.

---

## BMI kiszámítása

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
Most számítsuk ki a testtömegindexet, vagyis a B-M-I mutatót, amelyet úgy kapunk meg, hogy a testsúlyt kilogrammban, a magasságot pedig méterben vesszük figyelembe. Ezt megteheted a tényleges értékekkel, de ugyanígy használhatod a height és weight változókat is, mint itt. Amikor beírod egy változó nevét, a Pythontól azt kéred, hogy cserélje ki a változó tényleges értékére. A weight hatvannyolc egész hét tizednek felel meg, a height pedig egy egész hetvenkilenc századnak.

Ez a verzió végül eltárolja az eredményt egy új változóban, aminek a neve bmi. A bmi most ugyanazt az értéket tartalmazza, amit korábban kiszámoltál.

A Pythonban a változókat folyamatosan használod. Segítenek abban, hogy a kódod reprodukálható legyen.

---

## Reprodukálhatóság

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
Tegyük fel, hogy a height, a weight és a bmi változót létrehozó kód egy szkriptben található, mint itt. Ha most egy másik testsúlyra szeretnéd újraszámolni a bmi-t,

---

## Reprodukálhatóság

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
egyszerűen megváltoztathatod a weight változó deklarációját, majd újra lefuttathatod a szkriptet. A bmi ennek megfelelően megváltozik, hiszen a weight változó értéke is megváltozott.

Eddig csak számértékekkel dolgoztunk, mint amilyen a height és a weight.

---

## Python-típusok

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
A Pythonban ezeknek a számoknak mindig van egy konkrét típusa. Egy érték típusát a type függvénnyel nézheted meg. Ahhoz, hogy lásd a bmi értékének típusát, egyszerűen írd be, hogy type, majd zárójelbe a bmi-t. Láthatod, hogy ez egy float, vagyis a Python így jelöli a valós számokat, tehát azokat, amelyeknek van egész és tört része is. A Pythonban az egész számoknak is van saját típusa, ez az int, ahogy ebben a példában is látható.

Az adattudományhoz azonban nem elég az int és a float típus.

---

## Python-típusok (2)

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
A Python rengeteg más adattípust is kínál. A leggyakoribbak a stringek és a logikai értékek, vagyis a booleanek.

A string a Python módja arra, hogy szöveget jelenítsen meg. Egy string létrehozásához használhatsz dupla és egyes idézőjelet is, ahogy ezekben a példákban látod. Ha kiírod az utolsó itteni változó típusát, azt látod, hogy az str, ami a string rövidítése.

A Boolean egy olyan típus, amely vagy True, vagy False lehet. Gondolhatsz rá úgy is, mint a hétköznapi "igen" és "nem" szavakra. A booleanek később nagyon hasznosak lesznek, például az adataid szűréséhez.

A Python adattípusaiban van valami különleges.

---

## Python-típusok (3)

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

- Más típus = más viselkedés!{{3}}

`@script`
Nézd meg ezt a sort, amely két egész számot ad össze, majd ezt a másikat, amely két stringet fűz össze.

Az egész számok esetén az értékek összeadódtak, a stringeknél viszont összefűződtek. A plusz operátor másként viselkedett a különböző adattípusoknál. Ez egy általános elv: a kód viselkedése attól függ, milyen típusokkal dolgozol.

A következő gyakorlatokban létrehozod az első változóidat, és kipróbálsz néhányat a Python adattípusai közül. A következő videóban találkozunk, ahol a listákról lesz szó.

---

## Gyakoroljunk!

```yaml
type: FinalSlide
key: b7fc40db4d
```

`@script`
Vágj bele a kódolásba, és már alig várom, hogy a következő fejezetben találkozzunk, ahol még lenyűgözőbb Python-ábrákat készítesz majd.
