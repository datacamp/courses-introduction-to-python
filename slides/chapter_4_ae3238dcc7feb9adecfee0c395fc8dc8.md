---
title: Insert title here
key: ae3238dcc7feb9adecfee0c395fc8dc8
video_link:
  mp3: >-
    https://videos.datacamp.com/mp3/translations/course_735/sk-SK/43439701-452f-4f8b-ba0e-8b8469209bb8-097dafa9d88582ee33b9d044b05f5a92.mp3
---

## 2D polia NumPy

```yaml
type: TitleSlide
key: 0cc8abf493
```

`@lower_third`
name: Hugo Bowne-Anderson
title: Data Scientist at DataCamp

`@script`
výborne, ste skutočná hviezda! poďme si teraz znova vytvoriť polia numpy z predchádzajúceho videa.

---

## Typ polí NumPy

```yaml
type: FullSlide
key: 1b9db47fd2
code_zoom: 100
```

`@part1`
```py
import numpy as np
np_height = np.array([1.73, 1.68, 1.71, 1.89, 1.79])
np_weight = np.array([65.4, 59.2, 63.6, 88.4, 68.7])
```

```py
type(np_height)
```

```out
numpy.ndarray
```

```py
type(np_weight)
```

```out
numpy.ndarray
```

`@script`
ak si necháte vypísať typ týchto polí, Python vám povie, že ide o numpy.ndarray. numpy dot znamená, že ide o typ definovaný v balíku numpy. ndarray je skratka pre n-dimenzionálne pole. polia np_height a np_weight sú jednorozmerné, no je úplne možné vytvoriť aj dvojrozmerné, trojrozmerné, pokojne aj sedemrozmerné polia! v tomto videu sa však budeme držať dvoch rozmerov.

---

## 2D polia NumPy

```yaml
type: FullSlide
key: ebb550dcba
code_zoom: 71
```

`@part1`
```py
np_2d = np.array([[1.73, 1.68, 1.71, 1.89, 1.79],
                  [65.4, 59.2, 63.6, 88.4, 68.7]])
```{{1}}
```py
np_2d
```{{2}}

```out
array([[ 1.73,  1.68,  1.71,  1.89,  1.79],
       [65.4 , 59.2 , 63.6 , 88.4 , 68.7 ]])
```{{2}}

```py
np_2d.shape
```{{3}}

```out
(2, 5) # 2 riadky, 5 stĺpcov
```{{3}}

```py
np.array([[1.73, 1.68, 1.71, 1.89, 1.79],
          [65.4, 59.2, 63.6, 88.4, "68.7"]])
```{{4}}

```out
array([['1.73', '1.68', '1.71', '1.89', '1.79'],
       ['65.4', '59.2', '63.6', '88.4', '68.7']], dtype='<U32')
```{{4}}

`@script`
2D pole numpy môžete vytvoriť z bežného Python zoznamu zoznamov. skúsme vytvoriť jedno pole numpy, ktoré bude obsahovať všetky údaje o výške a hmotnosti vašej rodiny, takto.

ak si teraz vypíšete np_2d, uvidíte, že ide o obdĺžnikovú dátovú štruktúru: každý vnorený zoznam v zozname zodpovedá jednému riadku v dvojrozmernom poli numpy. z np_2d.shape vidíte, že naozaj máme 2 riadky a 5 stĺpcov. shape je takzvaný atribút poľa np2d, ktorý vám poskytuje viac informácií o tom, ako dátová štruktúra vyzerá.

všimnite si, že syntax na prístup k atribútu vyzerá trochu ako volanie metódy, no nie je to to isté! nezabudnite, že metódy majú za sebou okrúhle zátvorky, zatiaľ čo atribúty, ako vidíte, nie.

aj pre 2D polia platí pravidlo NumPy: pole môže obsahovať iba jeden typ. ak zmeníte jedno desatinné číslo na reťazec, všetky prvky poľa sa prevedú na reťazce, aby pole zostalo homogénne.

