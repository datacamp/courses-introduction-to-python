---
title_meta: 2-bob
title: Python ro'yxatlari
description: >-
  Maʼlumotlarni ro'yxatlarda saqlash, ulardan foydalanish va ularni
  o'zgartirishni o'rganing: bu katta hajmdagi maʼlumotlar bilan samarali ishlash
  sari ilk qadamdir.
attachments:
  slides_link: 'https://projector-video-pdf-converter.datacamp.com/735/chapter2.pdf'
lessons:
  - nb_of_exercises: 4
    title: Python ro'yxatlari
  - nb_of_exercises: 4
    title: Ro'yxatlardan qismlar ajratish
  - nb_of_exercises: 5
    title: Ro'yxatlarni o'zgartirish
---

## Python roʻyxatlari

```yaml
type: VideoExercise
key: a5886d213f
xp: 50
```

`@projector_key`
a0530c4542f10988847b2dbb91f717c3

---

## Röyxat yaratiş

```yaml
type: NormalExercise
key: e6c527bf41
lang: python
xp: 100
skills:
  - 2
```

Röyxat – **murakkab maʼlumot turi** bölib, qiymatlarni quyidagiça birga guruhlaş imkonini beradi:

```
a = "is"
b = "nice"
my_list = ["my", "list", a, b]
```

Oila aʼzolaringizning böyini ölçagandan söng, siz yağayotgan uyingiz haqida ham maʼlumot töplaşga qaror qildingiz. Maşqda uyingizdagi turli xonalarning maydonlari alohida özgaruvçilarda saqlangan.

`@instructions`
- `areas` nomli röyxat yarating. Unda dahliz (`hall`), oşxona (`kit`), mehmonxona (`liv`), yotoqxona (`bed`) va vanna xonasi (`bath`) maydonlari şu tartibda bölsin. Avvaldan belgilangan özgaruvçilardan foydalaning.
- `print()` funksiyasi yordamida `areas` röyxatini çap eting.

`@hint`
- Röyxat tuziş uçun avval yaratilgan özgaruvçilardan foydalaning: `areas = [hall, kit, ...]`.
- Oddiy qavslar `()` örniga kvadrat qavslar `[]` işlatilganiga işonç hosil qiling.
- Özgaruvçilarni röyxatda saqlaşda qöştirnoq işlatiş şart emas.
- Topşirişni yuborişda röyxatni çap etiş uçun `print(areas)` deb yozing.

`@pre_exercise_code`
```{python}

```

`@sample_code`
```{python}
hall = 11.25
kit = 18.0
liv = 20.0
bed = 10.75
bath = 9.50

# Create list areas


# Print areas

```

`@solution`
```{python}
hall = 11.25
kit = 18.0
liv = 20.0
bed = 10.75
bath = 9.50

# Create list areas
areas = [hall, kit, liv, bed, bath]

# Print areas
print(areas)
```

`@sct`
```{python}
predef_msg = "Не тайинланган ўзгарувчиларни олиб ташламанг ёки таҳрирламанг!"
areas_msg = "`areas` ни барча майдон ўзгарувчиларини тўғри тартибда ўз ичига олган рўйхат сифатида белгиланг: `[hall, kit, liv, bed, bath]`. Имло хатоларига эътибор беринг. Рўйхатда бошқа ҳеч нарса бўлмаслиги керак!"

Ex().check_correct(
    has_printout(0, not_printed_msg = "__JINJA__:Скриптингиз охирида `areas` рўйхатини чоп этиш учун `{{sol_call}}` дан фойдаландингизми?"),
    check_correct(
        check_object("areas").has_equal_value(incorrect_msg = areas_msg),
        multi(
            check_object('hall', missing_msg=predef_msg).has_equal_value(incorrect_msg=predef_msg),
            check_object('kit', missing_msg=predef_msg).has_equal_value(incorrect_msg=predef_msg),
            check_object('liv', missing_msg=predef_msg).has_equal_value(incorrect_msg=predef_msg),
            check_object('bed', missing_msg=predef_msg).has_equal_value(incorrect_msg=predef_msg),
            check_object('bath', missing_msg=predef_msg).has_equal_value(incorrect_msg=predef_msg)
        )
    )
)

success_msg("Жуда яхши! Бу ерда рўйхатдан фойдаланиш анча маъқул, шундай эмасми?")
```

