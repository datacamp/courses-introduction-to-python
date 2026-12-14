---
title_meta: 1-bob
title: Python asoslari
description: >-
  Pythonʼning asosiy tushunchalari bilan tanishing. Pythonʼdan interaktiv tarzda
  va skript yordamida foydalanishni o'rganing. Ilk o'zgaruvchilaringizni
  yarating va Pythonʼning asosiy maʼlumot turlari bilan tanishing.
attachments:
  slides_link: 'https://projector-video-pdf-converter.datacamp.com/735/chapter1.pdf'
free_preview: true
lessons:
  - nb_of_exercises: 3
    title: 'Salom, Python!'
  - nb_of_exercises: 5
    title: O'zgaruvchilar va turlar
---

## Salom, Python!

```yaml
type: VideoExercise
key: f644a48d5d
xp: 50
```

`@projector_key`
d8fcd4c930027fa4e1c3870c7e7e0ff1

---

## Ilk Python kodingiz

```yaml
type: NormalExercise
key: bdc52f0e19
lang: python
xp: 100
skills:
  - 2
```

Ilk Python kodingizni işga tuşiriş vaqti keldi!

Kodga öting va natijani köriş uçun kodni işga tuşiriş tugmasini bosing.

`@instructions`
- `print(5 / 8)` natijasini köriş uçun kodni işga tuşiriş tugmasini bosing.

`@hint`
- Natijani körib çiqişga vaqtingiz bölişi uçun javobni yuborişdan oldin kodni işga tuşiring.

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
Ex().has_printout(0, not_printed_msg = "__JINJA__: `{{sol_call}}`dan `5 / 8`ni chiqarish uchun foydalandingizmi?")
success_msg("Ajoyib! Keyingisiga o‘ting!")
```

---

## Python kalkulyator sifatida

```yaml
type: NormalExercise
key: 0f7c039428
lang: python
xp: 100
skills:
  - 2
```

Python oddiy hisob-kitoblarni bajariş uçun juda qulay. Unda qöşiş, ayiriş, köpaytiriş va böliş amallarini bajariş mumkin.

Skriptdagi kodda bir neçta misol berilgan.

Endi özingiz kod yozib, maşq qiliş navbati sizda.

`@instructions`
- `# Subtraction` ostida `5` dan `5` ni ayiriş natijasini `print()` yordamida ekranga chiqaring.
- `# Multiplication` ostida `3` ni `5` ga köpaytiriş natijasini ekranga chiqaring.

`@hint`
- Natijani ekranga çiqariş uçun `print()` funksiyasidan foydalaning.
- Ayiriş uçun `-`, köpaytiriş uçun esa `*` belgisidan foydalaning.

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
Ex().has_printout(0, not_printed_msg = "`print(4 + 5)` yordamida yig‘indining natijasini chop etdingizmi?")

Ex().has_printout(1, not_printed_msg = "`print(5 - 5)` yordamida ayirish natijasini chop etdingizmi?")

Ex().has_printout(2, not_printed_msg = "`print(3 * 5)` yordamida ko‘paytirish natijasini chop etdingizmi?")

Ex().has_printout(3, not_printed_msg = "`print(10 / 2)` yordamida bo‘lish natijasini chop etdingizmi?")

success_msg("To‘g‘ri! Python hisob-kitoblarni bajarishda yordam beradi, bu esa ma’lumotlar bilan ishlash ko‘nikmalarimizni rivojlantirib borganimizda tahlil uchun foydali bo‘ladi.")
```

---

## Özgaruvçilar va turlar

```yaml
type: VideoExercise
key: c2e396792e
xp: 50
```

`@projector_key`
433dcfcfedaee070cbf440491c402e3b

---

## Özgaruvçiga qiymat özlaş

```yaml
type: NormalExercise
key: 4bf65ad83e
lang: python
xp: 100
skills:
  - 2
