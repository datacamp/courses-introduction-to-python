---
title_meta: 4-bob
title: NumPy
description: >-
  NumPy – maʼlumotlar ilmi bilan samarali shug'ullanish uchun muhim Python
  paketi. NumPy massivining kuchli vositalari bilan ishlashni va maʼlumotlarni
  o'rganishni boshlang.
attachments:
  slides_link: 'https://projector-video-pdf-converter.datacamp.com/735/chapter4.pdf'
lessons:
  - nb_of_exercises: 5
    title: Numpy
  - nb_of_exercises: 5
    title: Ikki o'lchamli Numpy massivlari
  - nb_of_exercises: 3
    title: 'Numpy: asosiy statistika'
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

## Birinçi NumPy massiviniz

```yaml
type: NormalExercise
key: 84cab9d170
lang: python
xp: 100
skills:
  - 2
```

Endi siz beysbol olamiga kirib borasiz. Şu jarayonda maʼlumotlar ilmi uçun qulay böğan `numpy` paketining asoslarini örganasiz.

Python skriptida ayrim beysbolçilarning böyini santimetrda ifodalovçi `baseball` röyxati allaqaçon yaratilgan. Undan `numpy` massivi yaratiş uçun kod qöşa olasizmi?

`@instructions`
- `numpy` paketini `np` nomi bilan import qiling, şunda `numpy` ga `np` orqali murojaat qila olasiz.
- `np.array()` yordamida `baseball` dan `numpy` massivi yarating. Bu massivni `np_baseball` deb nomlang.
- Hammasi töğri ekanini tekşiriş uçun `np_baseball` turini çiqarib köring.

`@hint`
- Buning uçun `import numpy as np` yetarli. Endi `numpy` funksiyasidan foydalanmoqçi bölsangiz, `np.fun_name()` deb yozişingiz kerak.
- `np.array()` funksiyasiga `baseball` ni kiriting. Funksiya qaytargan natijani `np_baseball` ga özlaştiring.
- `x` özgaruvçisining turini çiqariş uçun `print(type(x))` deb yozing.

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
predef_msg = "Oldindan belgilangan o‘zgaruvchilarni o‘zgartirishingiz yoki olib tashlashingiz shart emas."
Ex().has_import("numpy")
Ex().check_correct(
  check_object("np_baseball"),
  multi(
    check_object("baseball", missing_msg=predef_msg).has_equal_value(incorrect_msg=predef_msg),
    check_function("numpy.array").check_args(0).has_equal_ast()
  )
)

Ex().has_printout(0)
success_msg("Ajoyib!")
```

---

## Beysbolçilar böyi

```yaml
type: NormalExercise
key: e7e25a89ea
lang: python
xp: 100
skills:
  - 2
```

Siz beysbolning muxlisisiz. Asosiy öyinçilarning böyi haqidagi statistik maʼlumotlarni olish uçun MLB (Major League Baseball) ga müracaat qilişga qaror qildingiz. Sizga mingdan ortiq öyinçi haqidagi maʼlumotlar berildi. Ular oddiy Python röyxati – `height_in` da saqlangan. Böy dyuymlarda ifodalangan. Undan `numpy` massivi yaratib, ölçov birliklarini metrga ötkaza olasizmi?

`height_in` röyxati mavjud va `numpy` paketi yuklangan, şuning uçun darhol boşlaşingiz mumkin (Manba: stat.ucla.edu).

`@instructions`
- `height_in` dan `numpy` massivi yarating. Yangi massivni `np_height_in` deb nomlang.
- `np_height_in` ni çop eting.
- Barcha böy ölçovlarini dyuymdan metrga ötkaziş uçun `np_height_in` ni `0.0254` ga köpaytiring. Yangi qiymatlarni `np_height_m` nomli yangi massivda saqlang.
- `np_height_m` ni çop eting va natija töğri ekanini tekşiring.

`@hint`
- `np.array()` funksiyasidan foydalaning va unga `height` ni uzating. Natijani `np_height_in` da saqlang.
- `x` özgaruvçisini çop etiş uçun Python skriptiga `print(x)` deb yozing.
- Hisoblaşlarni `np_height_in` bitta sondek bajaring: `np_height_in * conversion_factor` javobning bir qismi.
- `x` özgaruvçisini çop etiş uçun Python skriptiga `print(x)` deb yozing.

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
  check_object("np_height_m").has_equal_value(incorrect_msg = "`np_height_m` ni hisoblash uchun `np_height_in * 0.0254` dan foydalaning.")
)

success_msg("Ajoyib! `numpy` ko‘z ochib yumguncha 1000 dan ortiq bo‘y o‘lchovlari ustida ko‘paytirish amallarini bajaradi.")
```

