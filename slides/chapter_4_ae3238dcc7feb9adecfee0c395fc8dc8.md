---
title: Insert title here
key: ae3238dcc7feb9adecfee0c395fc8dc8
video_link:
  mp3: >-
    https://videos.datacamp.com/mp3/translations/course_735/hu-HU/a0fcf0b8-ba27-4344-bf50-0360cb76c8cb-471ccb0f3b48416eec3e24b2a28cb844.mp3
---

## 2D NumPy-tömbök

```yaml
type: TitleSlide
key: 0cc8abf493
```

`@lower_third`
name: Hugo Bowne-Anderson
title: Data Scientist at DataCamp

`@script`
Szép munka! Most hozzuk létre újra az előző videóban megismert numpy tömböket.

---

## A NumPy-tömbök típusa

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
Ha lekérdezed ezeknek a tömböknek a típusát, a Python azt mondja, hogy numpy.ndarray típusúak. A numpy pont arra utal, hogy ezt a típust a numpy csomag definiálja. Az ndarray az n-dimenziós tömböt jelenti. Az np_height és az np_weight egydimenziós tömbök, de simán létrehozhatsz kétdimenziós, háromdimenziós, sőt akár hétdimenziós tömböket is! Ebben a videóban azonban maradjunk a kettőnél.

---

## 2D NumPy-tömbök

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
(2, 5) # 2 sor, 5 oszlop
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
Kétdimenziós numpy tömböt egy szokásos, listákból álló Python listából hozhatsz létre. Próbáljuk meg létrehozni egyetlen numpy tömbben a családod összes magasság- és testsúlyadatát, így.

Ha most kiírod az np_2d tartalmát, látni fogod, hogy ez egy téglalap alakú adatszerkezet. A lista minden egyes allistája a kétdimenziós numpy tömb egy sorának felel meg. Az np_2d.shape alapján látható, hogy valóban 2 sorunk és 5 oszlopunk van. A shape az np2d tömb egyik úgynevezett attribútuma, amely további információt ad arról, hogyan néz ki az adatszerkezet.

Fontos, hogy egy attribútum elérésének szintaxisa kicsit hasonlít egy metódus meghívására, de ezek nem ugyanazok! Ne feledd, a metódusok után kerek zárójelek állnak, az attribútumok után viszont, ahogy itt is látod, nem.

A kétdimenziós tömbökre is érvényes a NumPy szabálya. Egy tömb csak egyféle típust tartalmazhat. Ha egy lebegőpontos számot karakterláncra változtatsz, az összes tömbelem karakterlánccá alakul át, hogy egységes típusú maradjon a tömb.

---

## Részhalmaz kiválasztása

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
A kétdimenziós numpy tömböt elképzelheted egy továbbfejlesztett listák listájaként. A tömbökön végezhetsz számításokat, ahogy korábban is bemutattam, és fejlettebb módon is kiválaszthatsz belőlük részeket.

Tegyük fel, hogy az első sorra van szükséged, azon belül pedig a harmadik elemre. A sor kiválasztásához a nullás indexet kell szögletes zárójelbe tenned. Ne feledkezz meg a nulláról induló indexelésről!

A harmadik elem kiválasztásához ugyanazt a hívást kiegészítheted még egy zárójelpárral, ezúttal a kettes indexszel,

---

## Részhalmaz kiválasztása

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
így. Lényegében kiválasztod a sort, majd azon belül végzel még egy kiválasztást.

Van egy alternatív módja is a részhalmazok kiválasztásának, amikor egyetlen szögletes zárójelet és egy vesszőt használsz. Ez a hívás pontosan ugyanazt az értéket adja vissza, mint korábban. A vessző előtti érték a sort, a vessző utáni érték az oszlopot adja meg. A megadott sorok és oszlopok metszetét kapod eredményül. Ha egyszer megszokod, ez a szintaxis sokkal intuitívabb, és több lehetőséget is nyit.

---

## Részhalmaz kiválasztása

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
Tegyük fel, hogy a második és harmadik családtag magasságát és testsúlyát szeretnéd kiválasztani. Mindkét sorra szükséged van, ezért a vessző elé egy kettőspontot írsz. Csak a második és harmadik oszlop kell, ezért a vessző után az egytől háromig terjedő indexeket adod meg. Ne feledd, hogy a harmadik index itt nem tartozik bele! A metszet egy olyan kétdimenziós tömböt ad, amelynek 2 sora és 2 oszlopa van.

Hasonlóképpen kiválaszthatod az összes családtag testsúlyát is, méghozzá így. Csak a második sor kell, ezért a vessző elé egyest írsz. Az összes oszlopra szükséged van, ezért a vessző után egy kettőspontot teszel. A metszet a teljes második sort adja vissza.

Végül a kétdimenziós numpy tömbök lehetővé teszik, hogy elemenkénti számításokat végezz, ugyanúgy, ahogy az egydimenziós tömbökkel is tetted. Ez valami olyasmi,

---

## Gyakoroljunk!

```yaml
type: FinalSlide
key: 6047b27c09
```

`@script`
amivel a gyakorlatokban kísérletezhetsz, a kétdimenziós numpy tömbök létrehozása és részhalmazainak kiválasztása mellett! Izgalmas, ugye?