---

## Turli tiplardan iborat röyxatlar yaratish

```yaml
type: NormalExercise
key: 1702a8bcdc
lang: python
xp: 100
skills:
  - 2
```

Bu unçalik keng tarqalgan bölmasa-da, röyxatda satrlar, haqiqiy sonlar va mantiqiy qiymatlar kabi turli Python tiplari birga bölişi mumkin.

Endi röyxatga xonalar nomini qöşasiz. Şunda har bir xonaning nomi va maydonini birgalikda körishingiz oson böladi.

Boşlaşingiz uçun kodning bir qismi berilgan. Eʼtibor bering! `"bathroom"` – satr, `bath` esa avval kiritgan `9.50` haqiqiy sonini ifodalovçi özgaruvçi.

`@instructions`
- `areas` röyxatini yaratuvçi kodni tugating. Röyxatda har bir xonaning avval nomi satr sifatida, söng maydoni kelsin. Yaʼni tegışli joylarga `"hallway"`, `"kitchen"` va `"bedroom"` satrlarini qöşing.
- `areas` röyxatini yana çap eting; bu safar natija köproq maʼlumot beryaptimi?

`@hint`
- `areas` röyxatining dastlabki tört elementi şöyle yoziladi: `["hallway", hall, "kitchen", kit, ...`.
- Satr qöş tirnoq iҫida bölişi kerak: `""`.

`@pre_exercise_code`
```{python}

```

`@sample_code`
```{python}
hall = 11.25
kit = 18.0
liv = 20.0
bed = 10.75
bath = 9.50

# Adapt list areas
areas = [____, hall, ____, kit, "living room", liv, ____, bed, "bathroom", bath]

# Print areas
____
```

`@solution`
```{python}
hall = 11.25
kit = 18.0
liv = 20.0
bed = 10.75
bath = 9.50

# Adapt list areas
areas = ["hallway", hall, "kitchen", kit, "living room", liv, "bedroom", bed, "bathroom", bath]

# Print areas
print(areas)
```

`@sct`
```{python}
objs = ["hall", "kit", "liv", "bed", "bath"]
predef_msg = "Oldindan belgilangan o‘zgaruvchilarni o‘chirmang yoki tahrirlamang!"
areas_msg = "`areas` uchun to‘g‘ri qiymatni tayinlamadingiz. Ko‘rsatmalarni yana bir bor ko‘rib chiqing. Har safar xona nomini maydon qiymati saqlangan o‘zgaruvchidan oldin yozing. Bu yerda tartib muhim! Imlo xatolariga e’tibor bering."

Ex().check_correct(
  check_object("areas").has_equal_value(incorrect_msg = areas_msg),
  multi([ check_object(obj, missing_msg = predef_msg).has_equal_value(incorrect_msg = predef_msg) for obj in objs])
)

Ex().has_printout(0, not_printed_msg = "__JINJA__:Skriptingiz oxirida `areas` ro‘yxatini chiqarish uchun `{{sol_call}}` dan foydalandingizmi?")

success_msg("Ajoyib! Bu ro‘yxatda satrlar ham, haqiqiy sonlar ham bor, ammo Python uchun bu muammo emas!")
```

---

## Röyxatlar röyxati

```yaml
type: NormalExercise
key: 9158c577b0
lang: python
xp: 100
skills:
  - 2
```

Maʼlumotlar olimi sifatida siz köp maʼlumotlar bilan işlaysiz va ularning ayrimlarini guruhlaş foydali böladi.

Uyingizdagi xonalar nomlari va maydonlarini ifodalovçi satrlar va float qiymatlardan iborat röyxat örniga röyxatlar röyxatini yaratişingiz mumkin.