---

## NumPyʼning özigə xos xususiyatlari

```yaml
type: MultipleChoiceExercise
key: 3662ff6637
lang: python
xp: 50
skills:
  - 2
```

`numpy` vektorlar ustida arifmetik amallarni bajariş uçun juda qulay. Ammo uning imkanlarini oddiy Python röyxatlari bilan soliştirsangiz, ayrim farqlarni körasiz.

Birinçidan, `numpy` massivlarida turli tipdagi elementlar bölişi mumkin emas. Agar mantiqiy va butun son kabi tiplarni aralaştirsangiz, `numpy` ularni avtomatik ravişda umumiy tipga ötkazadi. `True` va `False` kabi mantiqiy qiymatlar sonlar bilan birga işlatilganda `1` va `0` deb qabul qilinadi, natijada massiv butun sonlardan iborat böladi.

İkkinçidan, `+`, `-`, `*` va `/` kabi odatiy arifmetik operatorlar oddiy Python röyxatlari va `numpy` massivlari uçun turli maʼnoga ega.

Quyidagi bilan bir xil natija beradigan kodni tanlang:

```
np.array([True, 1, 2]) + np.array([3, 4, False])
```

`numpy` paketi allaqaçon `np` nomi bilan import qilingan. Natijani köriş uçun har bir variantni IPython Shell oynasida işga tuşirişingiz mumkin.

`@possible_answers`
- `np.array([True, 1, 2, 3, 4, False])`
- `np.array([4, 3, 0]) + np.array([0, 2, 2])`
- `np.array([1, 1, 2]) + np.array([3, 4, -1])`
- `np.array([0, 1, 2, 3, 4, 5])`

`@hint`
- Kod qismlaridan har birini nusxalab, IPython Shell oynasiga qoying. Kodni işgə tuşiriş uçun **enter** tugmasini bosing va qaysi natija `np.array([True, 1, 2]) + np.array([3, 4, False])` natijasiga mos kelişini köring.

`@pre_exercise_code`
```{python}
import numpy as np
```

`@sct`
```{python}
msg1 = msg3 = msg4 = "Noto‘g‘ri. Turli kod qismlarini sinab ko‘ring va qaysi biri maqsadli kod qismiga mos kelishini aniqlang."
msg2 = "Ajoyib! `True` 1 ga, `False` esa 0 ga aylantiriladi."
Ex().has_chosen(2, [msg1, msg2, msg3, msg4])
```

---

## NumPy massivlaridan elementlarni ajratiş

```yaml
type: NormalExercise
key: fcb2a9007b
lang: python
xp: 100
skills:
  - 2
```

Elementlarni ajratiş (röyxat yoki massivlarda kvadrat qavslardan foydalanib) röyxatlarda ham, massivlarda ham bir xil işlaydi.

Uşbu maşqda `height_in` va `weight_lb` röyxatlari siz uçun avvaldan yuklangan. Ularda MLB öyinçilarining böyi va vazni oddiy röyxatlar körinişida saqlanadi. Şuningdek, siz uçun `numpy` massivlari `np_weight_lb` va `np_height_in` tayyorlangan.

`@instructions`
- `np_weight_lb` massividagi 50-indeksli elementni ekranga çiqaring.
- `np_height_in` massividan 100-indeksdan 110-indeksgaça bölgan, **110-indeksni ham qöşgan holda**, elementlarni öz içiga olgan qism massivni ekranga çiqaring.