```

Pythonʼda özgaruvçi qiymatga nom orqali murojaat qiliş imkonini beradi. Qiymati `5` bölgan `x` özgaruvçisini yaratiş uçun quyidagi kabi `=` belgisidan foydalanasiz:

```
x = 5
```

Endi `5` qiymatining örniga özgaruvçi nomi `x` dan foydalanishingiz mumkin.

Unutmang, Pythonʼda `=` _özlaş_ maʼnosini bildiradi, u tenglikni tekşirmaydi! Maşqda `____` örniga öz kodingizni yozib, buni sinab köring.

`@instructions`
- Qiymati `100` bölgan `savings` özgaruvçisini yarating.
- Skriptga `print(savings)` deb yozib, bu özgaruvçini tekşiring.

`@hint`
- `savings` özgaruvçisini yaratiş uçun `savings = 100` deb yozing.
- `savings` özgaruvçisini yaratganingizdan söng `print(savings)` deb yozişingiz mumkin.
- Yakuniy kodingizda birorta ham `____` qolmasligi kerak.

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
Ex().check_object("savings").has_equal_value(incorrect_msg="`savings` o‘zgaruvchisiga `100` qiymatini bering.")
Ex().has_printout(0, not_printed_msg = "Yaratgan `savings` o‘zgaruvchingizni `print(savings)` yordamida ekranga chiqaring.")
success_msg("Ajoyib! Endi bu o‘zgaruvchi bilan hisob-kitob qilib ko‘ramiz!")
```

---

## Özgaruvçilar bilan hisoblaş

```yaml
type: NormalExercise
key: ff06cedeb4
lang: python
xp: 100
skills:
  - 2
```

Endi jamğarma uçun özgaruvçi yaratdingiz, keling, pul yiğişni boşlaymiz!

Hisob-kitoblarda qiymatlarning özi örniga özgaruvçilardan foydalanishingiz mumkin.

Har oy $10 yiğsangiz, tört oydan keyin qança pulingiz böladi?

`@instructions`
- Qiymati `10` ga teng `monthly_savings` va qiymati `4` ga teng `num_months` özgaruvçilarini yarating.
- `monthly_savings` ni `num_months` ga köp AYTIRING va natijani `new_savings` ga belgilang.
- `new_savings` qiymatini çap eting.

`@hint`
- Özgaruvçilar bilan sonlar kabi hisoblaş mumkin, şuning uçun `10 * 4` ifodasidagi sonlarni özgaruvçilar bilan almaştiring!
- `new_savings` miqdorini körş uçun `print()` dan foydalaning.
- Özgaruvçi nomlarini töğri yozişga eʼtibor bering!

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
Ex().check_object("monthly_savings").has_equal_value(incorrect_msg = "`monthly_savings = 10` yordamida `monthly_savings` ga `10` qiymatini saqladingizmi?")
Ex().check_object("num_months").has_equal_value(incorrect_msg = "`num_months = 4` yordamida `num_months` ga `4` qiymatini saqladingizmi?")
Ex().check_object("new_savings").has_equal_value(incorrect_msg = "Ko‘paytirish uchun to‘g‘ri o‘zgaruvchilar va belgilarni ishlatdingizmi? `monthly_savings * num_months` kutilgan edi, ammo boshqa qiymat olindi.")
# Ex().check_object("total_savings").has_equal_value(incorrect_msg = "Qo‘shish uchun to‘g‘ri o‘zgaruvchilar va belgilarni ishlatdingizmi? `savings + new_savings` kutilgan edi, ammo boshqa qiymat olindi.")

Ex().has_printout(0, not_printed_msg="Skript oxirida `new_savings` ni chiqarishni unutmang.")

success_msg("Sizda yangi jamg‘armada $40 bor!")
```

---

## Boşqa özgaruvçi turlari

```yaml
type: NormalExercise
key: 006b48561f
lang: python
xp: 100
skills:
  - 2