Eslab qoling: `"hallway"` – satr, `hall` esa siz avval belgilagan `11.25` float qiymatini ifodalovçi özgaruvçi.

`@instructions`
- Röyxatlar röyxatini yotoqxona va hammom maʼlumotlarini ham öz içiga oladigan qilib töldiring. Ularni tartib bilan kiriting!
- `house` ni çop eting; maʼlumotlarni bunday tuzilmalaş sizga tuşunarlimi?

`@hint`
- `house` röyxatiga _içki röyxatlar_ qöşiş uçun kvadrat qavslar içiga `["bedroom", bed]` va `["bathroom", bath]` ni qöşing.
- Har bir içki röyxatdan söng vergul `,` qöyişni unutmang.
- `x` özgaruvçisini çop etiş uçun yangi qatorga `print(x)` deb yozing.

`@pre_exercise_code`
```{python}

```

`@sample_code`
```{python}
hall = 11.25
kit = 18.0
liv = 20.0
bed = 10.75
bath = 9.50

# House information as list of lists
house = [["hallway", hall],
         ["kitchen", kit],
         ["living room", liv],
        ____,
        ____]

# Print out house
____
```

`@solution`
```{python}
hall = 11.25
kit = 18.0
liv = 20.0
bed = 10.75
bath = 9.50

# House information as list of lists
house = [["hallway", hall],
         ["kitchen", kit],
         ["living room", liv],
         ["bedroom", bed],
         ["bathroom", bath]]

# Print out house
print(house)
```

`@sct`
```{python}
predef_msg = "Oldindan belgilangan o‘zgaruvchilarni o‘chirmang yoki tahrirlamang!"
house_msg = "`house` ga to‘g‘ri qiymat tayinlamadingiz. Ko‘rsatmalarni yana bir ko‘rib chiqing. Ro‘yxatga xona nomi va xona maydonining har bir juftligi uchun bittadan ro‘yxat qo‘shing. Tartibga va imlo xatolariga e’tibor bering!"

Ex().check_correct(
    check_object("house").has_equal_value(incorrect_msg = house_msg),
    multi(
        check_object('hall', missing_msg=predef_msg).has_equal_value(incorrect_msg=predef_msg),
        check_object('kit', missing_msg=predef_msg).has_equal_value(incorrect_msg=predef_msg),
        check_object('liv', missing_msg=predef_msg).has_equal_value(incorrect_msg=predef_msg),
        check_object('bed', missing_msg=predef_msg).has_equal_value(incorrect_msg=predef_msg),
        check_object('bath', missing_msg=predef_msg).has_equal_value(incorrect_msg=predef_msg)
    )
)

Ex().has_printout(0, not_printed_msg = "__JINJA__: `house` tarkibini chop etish uchun `{{sol_call}}` dan foydalandingizmi?")

success_msg("Ajoyib! Endi ro‘yxatning quyi to‘plamlarini o‘rganishga tayyorlaning!")
```

---

## Röyxat elementlarini ajratib oliş

```yaml
type: VideoExercise
key: c076b5a69c
xp: 50
```

`@projector_key`
fc15ba5cb9485456df8589130b519ea3

---

## Röyxat elementlarini tanlaş

```yaml
type: NormalExercise
key: c3ce582e32
lang: python
xp: 100
skills:
  - 2
```

Python röyxatlaridan elementlarni tanlaş juda oson. Quyidagi kod namunasida `x` röyxati yaratiladi va undan "b" tanlanadi. Bu ikkinçi element ekani uçun uning indeksi 1 ekanini unutmang. Manfiy indekslardan ham foydalanlişingiz mumkin.

```
x = ["a", "b", "c", "d"]
x[1]
x[-3] # same result!
```

Satrlar va haqiqiy sonlardan iborat `areas` röyxati yodingizdami? U skriptda allaqaçon yaratilgan. Pythonʼda uning elementlarini tanlaş uçun kerakli kodni qöşa olasizmi?