`@hint`
- Elementlarni ajratiş amallarini `print()` çaqiruvi içiga joylaşni unutmang.
- 100-indeksdan 110-indeksgacha, uni ham qöşgan holda, elementlarni oliş uçun `[100:111]` dan foydalaning.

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
msg = "Oldindan belgilangan o‘zgaruvchilarni o‘zgartirishingiz yoki olib tashlashingiz shart emas."
Ex().multi(
    check_object("np_height_in", missing_msg=msg).has_equal_value(incorrect_msg = msg),
    check_object("np_weight_lb", missing_msg=msg).has_equal_value(incorrect_msg = msg)
)

Ex().has_printout(0)
Ex().has_printout(1)

success_msg("Ajoyib! Endi yangi mavzuni o‘rganamiz: 2D NumPy massivlari!")
```

---

## 2D NumPy massivlari

```yaml
type: VideoExercise
key: 1241efac7a
xp: 50
```

`@projector_key`
ae3238dcc7feb9adecfee0c395fc8dc8

---

## Ilk 2D NumPy massivingiz

```yaml
type: NormalExercise
key: 5cb045bb13
lang: python
xp: 100
skills:
  - 2
```

Haqiqiy MLB maʼlumotlari bilan işlaşdan oldin, keling, riċyxatlardan iborat kiçik riċyxatdan 2D `numpy` massivini yaratişga urinib köraylik.

Bu maşqda `baseball` riċyxatlardan iborat riċyxatdir. Asosiy riċyxatda 4 ta element bor. Bu elementlarning har biri 4 nafar beysbolçinin böyi va vaznini şu tartibda saqlovçi riċyxatdir. `baseball` skriptda siz uçun allaqaçon yozilgan.

`@instructions`
- `np.array()` yordamida `baseball` dan 2D `numpy` massivini yarating. Uni `np_baseball` deb nomlang.
- `np_baseball` ning turini çap eting.
- `np_baseball` ning `shape` atributini çap eting. `np_baseball.shape` dan foydalaning.

`@hint`
- `baseball` skriptda siz uçun allaqaçon yozilgan. Unga `np.array()` funksiyasini qöllang va hosil bölgan 2D `numpy` massivini `np_baseball` da saqlang.
- Ikkinçi körsatma uçun `print()` va `type()` funksiyalaridan birga foydalaning.
- `np_baseball.shape` sizga `np_baseball` ning ölçamlarini beradi. Uni `print()` funksiyasiga joylaşni unutmang.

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
msg = "Oldindan belgilangan o‘zgaruvchilarni o‘zgartirishingiz yoki olib tashlashingiz shart emas."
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

success_msg("Ajoyib! Endi MLB ma’lumotlarini 2D `numpy` massiviga aylantirishga tayyorsiz!")
```

---

## Beysbol maʼlumotlari 2D körinişda

```yaml
type: NormalExercise
key: 5df25d0b7b
lang: python
xp: 100
skills:
  - 2
```

Bu maʼlumotlarning barçasini 2D `numpy` massivida qayta tuziş maqsadga muvofiqroq ekanini angladingiz.

Sizda röyxatlardan iborat Python röyxati bor. Undagi har bir içki röyxat bitta beysbolçinin böyi va vaznini bildiradi. Bu röyxat `baseball` deb nomlangan va siz uçun allaqaçon yuklangan (uni köra olmasangiz ham).

`numpy`ʼning qöşimça imkoniyatlaridan foydalanış uçun maʼlumotlarni 2D massiv sifatida saqlang.

`@instructions`
- `np.array()` yordamida `baseball` asosida 2D `numpy` massivini yarating. Uni `np_baseball` deb nomlang.
- `np_baseball` massivining `shape` atributini çap eting.

