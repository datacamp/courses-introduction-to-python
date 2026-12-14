---
title_meta: 3-bob
title: Funksiyalar va paketlar
description: >-
  Mohir Python dasturchilari yozgan koddan samarali foydalanish uchun
  funksiyalar, metodlar va paketlarni ishlatishni o'rganasiz. Maqsad – murakkab
  masalalarni yechish uchun yoziladigan kod hajmini kamaytirish!
attachments:
  slides_link: 'https://projector-video-pdf-converter.datacamp.com/735/chapter3.pdf'
lessons:
  - nb_of_exercises: 4
    title: Funksiyalar
  - nb_of_exercises: 4
    title: Metodlar
  - nb_of_exercises: 4
    title: Paketlar
---

## Funksiyalar

```yaml
type: VideoExercise
key: 5c5f365930
xp: 50
```

`@projector_key`
1204d914b0e53100529827e07441ee6c

---

## Taniş funksiyalar

```yaml
type: NormalExercise
key: c422ee929b
lang: python
xp: 100
skills:
  - 2
```

Python maʼlumotlar olimi sifatidagi işingizni osonlaştirovi uçun köplab içki funksiyalarni taqdim etadi. Siz ulardan ikkitasini bilasiz: `print()` va `type()`. Maʼlumot turlari örtasida ötiş uçun `str()`, `int()`, `bool()` va `float()` kabi funksiyalar ham bor. Ular haqida [bu yerda](https://docs.python.org/3/library/functions.html) bilib olişingiz mumkin. Bular ham içki funksiyalardir.

Funksiyani çaqiriş oson. `3.0` qiymatining turini olib, natijani yangi `result` özgaruvçisida saqlaş uçun quyidagidan foydalaning:

```
result = type(3.0)
```

`@instructions`
- `var1` turini çiqariş uçun `print()` va `type()` funksiyalaridan birgalikda foydalaning.
- `var1` [röyxati uzunligini](https://docs.python.org/3/library/functions.html#len) oliş uçun `len()` funksiyasidan foydalaning. Natijani darhol çiqariş uçun uni `print()` çaqiruvi içiga joylang.
- `var2` qiymatini [butun songa](https://docs.python.org/3/library/functions.html#int) aylantiriş uçun `int()` funksiyasidan foydalaning. Natijani `out2` özgaruvçisida saqlang.

`@hint`
- `type()` funksiyasini şunday çaqiring: `type(var1)`.
- `print()` funksiyasini avvalgidek çaqiring. Çiqarmoqçi bölgan özgaruvçini qavs içiga yozing.
- `int(x)` ifodasi `x` qiymatini butun songa aylantiradi.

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
msg = "Oldindan belgilangan o‘zgaruvchilarni o‘zgartirishingiz yoki olib tashlashingiz shart emas."
Ex().check_object("var1", missing_msg=msg).has_equal_value(incorrect_msg=msg)
Ex().check_object("var2", missing_msg=msg).has_equal_value(incorrect_msg=msg)

patt = "__JINJA__:Make sure to print out the %s of `var1` with `{{sol_call}}`."
Ex().has_printout(0, not_printed_msg = patt % 'type')
Ex().has_printout(1, not_printed_msg = patt % 'length')

int_miss_msg = "`var2` ni butun songa aylantirish uchun `int()` dan foydalandingizmi?"
int_incorr_msg = "`var2` ni `int()` ga uzatdingizmi?"
Ex().check_correct(
  check_object("out2").has_equal_value(incorrect_msg="`int()` ni to‘g‘ri chaqirdingiz; endi ushbu chaqiruv natijasini `out2` ga tayinlaganingizga ishonch hosil qiling."),
  check_function("int", missing_msg=int_miss_msg).has_equal_value(incorrect_msg=int_incorr_msg)
)
success_msg("Ajoyib! `len()` funksiyasi juda foydali; u satrlardagi belgilar sonini hisoblash uchun ham ishlaydi!")
```

---

## Yordam!

```yaml
type: MultipleChoiceExercise
key: 679b852978
lang: python
xp: 50
skills:
  - 2
```

Python funksiyasining nomini bilsangiz ham, undan qanday foydalanişni aniqlaşga töğri kelişi mumkin. Qiziği, funksiya haqida maʼlumot oliş uçun boşqa bir funksiyadan foydalanasiz: `help()`. IPythonʼda esa funksiya nomidan oldin `?` belgisi bilan ham maʼlumot oliş mumkin.

Masalan, `max()` funksiyasi haqida maʼlumot oliş uçun quyidagilardan birini kiritişingiz mumkin:

```
help(max)
?max
```

IPython Shell yordamida `pow()` [hujjatlarini](https://docs.python.org/3/library/functions.html#pow) oçing. Buning uçun `?pow` yoki `help(pow)` ni yozib, **Enter** tugmasini bosing.

Quyidagi fikrlardan qaysi biri töğri?

`@possible_answers`
- `pow()` uçta argument qabul qiladi: `base`, `exp` va `mod`. `mod` berilmasa, funksiya xato qaytaradi.
- `pow()` uçta majburiy argument qabul qiladi: `base`, `exp` va `None`.
- `pow()` uçun `base` va `exp` argumentlari majburiy, `mod` esa ixtiyoriy.
- `pow()` ikkita argument qabul qiladi: `exp` va `mod`. `exp` berilmasa, xato yuz beradi.

`@hint`
- Ixtiyoriy argumentlarga `=` yordamida standart qiymat beriladi. Argument körsatilmasa, funksiya şu qiymatdan foydalanadi.

`@pre_exercise_code`
```{python}

```

`@sct`
```{python}
msg1 = "Unchalik to‘g‘ri emas. Qiymat ko‘rsatmasangiz, `mod` uchun standart qiymat ishlatiladi."
msg2 = "Noto‘g‘ri. `mod` argumentining standart qiymati `None`."
msg3 = "Ajoyib! `help()` funksiyasidan foydalanish funksiyalar qanday ishlashini tushunishga va ularning to‘liq imkoniyatlarini ochishga yordam beradi!"
msg4 = "Noto‘g‘ri. `pow()` uchta argument qabul qiladi, ulardan birining standart qiymati bor."
Ex().has_chosen(3, [msg1, msg2, msg3, msg4])
```

---

## Bir neçta argument

```yaml
type: NormalExercise
key: e30486d7c1
lang: python
xp: 100
skills:
  - 2
```

Oldingi maşqda `help()` yordamida hujjatlarni körib, ixtiyoriy argumentlarni aniqladingiz. Endi bundan `sorted()` funksiyasining işlaşini özgartiriş uçun foydalanasiz.

IPython Shellʼga `help(sorted)` deb yozib, `sorted()` funksiyasining [hujjatlarini](https://docs.python.org/3/library/functions.html#sorted) körib çiqing.

`sorted()` uçta argument qabul qilişini körasiz: `iterable`, `key` va `reverse`. Bu maşqda `key` ni emas, faqat `iterable` va `reverse` ni körsatişingiz kerak.

Siz uçun ikkita röyxat yaratilgan.

Ularni birleştirib, kamayiş tartibida saralay olasizmi?

`@instructions`
- `+` yordamida `first` va `second` tarkibini `full` nomli yangi röyxatga birleştiring.
- `full` uçun `sorted()` funksiyasini çaqiring va `reverse` argumentini `True` deb körsating. Saralangan röyxatni `full_sorted` nomi bilan saqlang.
- Yakunda `full_sorted` ni çiqaring.

`@hint`
- `first` va `second` ni ikkita son kabi qöşing va natijani `full` ga saqlang.
- `sorted()` funksiyasiga ikkita argument bering: `full` va `reverse=True`.
- Özgaruvçini çiqariş uçun `print()` dan foydalaning.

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
msg = "`first` va `second` o‘zgaruvchilarini o‘zgartirishingiz yoki olib tashlashingiz shart emas."
Ex().multi(
  check_object("first", missing_msg=msg).has_equal_value(incorrect_msg=msg),
  check_object("second", missing_msg=msg).has_equal_value(incorrect_msg=msg)
)
Ex().check_correct(
  check_object("full_sorted").has_equal_value(incorrect_msg="`sorted()` funksiyasini chaqirish natijasini `full_sorted` ga tayinlaganingizga ishonch hosil qiling."),
  check_function("sorted").multi(
    check_args(0).has_equal_value(),
    check_args('reverse').has_equal_value()
  )
)

success_msg("Ajoyib! Python metodlari haqidagi videoni tomosha qiling.")
```

---

## Metodlar

```yaml
type: VideoExercise
key: 2b66cb66b1
xp: 50
```

`@projector_key`
8e387776f3a264a745128b68aa8d8f83

---

## Satr metodlari

```yaml
type: NormalExercise
key: 4039302ee0
lang: python
xp: 100
skills:
  - 2
```

Satrlarda köp metodlar mavjud. Ulardan baʼzilarini örganiş uçun körsatmalarga diqqat bilan amal qiling. Batafsilroq bilmoqçi bölsangiz, IPython Shell'da `help(str)` deb yozing.

Tajriba ötkazişingiz uçun `place` satri yaratilgan.

`@instructions`
- `place` satrida `.upper()` [metodini](https://docs.python.org/3/library/stdtypes.html#str.upper) qöllang va natijani `place_up` özgaruvçisiga saqlang. Metodni çaqiriş uçun avvalgi videoda örgangan sintaksisdan foydalaning.
- `place` va `place_up` özgaruvçilarini çop eting. Ikkalasi ham özgardimi?
- `place` satrida `.count()` metodini çaqiring va unga `'o'` harfini argument sifatida berib, `place` içidagi o harflari sonini çop eting. Gap `"place"` sözi haqida emas, `place` özgaruvçisi haqida ketmoqda!

`@hint`
- `place` satrida `.upper()` metodini qöşimça argumentlarsiz çaqiriş mumkin.
- `x` özgaruvçisini çop etiş uçun `print(x)` deb yozing.
- Natijani çop etiş uçun `place.count(____)` çaqiruvini `print()` funksiyasi içiga joylaşni unutmang.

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
msg = "Oldindan belgilangan o‘zgaruvchilarni o‘zgartirishingiz yoki olib tashlashingiz shart emas."
Ex().check_object("place", missing_msg=msg).has_equal_value(incorrect_msg=msg)

patt = "`%s` ni chop etishni unutmang."
Ex().has_printout(0, not_printed_msg=patt % "place")
Ex().check_correct(
    has_printout(1, not_printed_msg=patt % "place_up"),
    check_correct(
        check_object("place_up").has_equal_value(incorrect_msg="`place.upper()` chaqiruvingiz natijasini `place_up` ga tayinlang."),
        check_function("place.upper", signature=False)
    )
)    

# check count of place
Ex().check_correct(
  has_printout(2, not_printed_msg = "`place` dagi o harflari sonini to‘g‘ri hisoblandingiz; endi natijani chop etish uchun `place.count('o')` chaqiruvini `print()` funksiyasiga o‘rashni unutmang."),
  check_function("place.count", signature=False).check_args(0).has_equal_value()
)

success_msg("Ajoyib! Chop etilgan natijalardan `upper()` metodi chaqirilgan obyektni o‘zgartirmasligini ko‘rishingiz mumkin. Keyingi mashqda ro‘yxatlar bilan ishlaganda bu boshqacha bo‘ladi!")
```

---

## Röyxat metodlari

```yaml
type: NormalExercise
key: 0dbe8ed695
lang: python
xp: 100
skills:
  - 2
```

Metodlarga ega bö‌lgan yagona Python turi satrlar emas. Röyxatlar, haqiqiy sonlar, butun sonlar va mantiqiy qiymatlar ham bir qança foydali metodlarga ega. Bu maşqda quyidagilarni sinab körasiz:

- `.index()` yordamida röyxatda kiritilgan qiymatga mos keladigan birinçi element indeksini va
- `.count()` yordamida element röyxatda neça marta uçraşini aniqlaş.

Siz uyning turli qismlari maydonlari keltirilgan `areas` röyxati bilan işlaysiz.

`@instructions`
- `areas` röyxatidagi `20.0` ga teng element indeksini oliş uçun `.index()` metodidan foydalaning. Bu indeksni çap eting.
- Röyxatda `9.50` neça marta uçraşini aniqlaş uçun `areas` da `.count()` metodini çaqiring. Bu sonni ham çap eting.

`@hint`
- Indeksni çap etiş uçun `areas.index(___)` çaqiruvini `print()` funksiyasi içiga joylang.
- Röyxatda `x` elementi neça marta uçraşini çap etiş uçun `areas.count(___)` çaqiruvini `print()` funksiyasi içiga joylang.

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
predef_msg = "Oldindan belgilangan `areas` roʻyxatini oʻzgartirishingiz yoki olib tashlashingiz shart emas."

Ex().check_object("areas", missing_msg=predef_msg).has_equal_value(incorrect_msg=predef_msg)

Ex().check_function("print", index=0).check_args(0).check_function('areas.index', signature=False).check_args(0).has_equal_value()


Ex().check_function("print", index=1).check_args(0).check_function('areas.count', signature=False).has_equal_value()

success_msg("Ajoyib! Bular chaqirilgan roʻyxatni oʻzgartirmaydigan `list` metodlariga misollar edi.")
```

---

## Röyxat metodlari (2)

```yaml
type: NormalExercise
key: 1fbeab82d0
lang: python
xp: 100
skills:
  - 2
```

Röyxat metodlarining aksariyati özi çaqirilgan röyxatni özgartiradi. Masalan:

- `.append()` özi çaqirilgan röyxatga element qöşadi,
- `.remove()` röyxatda kiritiş qiymatiga mos keladigan birinçi elementni [öçiradi](https://docs.python.org/3/library/stdtypes.html#typesseq-mutable),
- `.reverse()` esa özi çaqirilgan röyxat elementlarining tartibini [teskari qiladi](https://docs.python.org/3/library/stdtypes.html#typesseq-mutable).

Siz uy qismlarining maydonlari keltirilgan `areas` röyxati bilan işlaysiz.

`@instructions`
- Hovuz uyi va garaj maydonlarini yana qöşiş uçun `.append()` metodidan ikki marta foydalaning: mos ravişda `24.5` va `15.45`. Ularni aynan şu tartibda qöşing.
- `areas` röyxatini çop eting.
- `areas` röyxati elementlari tartibini teskari qiliş uçun `.reverse()` metodidan foydalaning.
- `areas` röyxatini yana bir bor çop eting.

`@hint`
- Birinçi topshiriq uçun `areas.append(___)` çaqiruvidan ikki marta foydalaning.
- `x` özgaruvçisini çop etiş uçun `print(x)` deb yozing.
- `.reverse()` metodi qöşimça kiritiş qiymatlarini talab qilmaydi; nuqta va boş qavslardan foydalaning: `.reverse()`.
- `x` özgaruvçisini çop etiş uçun `print(x)` deb yozing.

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

success_msg("Ajoyib!")
```

---

## Paketlar

```yaml
type: VideoExercise
key: ab96a17c5e
xp: 50
```

`@projector_key`
cedcfb34350be8545599768f96695cdd

---

## Paketni import qiliş

```yaml
type: NormalExercise
key: 7432a6376f
lang: python
xp: 100
skills:
  - 2
```

Aytaylik, siz aylana uzunligi va doira yuzasini hisoblamoqçisiz. Formulalar quyidagiça:

$$C = 2 \pi r$$
$$A = \pi r^2 $$

`pi` qiymatini qölda kiritiş örniga, bu qiymat mavjud bölgan `math` paketidan foydalanishingiz mumkin

Eslatma: `**` – darajaga kötariş belgisi. Masalan, `3**4` – `3` ning `4`-darajasi bölib, natija `81` ga teng.

`@instructions`
- `math` paketini import qiling.
- `math.pi` yordamida aylana uzunligini hisoblang va uni `C` da saqlang.
- `math.pi` yordamida doira yuzasini hisoblang va uni `A` da saqlang.

`@hint`
- `import math` yordamida paketni import qilib, `pi` qiymatiga `math.pi` orqali murojaat qilişingiz mumkin.
- `C` ni topiş uçun topşiriq matnidagi formuladan foydalaning. `*` belgisini işlating
- `A` ni topiş uçun topşiriq matnidagi formuladan foydalaning. `*` va `**` belgilarini işlating.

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
patt = "`%s` hisobi to‘liq to‘g‘ri emas. `math.pi` dan foydalaning."
Ex().multi(
  has_import('math', same_as=False),
  check_object('C').has_equal_value(incorrect_msg=patt%'C'),
  check_object('A').has_equal_value(incorrect_msg=patt%'A')
)

Ex().multi(
  has_printout(0, not_printed_msg = "__JINJA__:Aylana uzunligini chiqarish uchun `{{sol_call}}` ni qoldiring."),
  has_printout(1, not_printed_msg = "__JINJA__:Yuzani chiqarish uchun `{{sol_call}}` ni qoldiring.")
)

success_msg("Ajoyib! Paketlardagi funksiyalardan foydalanishni bilsangiz, ko‘plab Python dasturchilarining imkoniyatlari sizning qo‘lingizda bo‘ladi!")
```

---

## Tanlab import qiliş

```yaml
type: NormalExercise
key: fe65eff50a
lang: python
xp: 100
skills:
  - 2
```

`import math` kabi umumiy importlar `math` paketining **barça** funksiyalaridan foydalaniş imkonini beradi. Agar paketning faqat muayyan qismidan foydalansangiz, uni tanlab import qilişingiz mumkin:

```
from math import pi
```

Yana bir bor urinib köring, ammo bu safar faqat `pi` dan foydalaning.

`@instructions`
- `math` paketidan faqat `pi` funksiyasini tanlab import qiling.
- `pi` yordamida aylana uzunligini hisoblang va `C` da saqlang.
- `pi` yordamida doira yuzini hisoblang va `A` da saqlang.

`@hint`
- Tanlab import qiliş uçun `from math import pi` dan foydalaning.
- Endi `pi` ni özini işlatishingiz mumkin!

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
patt = "`%s` hisob-kitobingiz unchalik to‘g‘ri emas. Faqat `pi` dan foydalanganingizga ishonch hosil qiling."

Ex().has_import("math.pi", not_imported_msg = "`pi` ni `math` paketidan import qiling. `from ___ import ___` yozuvidan foydalanishingiz kerak.",)

Ex().multi(
  check_object('C').has_equal_value(incorrect_msg=patt%'C'),
  check_object('A').has_equal_value(incorrect_msg=patt%'A')
)

Ex().multi(
  has_printout(0, not_printed_msg = "__JINJA__:Aylana uzunligini chiqarish uchun `{{sol_call}}` ni saqlab qoling."),
  has_printout(1, not_printed_msg = "__JINJA__:Yuzani chiqarish uchun `{{sol_call}}` ni saqlab qoling.")
)

success_msg("Ajoyib! Keyingi mashqqa o‘ting.")
```

---

## Import qilişning turli usullari

```yaml
type: MultipleChoiceExercise
key: f1b2675a2a
lang: python
xp: 50
skills:
  - 2
```

Pythonʼga paket va modullarni import qilişning bir neça usuli bor. Import qiliş usuliga qarab, turli Python kodlaridan foydalanasiz.

Faraz qiling, siz `scipy` paketining `linalg` içki paketidagi `inv()` [funksiyasidan](https://docs.scipy.org/doc/scipy/reference/generated/scipy.linalg.inv.html) foydalanmoqçisiz. Funksiyani quyidagiça işlatmoqçisiz:

```
my_inv([[1,2], [3,4]])
```

Yuqoridagi kodni xatosiz işga tuşiriş uçun qaysi `import` buyrüğü kerak?

`@possible_answers`
- `import scipy`
- `import scipy.linalg`
- `from scipy.linalg import my_inv`
- `from scipy.linalg import inv as my_inv`

`@hint`
- IPython muhitida turli import buyruqlarini sinab köring va qaysi biri `my_inv([[1, 2], [3, 4]])` qatorini xatosiz işga tuşirişini aniqlaŋ. Yozgan kodni işga tuşiriş uçun **enter** tugmasini bosing.

`@pre_exercise_code`
```{python}

```

`@sct`
```{python}
msg1 = msg2 = msg3 = "Noto‘g‘ri, qayta urinib ko‘ring. IPython shell’da turli import bayonotlarini sinab ko‘ring va qaysi biri `my_inv([[1, 2], [3, 4]])` qatori xatolarsiz bajarilishiga olib kelishini aniqlang."
msg4 = "To‘g‘ri! `as` kalit so‘zi import qilayotgan funksiyangiz uchun mahalliy nom yaratish imkonini beradi: endi `inv()` funksiyasidan `my_inv()` nomi bilan foydalanishingiz mumkin."
Ex().has_chosen(4, [msg1, msg2, msg3, msg4])
```