`@instructions`
- `areas` röyxatining ikkinçi elementini çiqarib bering (uning qiymati `11.25`).
- `areas` röyxatining oxirgi elementi `9.50` ni tanlab, çiqarib bering. Bu yerda manfiy indeksdan foydalanğan maʼqul!
- Mehmonxona maydonini bildiruvçi sonni (`20.0`) tanlab, çiqarib bering.

`@hint`
- `x` röyxatining ikkinçi elementini tanlaş uçun `x[1]` dan foydalaning.
- `x` röyxatining oxirgi elementini tanlaş uçun `x[-1]` dan foydalaning.
- Elementlarni tanlaş amallarini `print()` çaqiruvi içiga oling.
- Mehmonxona maydonini bildiruvçi son röyxatning 6-elementi, şuning uçun `[5]` kerak b öladi. `area[4]` esa satrni körsatadi!

`@pre_exercise_code`
```{python}

```

`@sample_code`
```{python}
# Create the areas list
areas = ["hallway", 11.25, "kitchen", 18.0, "living room", 20.0, "bedroom", 10.75, "bathroom", 9.50]

# Print out second element from areas
print(areas[____])

# Print out last element from areas
print(areas[____])

# Print out the area of the living room
print(areas[____])
```

`@solution`
```{python}
# Create the areas list
areas = ["hallway", 11.25, "kitchen", 18.0, "living room", 20.0, "bedroom", 10.75, "bathroom", 9.50]

# Print out second element from areas
print(areas[1])

# Print out last element from areas
print(areas[-1])

# Print out the area of the living room
print(areas[5])
```

`@sct`
```{python}
msg = "`areas` oldindan belgilangan roʻyxatini oʻchirmang yoki tahrirlamang."
Ex().check_object("areas", missing_msg = msg).has_equal_value(incorrect_msg = msg)
Ex().has_printout(0, not_printed_msg = "`areas` roʻyxatining `1` indeksdagi ikkinchi elementini chiqarish uchun kodingizni yana bir bor tekshiring.")
Ex().has_printout(1, not_printed_msg = "`areas` roʻyxatining `-1` indeksdagi oxirgi elementini chiqarish uchun kodingizni yana bir bor tekshiring.")
Ex().has_printout(2, not_printed_msg = "Yashash xonasining maydonini chiqarish uchun kodingizni yana bir bor tekshiring. U `5` indeksida joylashgan.")
success_msg("Barakalla!")
```

---

## Rüyxatni kesiş

```yaml
type: NormalExercise
key: 7f08642d18
lang: python
xp: 100
skills:
  - 2
```

Rüyxatdan alohida qiymatlarni tanlaş imkoniyatlarning faqat biridir. Rüyxatni _kesiş_, yaʼni undan bir neçta elementni tanlaş ham mumkin. Buning uçun quyidagi sintaksisdan foydalaning:

```
my_list[start:end]
```

Bunda `start` indeksidagi element kesmaga kiritiladi, `end` indeksidagi element esa _kiritilmaydi_. Bu indekslarni körsatmaslik ham mumkin. Agar `start` indeksini körsatmasangiz, Python kesmani rüyxat boşidan boşlaş kerakligini tuşunadi.

`@instructions`
- Kesiş yordamida `areas` ning dastlabki 6 ta elementidan iborat `downstairs` rüyxatini yarating.
- `areas` ning oxirgi `4` ta elementidan iborat `upstairs` rüyxatini yarating. Bu safar `end` indeksini körsatmay, kesişni soddalaştiring.
- `print()` yordamida `downstairs` va `upstairs` ni çiqaring.

`@hint`
- Rüyxatning dastlabki oltita elementini oliş uçun `[0:6]` qavslaridan foydalaning.
- `l` rüyxatining dastlabki 5 ta elementidan boşqa barçasini oliş uçun `l[5:]` dan foydalanasiz.
- `downstairs` va `upstairs` ni çiqariş uçun `print()` ni ikki marta çaqiring.