`@hint`
- `baseball` Python muhitida allaqaçon mavjud. Unga `np.array()` funksiyasini qöllang va hosil bölgan 2D `numpy` massivini `np_baseball` nomi bilan saqlang.
- `np_baseball.shape` ifodasi `np_baseball` massivining ölçamlarini qaytaradi. Uni `print()` içiga joylaşni unutmang.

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

success_msg("Ajoyib! Endi ko‘p o‘lchovli `numpy` massivlarining zo‘r xususiyatlarini namoyish etish vaqti keldi!")
```

---

## 2D NumPy massivlaridan elementlarni tanlaş

```yaml
type: NormalExercise
key: aeca4977f0
lang: python
xp: 100
skills:
  - 2
```

Agar 2D `numpy` massivining tuzilişi muntazam bölsa, yaʼni har bir qator va ustunda qiymatlar soni bir xil bölsa, elementlarni murakkab usulda tanlaş ham juda oson böladi. Quyidagi kodda `"a"` va `"c"` elementlari röyxatlar röyxatidan qanday ajratib olinişiga qarang.

```
# numpy
import numpy as np
np_x = np.array(x)
np_x[:, 0]
```

Verguldan oldingi indekslar qatorlarni, keyingilari esa ustunlarni bildiradi. `:` belgisi kesib oliş uçun işlatiladi; bu misolda u Python barcha qatorlarni qamrab olişini bildiradi.

`@instructions`
- `np_baseball` massivining 50-qatorini çop eting.
- `np_baseball` massivining ikkinçi ustunini töliq öz içiga olgan `np_weight_lb` nomli yangi özgaruvçi yarating.
- `np_baseball` massividan 124-beysbolçinin böyini (birinçi ustun) tanlang va çop eting.

`@hint`
- Birinçi topshiriqda 49-qator indeksi kerak! Aniqroği, `[49, :]` dan foydalaning.
- Ikkinçi ustunni töliq tanlaş uçun `[:, 1]` kerak böladi.
- Oxirgi topshiriqda `[123, 0]` dan foydalaning; uni `print()` içiga joylaşni unutmang.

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
msg = "Oldindan belgilangan o‘zgaruvchilarni o‘zgartirishingiz yoki olib tashlashingiz shart emas."
Ex().multi(
    has_import("numpy", same_as = False),
    check_object("np_baseball", missing_msg=msg).has_equal_value(incorrect_msg = msg)
)

Ex().has_printout(0)

Ex().check_object('np_weight_lb').has_equal_value(incorrect_msg = "`np_weight_lb` ni aniqlash uchun `np_baseball[:,1]` dan foydalanishingiz mumkin. Bu birinchi ustunni to‘liq tanlaydi.")

Ex().has_printout(1)

success_msg("Hammasi yaxshi ketmoqda!")
```

---

## 2D arifmetika

```yaml
type: NormalExercise
key: 1c2378b677
lang: python
xp: 100
skills:
  - 2
```

2D `numpy` massivlari ham `numpy` massivlari kabi hisob-kitoblarni elementma-element bajaradi.

`np_baseball` siz uçun yozib qöyilgan; u yana 3 ta ustunli 2D `numpy` massivi bölib, ustunlar böy (dyuymda), vazn (funtda) va yoşni (yillarda) bildiradi. `baseball` oddiy içma-iç röyxat, `updated` esa 2D numpy massivi sifatida mavjud.

`@instructions`
- Siz barça beysbolçilarning böyi, vazni va yoşidagi özgarişlarni qölga kiritdingiz. Ular `updated` nomli 2D `numpy` massivi sifatida mavjud. `np_baseball` va `updated` ni qöşib, natijani çiqarib bering.
- Böy va vazn birliklarini metrik birliklarga (mos ravişda metr va kilogrammga) ötkazmoqçisiz. Avval `0.0254`, `0.453592` va `1` qiymatlaridan iborat `numpy` massivi yarating. Bu massivni `conversion` deb nomlang.
- `np_baseball` ni `conversion` ga köpaytirib, natijani çiqarib bering.