---

## Výber podmnožín

```yaml
type: FullSlide
key: e71d2fc8b8
code_zoom: 80
```

`@part1`
```out
           0       1       2       3       4
           
array([[  1.73,   1.68,   1.71,   1.89,   1.79],     0
       [  65.4,   59.2,   63.6,   88.4,   68.7]])    1
```

```py
np_2d[0]
```

```out
array([1.73, 1.68, 1.71, 1.89, 1.79])
```

`@script`
2D pole numpy si môžete predstaviť ako vylepšený zoznam zoznamov: môžete na poliach vykonávať výpočty, ako som už ukázal, a zároveň môžete použiť pokročilejšie spôsoby výberu podmnožín.

predstavme si, že chcete prvý riadok a následne tretí prvok v tomto riadku. na výber riadku potrebujete index 0 v hranatých zátvorkách. nezabudnite, že indexovanie začína od nuly.

aby ste potom vybrali tretí prvok, môžete rovnaké volanie rozšíriť o ďalší pár zátvoriek, tentoraz s indexom 2,

---

## Výber podmnožín

```yaml
type: FullSlide
key: 57a1fb1581
disable_transition: true
code_zoom: 80
```

`@part1`
```out
           0       1       2       3       4
           
array([[  1.73,   1.68,   1.71,   1.89,   1.79],     0
       [  65.4,   59.2,   63.6,   88.4,   68.7]])    1
```

```py
np_2d[0][2]
```

```out
1.71
```

```py
np_2d[0, 2]
```{{1}}

```out
1.71
```{{1}}

`@script`
takto. v podstate vyberiete riadok a potom z neho urobíte ďalší výber.

existuje aj alternatívny spôsob výberu podmnožín, pomocou jednoduchých hranatých zátvoriek a čiarky. toto volanie vráti presne rovnakú hodnotu ako predtým. hodnota pred čiarkou určuje riadok, hodnota za čiarkou určuje stĺpec. vráti sa prienik riadkov a stĺpcov, ktoré ste zadali. keď si na túto syntax zvyknete, bude vám pripadať intuitívnejšia a otvorí vám viac možností.

---

## Výber podmnožín

```yaml
type: FullSlide
key: feb75c975c
disable_transition: true
code_zoom: 80
```

`@part1`
```out
           0       1       2       3       4
           
array([[  1.73,   1.68,   1.71,   1.89,   1.79],     0
       [  65.4,   59.2,   63.6,   88.4,   68.7]])    1
```

```py
np_2d[:, 1:3]
```{{1}}

```out
array([[ 1.68,  1.71],
       [59.2 , 63.6 ]])
```{{1}}

```py
np_2d[1, :]
```{{2}}

```out
array([65.4, 59.2, 63.6, 88.4, 68.7])
```{{2}}

`@script`
predstavme si, že chcete vybrať výšku a hmotnosť druhého a tretieho člena rodiny. chcete oba riadky, takže pred čiarku dáte dvojbodku. chcete len druhý a tretí stĺpec, takže za čiarku zadáte indexy 1 až 3. nezabudnite, že tretí index sa sem nezapočítava. prienik nám dá 2D pole s 2 riadkami a 2 stĺpcami:

podobne môžete vybrať hmotnosť všetkých členov rodiny takto: chcete iba druhý riadok, takže pred čiarku dáte 1. chcete všetky stĺpce, takže za čiarku použijete dvojbodku. prienik nám dá celý druhý riadok.

a napokon, 2D polia numpy vám umožňujú robiť výpočty prvok po prvku, rovnako ako ste to robili s 1D poľami numpy. to je niečo,

---

## Poďme si to precvičiť!

```yaml
type: FinalSlide
key: 6047b27c09
```

`@script`
s čím môžete experimentovať v cvičeniach, spolu s vytváraním a výberom podmnožín z 2D polí numpy! teším sa na to