`@pre_exercise_code`
```{python}

```

`@sample_code`
```{python}
# Create the areas list
areas = ["hallway", 11.25, "kitchen", 18.0, "living room", 20.0, "bedroom", 10.75, "bathroom", 9.50]

# Use slicing to create downstairs
downstairs = areas[____]

# Use slicing to create upstairs
upstairs = areas[____]

# Print out downstairs and upstairs
____
____
```

`@solution`
```{python}
# Create the areas list
areas = ["hallway", 11.25, "kitchen", 18.0, "living room", 20.0, "bedroom", 10.75, "bathroom", 9.50]

# Use slicing to create downstairs
downstairs = areas[0:6]

# Use slicing to create upstairs
upstairs = areas[6:]

# Print out downstairs and upstairs
print(downstairs)
print(upstairs)
```

`@sct`
```{python}
msg = "`areas` oldindan belgilangan ro‘yxatini o‘chirmang yoki tahrirlamang."
Ex().check_object("areas", missing_msg = msg).has_equal_value(incorrect_msg = msg)

patt = "`%s` noto‘g‘ri. Kerakli elementlarni tanlash uchun `areas[%s]` va kesishdan yoki shunga o‘xshash usuldan foydalaning."
Ex().check_object("downstairs").has_equal_value(incorrect_msg = patt % ('downstairs', '0:6'))
Ex().check_object("upstairs").has_equal_value(incorrect_msg = patt % ("upstairs",":6"))

Ex().has_printout(0, not_printed_msg="`downstairs`ni hisoblab bo‘lgach, chop etdingizmi?")
Ex().has_printout(1, not_printed_msg="`upstairs`ni hisoblab bo‘lgach, chop etdingizmi?")

success_msg("Ajoyib!")
```

---

## Içma-iç röyxatlardan elementlarni ajratib oliş

```yaml
type: NormalExercise
key: dbbbd306cf
xp: 100
```

Python röyxati boşqa röyxatlarni ham öz içiga olişi mumkin.

Içma-iç röyxatlardan elementlarni ajratib oliş uçun avvalgi kabi kvadrat qavslardan foydalanishingiz mumkin. `house` röyxati uçun bu taxminan şunday körinadi:

```
house[2][0]
```

`@instructions`
- `house` röyxatidan `9.5` haqiqiy sonini ajratib oling.

`@hint`
- Buni bosqıçma-bosqıç bajaring. Avval röyxatning oxirgi elementi `["bathroom", 9.50]` ni oling. Oxirgi elementning indeksi `-1` ekanini eslang.
- Söng `["bathroom", 9.50]` röyxatining ikkinçi elementini oling. Uning indeksi `1`.

`@pre_exercise_code`
```{python}

```

`@sample_code`
```{python}
house = [["hallway", 11.25],
         ["kitchen", 18.0],
         ["living room", 20.0],
         ["bedroom", 10.75],
         ["bathroom", 9.50]]

# Subset the house list
house___
```

`@solution`
```{python}
house = [["hallway", 11.25],
         ["kitchen", 18.0],
         ["living room", 20.0],
         ["bedroom", 10.75],
         ["bathroom", 9.50]]

# Subset the house list
house[-1][1]
```

`@sct`
```{python}
Ex().check_or(
  has_code("house[-1][1]", pattern=False),
  has_code("house[4][1]", pattern=False)
)

success_msg("To‘ppa-to‘g‘ri! Ro‘yxat boshqotirmasining oxirgi qismi — manipulyatsiya.")
```

---

## Röyxatlar bilan işlaş

```yaml
type: VideoExercise
key: d7fe818b3a
xp: 50
```

`@projector_key`
355ed52d2fb0d67508c6a311b7cbc6d3

---

## Röyxat elementlarini almaştiriş

```yaml
type: NormalExercise
key: 4e1bba1b55
lang: python
xp: 100
skills:
  - 2
```