`@hint`
- `np_baseball + updated` ikki `numpy` massivini elementma-element qöşadi.
- `np.array()` yordamida `numpy` massivi yarating; kiritiş maʼlumoti uçta elementli oddiy Python röyxati bölsin.
- `np_baseball * conversion` qöşimça işlemasdan natija beradi. Sinab köring! Uni `print()` çaqiruvi içiga joylaşni unutmang.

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

msg = "Oldindan belgilangan o‘zgaruvchilarni o‘zgartirishingiz yoki olib tashlashingiz shart emas."
Ex().check_object("np_baseball", missing_msg=msg).has_equal_value(incorrect_msg = msg)

Ex().has_printout(0)

Ex().check_correct(
    has_printout(1),
    check_correct(
        check_object('conversion').has_equal_value(),
        check_function('numpy.array', index = 1).check_args(0).has_equal_value()
    )    
)

success_msg("Ajoyib! E’tibor bering, juda oz kod yordamida `numpy` ma’lumotlar tuzilmangizdagi barcha qiymatlarni juda aniq usulda o‘zgartirishingiz mumkin. Bu ma’lumotlar olimi sifatidagi kelajagingizda juda foydali bo‘ladi!")
```

---

## NumPy: Asosiy statistika

```yaml
type: VideoExercise
key: 287995e488
xp: 50
```

`@projector_key`
34495ba457d74296794d2a122c9b6e19

---

## Örtaça va mediana

```yaml
type: NormalExercise
key: 509c588eb6
lang: python
xp: 100
skills:
  - 2
```

Endi maʼlumotlaringizni yaxşiroq tuşuniş uçun `numpy` funksiyalaridan qanday foydalanishni bilasiz. 

Beysbol maʼlumotlari 3 ta ustun (boy, vazn, yoş) va 1015 ta qatordan iborat 2D `numpy` massivida saqlangan. Bu `numpy` massivining nomi `np_baseball`. Ammo maʼlumotlar tuzilmasini özgartirgandan söng, ayrim boy qiymatlari ğayrioddiy darajada balandligini sezdingiz. Körsatmalarga amal qilib, _çet qiymatlar_ bilan işlaganda qaysi umumlaşma statistika eng mos kelishini aniqlań. `np_baseball` dan foydalanishingiz mumkin.

`@instructions`
- `np_baseball` ning birinçi ustuniga teng bölgan `np_height_in` nomli `numpy` massivini yarating.
- `np_height_in` ning örtaça qiymatini çap eting.
- `np_height_in` ning medianasini çap eting.

`@hint`
- 2D `numpy` massivdan qism ajrating: `[:,0]` yeçimning bir qismi.
- Agar `numpy` `np` nomi bilan import qilingan bölsa, NumPy massivining örtaçasini topiş uçun `np.mean()` dan foydalaning. `print()` funksiyasini çaqirişni unutmang.
- Oxirgi körsatma uçun `np.median()` dan foydalaning.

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

Ex().check_object("np_height_in").has_equal_value(incorrect_msg = "`np_baseball`ning birinchi ustunini tanlash uchun `np_baseball[:,0]`dan foydalanishingiz mumkin"),

Ex().check_correct(
    has_printout(0),
    check_function('numpy.mean').has_equal_value()
)

Ex().check_correct(
    has_printout(1),
    check_function('numpy.median').has_equal_value()
)

success_msg("1586 dyuymli o‘rtacha bo‘y to‘g‘ri kelmaydi, shunday emasmi? Biroq, mediana chet qiymatlardan ta’sirlanmaganga o‘xshaydi: 74 dyuym mantiqan to‘g‘ri. Butun ma’lumotlar to‘plamining umumiy taqsimoti haqida tasavvurga ega bo‘lish uchun mediana va o‘rtacha qiymatni tekshirib ko‘rish har doim yaxshi fikr.")
```

---

## Beysbol maʼlumotlarini örganing

```yaml
type: NormalExercise
key: '4409948807'
lang: python
xp: 100
skills:
  - 2
```

