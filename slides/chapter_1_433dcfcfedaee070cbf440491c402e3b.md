---
title: Insert title here
key: 433dcfcfedaee070cbf440491c402e3b
video_link:
  mp3: >-
    https://videos.datacamp.com/mp3/translations/course_735/uz-UZ/dc8958ca-cff0-4889-a1d3-27d02b737ed7-c2814012dc8a3887af10560858475066.mp3
---

## Özgaruvçilar va turlar

```yaml
type: TitleSlide
key: dc8b62f1c8
```

`@lower_third`
name: Hugo Bowne-Anderson
title: Data Scientist at DataCamp

`@script`
Barakalla va yana xuş kelibsiz! Python ajoyib kalkulyator ekanini kördik. Ammo murakkabroq hisob-kitoblar uçun kod yoziş jarayonida qiymatlarni "saqlaş" kerak böladi.

---

## Özgaruvçi

```yaml
type: FullSlide
key: 36ec318b41
```

`@part1`
- Aniq, harf registriga boğliq nom

- Qiymatni özgaruvçi nomi orqali oliş{{1}}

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
Buning uçun özgaruvçi yaratişingiz va unga katta-kiçik harflar farqlanadigan nom berişingiz mumkin. Özgaruvçini yaratganingizdan söng, uning nomini yoziş orqali qiymatini olasiz.

Aytaylik, böyingiz va vazningizni metrik birliklarda ölçadingiz: böyingiz bir butun yüzdan yetmiş töqqiz metr, vazningiz esa oltmiş sakkiz butun öndan yetti kilogramm. Bu qiymatlarni tenglik belgisi yordamida height va weight nomli ikkita özgaruvçiga özlaştirishingiz mumkin:

Endi height özgaruvçisining nomini yozsangiz,

Python özgaruvçi nomini qidiradi, uning qiymatini oladi va ekranga çiqaradi.

---

## BMIʼni hisoblaş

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
Endi tana massasi indeksi, yaʼni BMIʼni hisoblaymiz. U quyidagiça hisoblanadi: vazn kilogrammda, böy esa metrda körsatiladi. Buni qiymatlarning özi bilan hisoblaşingiz mumkin, lekin bu yerdagidek height va weight özgaruvçilaridan ham foydalansangiz böladi. Özgaruvçi nomini har safar yozganingizda, Pythonʼdan uni özgaruvçinin haqiqiy qiymati bilan almaştirişni söraysiz. weight oltmiş sakkiz butun öndan yettiga, height esa bir butun yüzdan yetmiş töqqizga teng.

Nihoyat, bu variantda Python natijani yangi bmi özgaruvçisida saqlaydi. Endi bmi avval hisoblagan qiymatingizga teng.

Pythonʼda özgaruvçilardan doim foydalaniladi. Ular kodni qayta işga tuşirişga yordam beradi.

---

## Qayta hesablaniş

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
Aytaylik, height, weight va bmi özgaruvçilarini yaratadigan kod skriptda mana bunday yozilgan. Endi bmiʼni boşqa vazn uçun qayta hisoblamoqçi bölsangiz,

---

## Qayta hesablaniş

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
weight özgaruvçisining qiymatini özgartirib, skriptni qayta işga tuşiriş kifoya. Shunda bmi ham özgaradi, çunki weight özgaruvçisining qiymati ham özgardi.

Hozirgaça faqat height va weight kabi sonli qiymatlar bilan işladik.

---

## Python turlari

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
Pythonʼda bu sonlarning har biri muayyan turga ega. Qiymatning turini type funksiyasi yordamida tekşirishingiz mumkin. bmi qiymatimizning turini körmoqçi bölsangiz, type deb yozing va qavs içiga bmiʼni kiriting. Uning turi float ekanini körasiz – bu Pythonʼda haqiqiy sonni, yaʼni butun va kasr qismlarga ega bölişi mumkin bölgan sonni ifodalaydi. Pythonʼda butun sonlar uçun ham tur bor: mana bu misoldagi kabi int.

Lekin maʼlumotlar ilmi bilan şuğullaniş uçun int va float turlarining özi yetarli emas.

---

## Python turlari (2)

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
Pythonʼda yana juda köp maʼlumot turlari bor. Eng köp uçraydiganlari matnli satr va mantiqiy turlardir.

Matnli satr Pythonʼda matnni ifodalaydi. Misollarda körganingizdek, matnli satr yaratiş uçun qöş tirnoqdan ham, yakka tirnoqdan ham foydalanishingiz mumkin. Bu yerdagi oxirgi özgaruvçinin turini ekranga çiqarsangiz, u str ekanini körasiz – bu matnli satrning qisqartmasi.

Mantiqiy tur True yoki False qiymatiga ega bölişi mumkin. Kundalik tilda ularni "Ha" va "Yöq" deb tasavvur qilişingiz mumkin. Kelajakda mantiqiy qiymatlar, masalan, maʼlumotlarni filtrlăşda juda qöl keladi.

Python maʼlumot turlarining öziga xos jihati bor.

---

## Python turlari (3)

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

- Turğa qarab natija farq qiladi!{{3}}

`@script`
Ikkita butun sonni qöşadigan kod qatoriga, söng ikkita matnli satrni qöşadigan kod qatoriga qarang.

Butun sonlarning qiymatlari qöşildi, matnli satrlar esa bir-biriga birlaştirildi. Qöşiş operatori turli maʼlumot turlari bilan turliça işladi. Bu umumiy tamoyil: kodning qanday işlaşi siz işlayotgan turlarga boğliq.

Keyingi maşqlarda ilk özgaruvçilaringizni yaratasiz va Pythonʼning ayrim maʼlumot turlari bilan tajriba qilasiz. Keyingi videoda körüşamiz – unda röyxatlar haqida batafsil gaplaşamiz.

---

## Keling, maşq qilaylik!

```yaml
type: FinalSlide
key: b7fc40db4d
```

`@script`
Endi kod yozişni boşlaymiz! Keyingi bobda yana ham ajoyib Python grafiklarini yaratasiz – siz bilan u yerda körüşişni intiqlik bilan kutaman.