Röyxat elementlarini almaştiriş uçun ularni tanlab, yangi qiymatlarni oʼzlaştirasiz. Bitta elementni tanlaşingiz yoki röyxatning butun bir qismini birdaniga özgartirişingiz mumkin.

Bu va keyingi maşqlarda uydagi turli xonalarning nomlari va maydonlarini saqlovçi `areas` röyxati bilan işlaşni davom ettirasiz.

`@instructions`
- Manfiy indekslaş yordamida hammom maydonini `9.50` kvadrat metrdan `10.50` kvadrat metrga özgartiring.
- `areas` röyxatini zamonaviyroq qiling! `"living room"` nomini `"chill zone"` ga özgartiring. Bu safar manfiy indekslaşdan foydalanmang.

`@hint`
- Hammom maydonini yangilaş uçun röyxatdagi uning elementini aniqlang (u röyxatning oxirgi elementi!).
- Söng bu elementga hammom maydonining yangi qiymatini oʼzlaştiring.
- 4-indeksdagi `"living room"` nomini yangilaş uçun ham xuddi şunday qiling.

`@pre_exercise_code`
```{python}

```

`@sample_code`
```{python}
# Create the areas list
areas = ["hallway", 11.25, "kitchen", 18.0, "living room", 20.0, "bedroom", 10.75, "bathroom", 9.50]

# Correct the bathroom area


# Change "living room" to "chill zone"

```

`@solution`
```{python}
# Create the areas list
areas = ["hallway", 11.25, "kitchen", 18.0, "living room", 20.0, "bedroom", 10.75, "bathroom", 9.50]

# Correct the bathroom area
areas[-1] = 10.50

# Change "living room" to "chill zone"
areas[4] = "chill zone"
```

`@sct`
```{python}
bathroom_msg = '`areas[-1] = 10.50` yordamida hammom maydonini yangilashingiz mumkin.'
chillzone_msg = '`areas[4] = "chill zone"` yordamida yashash xonasi nomini yangilashingiz mumkin.'
Ex().check_correct(
  check_object('areas').has_equal_value(incorrect_msg = '`areas`ga kiritgan o‘zgarishlaringiz natijasida to‘g‘ri ro‘yxat hosil bo‘lmadi. To‘g‘ri indekslash amallaridan foydalanganingizga ishonchingiz komilmi? Ishonchingiz komil bo‘lmasa, maslahatdan foydalanishingiz mumkin!'),
  multi(
    has_equal_value(expr_code='areas[-1]', override=10.50, incorrect_msg = bathroom_msg),
    has_equal_value(expr_code='areas[4]', override='chill zone', incorrect_msg = chillzone_msg),
  )
)
success_msg('Ajoyib! Kod namunasida ko‘rsatilganidek, ro‘yxatni kesib olib, uni boshqa ro‘yxat bilan almashtirish orqali bitta buyruqda bir nechta elementni ham yangilashingiz mumkin.')
```

---

## Röyxatni kengaytiriş

```yaml
type: NormalExercise
key: ff0fe8d967
lang: python
xp: 100
skills:
  - 2
```

Röyxat elementlarini özgartira olsangiz, unga elementlar ham qöşmoqçi bölasiz, şundaymi? Buning uçun `+` operatoridan foydalaning:

```
x = ["a", "b", "c", "d"]
y = x + ["e", "f"]
```

Siz lotereyada yutdingiz, ajoyib! Endi hovuz uyi va garaj qurişga qaror qildingiz. Bu maʼlumotlarni `areas` röyxatiga qöşa olasizmi?

`@instructions`
- `+` operatori yordamida `["poolhouse", 24.5]` röyxatini `areas` röyxati oxiriga qöşing. Hosil bölgan röyxatni `areas_1` nomi bilan saqlang.
- Garajingiz haqidagi maʼlumotlarni qöşib, `areas_1` röyxatini yanada kengaytiring. `"garage"` satri va `15.45` haqiqiy sonini qöşing. Hosil bölgan röyxatni `areas_2` deb nomlang.