Örtaça qiymat va mediana bir-biridan ança farq qilgani uçun MLBʼga şikoyat qilişga qaror qildingiz. Ular xatoni topib, sizga tuzatilgan maʼlumotlarni yuboradi. Maʼlumotlar yana üçta ustunli `np_baseball` 2D NumPy massivi körinişida mavjud.

Muharrirdagi Python skriptida turli umumlaşma statistikalar haqidagi xabarlarni çiqariş kodi allaqaçon mavjud va `numpy` ham `np` sifatida yuklangan. Işni yakunlay olasizmi? `np_baseball` mavjud.

`@instructions`
- Örtaça böyni çiqariş kodi allaqaçon kiritilgan. Böy medianasini hisoblaş kodini töldiring.
- `stddev` ni hisoblaş uçun `np_baseball` ning birinçi ustuniga `np.std()` ni qöllang. 
- Böyi baland öyinçilar oğirroq bölişga moyilmi? `np.corrcoef()` yordamida `np_baseball` ning birinçi va ikkinçi ustunlari orasidagi korrelyatsiyani `corr` da saqlang.

`@hint`
- Medianani hisoblaş uçun `np.median()` dan foydalaning. Avval töğri ustunni tanlaşni unutmang!
- `np.std()` bilan standart oğişni hisoblaşda ham aynı ustunni tanlang.
- Birinçi va ikkinçi ustunlarni tanlaş uçun `np_baseball[:, 0]` va `np_baseball[:, 1]` dan foydalaning; ular `np.corrcoef()` uçun kirivalardir.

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
msg = "Siz oldindan belgilangan `avg` o‘zgaruvchisini o‘zgartirmasligingiz yoki o‘chirib tashlamasligingiz kerak."
Ex().check_object("avg", missing_msg=msg).has_equal_value(incorrect_msg=msg)

missing = "Medianani hisoblash uchun `np.median()` funksiyasidan foydalandingizmi?"
incorrect = "`med` ni hisoblash uchun `np_baseball` ning birinchi ustunini `numpy.median()` ga uzating. Buni qanday bajarish `np.mean()` misolida ko‘rsatilgan."
Ex().check_correct(
  check_object("med").has_equal_value(),
  check_function("numpy.median", index=0, missing_msg=missing).check_args(0).has_equal_value(incorrect_msg=incorrect)
)

missing = "Standart og‘ishni hisoblash uchun `np.std()` funksiyasidan foydalandingizmi?"
incorrect = "`stddev` ni hisoblash uchun `np_baseball` ning birinchi ustunini `numpy.std()` ga uzating. Buni qanday bajarish `np.mean()` misolida ko‘rsatilgan."
Ex().check_correct(
  check_object("stddev").has_equal_value(),
  check_function("numpy.std", index=0, missing_msg=missing).check_args(0).has_equal_value(incorrect_msg=incorrect)
)

missing = "Korrelyatsiyani hisoblash uchun `np.corrcoef()` funksiyasidan foydalandingizmi?"
incorrect1 = "`corr` ni hisoblash uchun `np.corrcoef()` ning birinchi argumenti `np_baseball` ning birinchi ustuni bo‘lishi kerak, xuddi avval qilganingiz kabi."
incorrect2 = "`corr` ni hisoblash uchun `np.corrcoef()` ning ikkinchi argumenti `np_baseball` ning ikkinchi ustuni bo‘lishi kerak. Bu safar `[:,0]` o‘rniga `[:,1]` dan foydalaning."
Ex().check_correct(
  check_object("corr").has_equal_value(),
  check_function("numpy.corrcoef", index=0, missing_msg=missing).multi(
    check_args(0, missing_msg=incorrect1).has_equal_value(incorrect_msg=incorrect1),
    check_args(1, missing_msg=incorrect2).has_equal_value(incorrect_msg=incorrect2)
  )
)

success_msg("Ajoyib ish! Siz mustahkam poydevor yaratdingiz — endi yangi ma’lumotlar ilmi ko‘nikmalaringizdan foydalanib, ko‘proq muammolarni hal qilish va katta hissa qo‘shish vaqti keldi.")
```