```

Oldingi maşqda siz Pythonʼning butun son maʼlumot turi bilan işladingiz:

- `int`, yaʼni butun son: kasr qismi bölmagan son. Qiymati `100` bölgan `savings` butun songa misol böladi.

Sonli maʼlumot turlaridan taşqari, yana üçta keng tarqalgan maʼlumot turi bor:

- `float`, yaʼni suzuvçi nuqtali son: butun va kasr qismlari nuqta bilan ajratilgan son. `1.1` suzuvçi nuqtali songa misol böladi.
- `str`, yaʼni satr: matnni ifodalovçi tur. Satr yaratiş uçun bir yoki ikkitalik tirnoqdan foydalanishingiz mumkin.
- `bool`, yaʼni mantiqiy tur: mantiqiy qiymatlarni ifodalaydi. U faqat `True` yoki `False` bölişi mumkin (katta-kiçik harflar muhim!).

`@instructions`
- `0.5` qiymatiga ega `half` nomli suzuvçi nuqtali son yarating.
- `"Hello! How are you?"` qiymatiga ega `intro` nomli satr yarating.
- `True` qiymatiga ega `is_good` nomli mantiqiy özgaruvçi yarating.

`@hint`
- Pythonʼda özgaruvçi yaratiş uçun `=` belgisidan foydalaning. Satrni bir yoki ikkitalik tirnoqqa olişni unutmang.
- Pythonʼda faqat ikkita mantiqiy qiymat bor: `True` va `False`. `TRUE`, `true`, `FALSE`, `false` va boşqa variantlar qabul qilinmaydi.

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
Ex().check_object("half").has_equal_value(incorrect_msg = "`0.5` float sonini `half` o‘zgaruvchisiga saqladingizmi?")

Ex().check_object("intro").has_equal_value(incorrect_msg = "Hmm, `intro` o‘zgaruvchingizda nimadir noto‘g‘ri. Imlo xatolarini qayta tekshiring va qo‘shtirnoqlardan foydalanganingizga ishonch hosil qiling.")

Ex().check_object("is_good").has_equal_value(incorrect_msg = "Mantiqiy qiymatni bosh harf bilan yozdingizmi? Bu yerda qo‘shtirnoqlardan foydalanish shart emasligini unutmang.")

success_msg("Ajoyib!")
```

---

## Boşqa turlar bilan amallar

```yaml
type: BulletExercise
key: 4d0d83cc02
xp: 100
```

Pythonʼda özgaruvçilar turli turlarga ega böladi. Özgaruvçi turini `type()` yordamida körişingiz mumkin. Masalan, `a` turini köriş uçun `type(a)` ni bajaring.

Pythonʼda turli turlar özini turliça tutadi. Masalan, ikkita satrni qöşsangiz, natija ikkita butun son yoki ikkita mantiqiy qiymatni qöşişdan farq qiladi.

Endi buni özingiz sinab köring.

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
- `savings` va `new_savings` ni qöşib, natijani `total_savings` özgaruvçisiga bering.
- `type()` yordamida `total_savings` özgaruvçisining hosil bölgan turini çiqaring.

`@hint`
- `savings + new_savings` natijasini yangi `total_savings` özgaruvçisiga bering.
- `x` özgaruvçisi turini çiqariş uçun `print(type(x))` dan foydalaning.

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
msg = "Oldindan belgilangan o‘zgaruvchilarni o‘zgartirishingiz yoki o‘chirishingiz shart emas."

Ex().multi(
    check_object('savings', missing_msg=msg).has_equal_value(incorrect_msg=msg),
    check_object('new_savings', missing_msg=msg).has_equal_value(incorrect_msg=msg)
)

Ex().multi(
    check_object("total_savings").has_equal_value(incorrect_msg="`total_savings` o‘zgaruvchisini yaratish uchun `savings` va `new_savings` ni qo‘shing."),
    has_printout(1, not_printed_msg = "__JINJA__: `total_savings` turini chiqarish uchun `{{sol_call}}` dan foydalaning.")
)
```

***

```yaml
type: NormalExercise
key: f54fbf9bd9
xp: 50
```

`@instructions`
- `intro` va `intro` yiğindisini hisoblab, natijani `doubleintro` özgaruvçisiga bering.
- `doubleintro` qiymatini çiqaring. Şunday natija kutişingizmi?

`@hint`
- `intro + intro` natijasini yangi `doubleintro` özgaruvçisiga bering.
- `x` özgaruvçisini çiqariş uçun skriptda `print(x)` deb yozing.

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
msg = "Siz oldindan belgilangan o‘zgaruvchilarni o‘zgartirishingiz yoki olib tashlashingiz shart emas."

Ex().check_object('intro', missing_msg=msg).has_equal_value(incorrect_msg=msg)

Ex().multi(
    check_object("doubleintro").has_equal_value(incorrect_msg  = "`intro + intro` natijasini `doubleintro` ga saqladingizmi?"),
    has_printout(0, not_printed_msg = "`doubleintro` ni chiqarishni unutmang.")
)

success_msg("Yaxshi. `intro + intro` natijasida `\"Hello! How are you?\"` va `\"Hello! How are you?\"` bir-biriga qo‘shilishini ko‘ring.")
```