`@hint`
- Topşiriqdagi kod namunasiga amal qiling. Bu yerda `x` – `areas`, `["e", "f"]` esa `["poolhouse", 24.5]`.
- `areas_1` röyxatiga köproq element qöşiş uçun `areas_1 + ["element", 123]` dan foydalaning.

`@pre_exercise_code`
```{python}

```

`@sample_code`
```{python}
# Create the areas list and make some changes
areas = ["hallway", 11.25, "kitchen", 18.0, "chill zone", 20.0,
         "bedroom", 10.75, "bathroom", 10.50]

# Add poolhouse data to areas, new list is areas_1
areas_1 = ____

# Add garage data to areas_1, new list is areas_2
areas_2 = ____
```

`@solution`
```{python}
# Create the areas list (updated version)
areas = ["hallway", 11.25, "kitchen", 18.0, "chill zone", 20.0,
         "bedroom", 10.75, "bathroom", 10.50]

# Add poolhouse data to areas, new list is areas_1
areas_1 = areas + ["poolhouse", 24.5]

# Add garage data to areas_1, new list is areas_2
areas_2 = areas_1 + ["garage", 15.45]
```

`@sct`
```{python}
msg = "Oldindan belgilangan `areas` ro‘yxatini olib tashlamang yoki tahrirlamang."
Ex().check_object("areas", missing_msg = msg).has_equal_value(incorrect_msg = msg)
Ex().check_object("areas_1").has_equal_value(incorrect_msg = "`areas_1`ni yaratish uchun `areas + [\"poolhouse\", 24.5]`dan foydalaning. Imlo xatolariga e’tibor bering!")
Ex().check_object("areas_2").has_equal_value(incorrect_msg = "`areas_2`ni yaratish uchun `areas_1 + [\"garage\", 15.45]`dan foydalaning. Imlo xatolariga e’tibor bering!")
success_msg("Ajoyib! Ro‘yxat tobora yaxshilanmoqda!")
```

---

## Röyxat elementlarini öçiriş

```yaml
type: NormalExercise
key: 85f792356e
xp: 100
```

Nihoyat, röyxatingizdan elementlarni ham öçiriş mumkin. Buni `del` operatori yordamida bajarasiz:

```
x = ["a", "b", "c", "d"]
del x[1]
```

Diqqat qiling: röyxatdan biror elementni öçirişingiz bilan undan keyingi barça elementlarning indekslari özgaradi!

Afsuski, lotereyada yutgan pulingiz unçalik katta emas va hovuz uyi qurilmaydiganga öxşayapti. Uni röyxatdan öçiriş kerak. Siz `areas` röyxatidan unga tegişli matn va float qiymatini öçirişga qaror qildingiz.

`@instructions`
- `areas` röyxatidan `"poolhouse"` uçun matn va float qiymatini öçiring.
- Yangilangan `areas` röyxatini çiqarib bering.

`@hint`
- Ikki elementni öçiriş uçun `del` dan ikki marta foydalaning. Indekslar özgarişiga eʼtibor bering!

`@pre_exercise_code`
```{python}

```

`@sample_code`
```{python}
areas = ["hallway", 11.25, "kitchen", 18.0,
        "chill zone", 20.0, "bedroom", 10.75,
         "bathroom", 10.50, "poolhouse", 24.5,
         "garage", 15.45]

# Delete the poolhouse items from the list


# Print the updated list

```

`@solution`
```{python}
areas = ["hallway", 11.25, "kitchen", 18.0,
        "chill zone", 20.0, "bedroom", 10.75,
         "bathroom", 10.50, "poolhouse", 24.5,
         "garage", 15.45]

# Delete the poolhouse items from the list
del areas[10]
del areas[10]

