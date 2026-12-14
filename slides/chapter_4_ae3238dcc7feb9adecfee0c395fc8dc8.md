---
title: Insert title here
key: ae3238dcc7feb9adecfee0c395fc8dc8
video_link:
  mp3: >-
    https://videos.datacamp.com/mp3/translations/course_735/uz-UZ/a3157290-1f62-4cf6-9bdf-2f7e1d683dc1-c8ddb9711fe1f87e76bda2ca837f5785.mp3
---

## 2D NumPy massivlari

```yaml
type: TitleSlide
key: 0cc8abf493
```

`@lower_third`
name: Hugo Bowne-Anderson
title: Data Scientist at DataCamp

`@script`
Barakalla, juda yaxshi! Endi oldingi videodagi numpy massivlarini qayta yaratamiz.

---

## NumPy massivlari turi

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
Bu massivlarning turini sörasangiz, Python ularning numpy.ndarray ekanini aytadi. numpy va nuqta bu tur numpy paketida aniqlanganini bildiradi. ndarray esa n ölçamli massiv degani. np_height va np_weight massivlari bir ölçamli, ammo ikki, uç, hatto yetti ölçamli massivlar yaratiş ham mumkin! Bu videoda esa ikki ölçam bilan çeklanamiz.

---

## 2D NumPy massivlari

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
(2, 5) # 2 rows, 5 columns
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
Ikki ölçamli numpy massivini oddiy Python röyxatlar röyxatidan yaratişingiz mumkin. Keling, oilangizning böy va vazn maʼlumotlari uçun bitta numpy massivini şu tarzda yaratamiz.

Agar hozir np_2dʼni çap etsangiz, uning töğri törtburçakli maʼlumotlar tuzilmasi ekanini körasiz: röyxatdagi har bir içki röyxat ikki ölçamli numpy massividagi bir qatorga mos keladi. np_2d.shape orqali haqiqatan ham ikkita qator va beşta ustun borligini körişingiz mumkin. shape – np2d massivining atributi bölib, maʼlumotlar tuzilmasi haqida köproq maʼlumot beradi.

Eʼtibor bering, atributga murojaat qiliş sintaksisi metodni çaqirişga öxşaydi, lekin ular bir xil emas! Esingizda bölsin, metodlardan keyin dumaloq qavslar böladi, atributlarda esa, körib turganingizdek, bunday emas.

Ikki ölçamli massivlarga ham NumPy qoidasi amal qiladi: massiv faqat bitta turdagi maʼlumotlarni saqlaşi mumkin. Agar bitta float qiymatini stringʼga özgartirsangiz, bir xil turdagi massiv hosil bölişi uçun barça elementlar stringʼga ötkaziladi.

---

## Elementlarni tanlaş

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
Ikki ölçamli numpy massivini takomillaştirilgan röyxatlar röyxati deb tasavvur qilişingiz mumkin: avval körsatganimdek, massivlar ustida hisoblaşlar bajariş va elementlarni yanada qulayroq tanlaş mumkin.

Faraz qilaylik, sizga birinçi qator va undagi uçinçi element kerak. Qatorni tanlaş uçun kvadrat qavs içiga nol indeksini yozasiz. Indekslash noldan boşlanişini unutmang.

Keyin uçinçi elementni tanlaş uçun ayni murojaatga yana bir juft qavs qöşasiz, bu safar içiga ikki indeksini yozasiz,

---

## Elementlarni tanlaş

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
mana bunday. Aslida siz avval qatorni tanlaysiz, söng oşa qatordan yana bir elementni tanlaysiz.

Bitta juft kvadrat qavs va vergul yordamida tanlaşning boshqa usuli ham bor. Bu murojaat avvalgisi bilan aynan bir xil qiymatni qaytaradi. Verguldan oldingi qiymat qatorni, undan keyingisi esa ustunni bildiradi. Siz körsatgan qator va ustun kesişmasidagi qiymat qaytariladi. Körenib qolsangiz, bu sintaksis tuşunarliroq bölib, köproq imkoniyatlar açadi.

---

## Elementlarni tanlaş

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
Faraz qilaylik, siz oilaning ikkinçi va uçinçi aʼzolari böyi va vaznini tanlamoqçisiz. Sizga ikkala qator ham kerak, şuning uçun verguldan oldin ikki nuqta qöyasiz. Faqat ikkinçi va uçinçi ustunlar kerakligi uçun verguldan keyin birdan uçgaça bölgan indekslarni yozasiz. Esingizda bölsin, uçinçi indeks bu yerga kirmaydi. Kesişma natijasida ikki qatorli va ikki ustunli ikki ölçamli massiv hosil böladi:

Xuddi şunday, barça oila aʼzolarining vaznini bunday tanlaşingiz mumkin: faqat ikkinçi qator kerak, şuning uçun verguldan oldin birni yozasiz. Barça ustunlar kerakligi uçun verguldan keyin ikki nuqta qöyasiz. Kesişma natijasida butun ikkinçi qator olinadi.

Nihoyat, ikki ölçamli numpy massivlarida ham, bir ölçamli massivlardagi kabi, har bir element ustida hisoblaşlarni bajariş mumkin. Buni

---

## Keling, maşq qilaylik!

```yaml
type: FinalSlide
key: 6047b27c09
```

`@script`
maşqlarda ikki ölçamli numpy massivlarini yaratiş va ulardan elementlarni tanlaş bilan birga sinab körişingiz mumkin! Qiziq-a