# Print the updated list
print(areas)
```

`@sct`
```{python}
Ex().check_or(
  multi(
    has_code("del areas[10]", pattern=False),
    has_code("del areas[10]", pattern=False)
  ),
  has_code("del areas[-4:-2]", pattern=False),
  has_code("del(areas[-4:-2])", pattern=False),
  multi(
    has_code("del(areas[10])", pattern=False),
    has_code("del(areas[10])", pattern=False)
  ),
  has_code("del areas[10:12]", pattern=False),
  has_code("del(areas[10:12])", pattern=False),
  multi(
    has_code("del areas[-4]", pattern=False),
    has_code("del areas[-3]", pattern=False)
  ),
  multi(
    has_code("del(areas[-4])", pattern=False),
    has_code("del(areas[-3])", pattern=False)
  )
)

Ex().has_printout(0, not_printed_msg="Hovuzcha satri va float sonini olib tashlaganingizdan so‘ng `areas` ni chop etdingizmi?")
success_msg("To‘g‘ri! Keyinroq Python ro‘yxatlaridan muayyan elementlarni olib tashlashning osonroq usullarini o‘rganasiz.")
```

---

## Röyxatlar qanday işlaydi

```yaml
type: NormalExercise
key: af72db9915
lang: python
xp: 100
skills:
  - 2
```

Bu maşqda sizga kod berilgan: `areas` nomli röyxat va uning `areas_copy` nomli nusxasi.

Hozir kod `areas_copy` röyxatining birinçi elementini özgartirib, `areas` röyxatini çiqaradi. Kodni işga tuşiriş tugmasini bossangiz, `areas_copy` ni özgartirgan bölsangiz ham, özgariş `areas` röyxatida ham aks etganini körasiz. Çunki `areas` va `areas_copy` ayni bir röyxatga işora qiladi.

`areas_copy` dagi özgarişlar `areas` ga ham taʼsir qilişini istamasangiz, `list()` yoki `[:]` yordamida `areas` röyxatining alohida nusxasini yaratişingiz kerak.

`@instructions`
- `areas_copy` özgaruvçisini yaratuvçi ikkinçi buyruqni özgartirib, `areas` röyxatining alohida nusxasini yarating. Bundan söng `areas_copy` dagi özgarişlar `areas` ga taʼsir qilmasligi kerak. Buni tekşiriş uçun javobni yuboring.

`@hint`
- `areas_copy = areas` buyrüğini özgartiring. `areas` örniga `list(areas)` yoki `areas[:]` ni taqdimlaşingiz mumkin.

`@pre_exercise_code`
```{python}

```

`@sample_code`
```{python}
# Create list areas
areas = [11.25, 18.0, 20.0, 10.75, 9.50]

# Change this command
areas_copy = areas

# Change areas_copy
areas_copy[0] = 5.0

# Print areas
print(areas)
```

`@solution`
```{python}
# Create list areas
areas = [11.25, 18.0, 20.0, 10.75, 9.50]

# Change this command
areas_copy = list(areas)

# Change areas_copy
areas_copy[0] = 5.0

# Print areas
print(areas)
```

`@sct`
```{python}
Ex().check_correct(
  check_object("areas_copy").has_equal_value(incorrect_msg = "`areas_copy` to‘g‘ri yangilanmaganga o‘xshaydi."),
  check_function("list", missing_msg = "`areas_copy` yaratish uchun `list(areas)`dan foydalaning.")
)

mmsg = "Oldindan belgilangan `areas` ro‘yxatini o‘chirmang."
imsg = "Asl `areas` ro‘yxatini emas, FAQAT nusxasini tahrirlang. Nusxa qanday yaratilishini aniq bilmasangiz, mashq tavsifini yana bir bor ko‘rib chiqing."
Ex().check_correct(
  check_object("areas", missing_msg = mmsg).has_equal_value(incorrect_msg = imsg),
  check_function("list", missing_msg = "`areas_copy` yaratish uchun `list(areas)`dan foydalaning.")
)

success_msg("Ajoyib! Aniq nusxa va havolaga asoslangan nusxa o‘rtasidagi farq nozik, ammo juda muhim bo‘lishi mumkin. Ro‘yxat kompyuter xotirasida qanday saqlanishini yodda tutishga harakat qiling.")
```
