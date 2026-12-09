---
title: Insert title here
key: d8fcd4c930027fa4e1c3870c7e7e0ff1
video_link:
  mp3: >-
    https://videos.datacamp.com/mp3/translations/course_735/hu-HU/26cf336d-4e2e-44e4-b02a-2451b44741ee-dd4d131e0c201d0518b01261084d1c54.mp3
---

## Helló, Python!

```yaml
type: TitleSlide
key: f743ca8c41
```

`@lower_third`
name: Hugo Bowne-Anderson
title: Data Scientist at DataCamp

`@script`
Szia, Hugo vagyok, én kísérlek végig a Python adattudományhoz bevezető kurzuson.

Adattudósként és oktatóként dolgozom a DataCampnél.

---

## Így tanulsz majd

```yaml
type: FullSlide
key: 30ee08a725
disable_transition: true
```

`@part1`
![DataCamp felület](https://assets.datacamp.com/img/translations/hu-HU/q1/production/repositories/288/datasets/729574d2168960686381caefe79baf5978e27d0d/liveexercise.jpg)

`@script`
Ezen a kurzuson videós leckékből, mint amilyet most is nézel, és interaktív gyakorlatokból tanulod meg a Pythont adattudományi célokra. Kapsz egy saját Python-munkamenetet, ahol kísérletezhetsz, és megpróbálhatod megírni a helyes kódot a feladatok megoldásához. Gyakorlat közben tanulsz, miközben személyre szabott és azonnali visszajelzést kapsz a munkádról.

---

## Python

```yaml
type: FullSlide
key: 3f23b93572
```

`@part1`
![guido-hba.png](https://assets.datacamp.com/img/translations/hu-HU/production/repositories/288/datasets/fb3e4b8dc114529dafffb37d33f2b2244210d40f/guido-hba.jpg = 38){{1}}

- Általános célú: bármit létrehozhatsz vele{{2}}

- Nyílt forráskódú! Ingyenes!{{3}}

- Python-csomagok, akár adattudományhoz is{{4}}

	- Sokféle alkalmazási terület{{5}}

`@script`
A Pythont Guido Van Rossum álmodta meg. Itt egy fotót látsz rólam és Guidóról. Hobbiprojektként indult, ám hamarosan általános célú programozási nyelvvé nőtte ki magát: manapság gyakorlatilag bármilyen szoftvert megírhatsz Pythonban. Hogyan történhetett ez? Nos, először is, a Python nyílt forráskódú. Ingyenesen használható. Másodszor, nagyon könnyű csomagokat készíteni Pythonban, ezek olyan kódrészletek, amelyeket megoszthatsz másokkal, hogy konkrét problémákat oldjanak meg velük. Az idők során egyre több ilyen, kifejezetten adattudományi célra készült csomag jelent meg. Tegyük fel, hogy látványos vizualizációkat szeretnél készíteni a céged értékesítési adataiból. Erre is van csomag. Vagy mi a helyzet azzal, ha adatbázishoz kell kapcsolódnod szenzoradatok elemzéséhez? Erre is van csomag.
A Pythont gyakran nevezik a programozási nyelvek svájci bicskájának, hiszen szinte bármire használhatod.
Ezen a kurzuson fokozatosan építjük fel az adattudományi kódolási tudásodat, úgyhogy maradj velünk, és nézd meg, milyen erős ez a nyelv.

---

## IPython Shell

```yaml
type: FullSlide
key: 43a91a7217
```

`@part1`
**Futtass Python-parancsokat**

![ipython_shell.png](https://assets.datacamp.com/img/translations/hu-HU/q1/production/repositories/288/datasets/a9e8440bb8fbd49e4a73e4c36ef1cd677c0dd55f/pyexercise.jpg = 95)

`@script`
Most, hogy már minden figyelmed a Pythoné, kezdjünk el kísérletezni! Elsőként ezzel ismerkedünk meg.

---

## IPython Shell

```yaml
type: FullSlide
key: 9c51ee700d
disable_transition: true
```

`@part1`
**Futtass Python-parancsokat**

![ipython_shell_highlighted.png](https://assets.datacamp.com/production/repositories/288/datasets/dd43cc0183b15b43a072eb0fbab4caa72dee9250/pyexercise_shell.jpg = 95)

`@script`
A Python shell egy olyan hely, ahol Python-kódot írhatsz, és azonnal megnézheted az eredményt. A DataCamp gyakorlófelületén ez a shell itt található. Kezdjünk egyszerűen, és használjuk a Pythont számológépként.

---

## IPython Shell

```yaml
type: FullSlide
key: 524e4c20a7
disable_transition: true
```

`@part1`
&nbsp;

![Számítások a DataCamp IPython shelljében](https://assets.datacamp.com/img/translations/hu-HU/production/repositories/288/datasets/cee32b788a62e4b9a1234ccde56ac9ebb49cfa72/shelladdition.jpg = 95)

`@script`
Írjuk be, hogy 4 + 5, majd nyomj Entert! A Python értelmezi, amit beírtál, és kiírja a számítás eredményét, kilencet. Az itt használt Python shell valójában nem az eredeti, hanem az IPython, ami az Interactive Python rövidítése, és a hagyományos Python egyfajta feldobott változata, ami később is hasznos lesz.

Az IPythont Fernando Pérez hozta létre, és a tágabb Jupyter ökoszisztéma része. Amellett, hogy interaktívan dolgozhatsz Pythonban, úgynevezett

---

## Python-szkript

```yaml
type: FullSlide
key: 78ef256bc0
```

`@part1`
- Szövegfájlok - `.py`{{1}}

- Python-parancsok listája{{2}}

- Olyan, mintha az IPython Shellbe gépelnél{{3}}

![Python-szkript a DataCampben](https://assets.datacamp.com/production/repositories/288/datasets/59f196e96536543a4fb8801228019fc4106f3791/pyexercise_script.jpg = 78){{3}}

`@script`
python szkripteket is futtathatsz. Ezek a python szkriptek egyszerű szövegfájlok, pont py kiterjesztéssel. Lényegében Python-parancsok listájáról van szó, amiket a program lefuttat, szinte mintha te magad gépelnéd be őket a shellbe, sorról sorra.

---

## Python-szkript

```yaml
type: FullSlide
key: 717d124175
disable_transition: true
```

`@part1`
![GIF: a 4 + 5 begépelése a szkriptbe, majd kattintás a Válasz beküldése gombra. Nem jelenik meg kimenet.](https://assets.datacamp.com/img/translations/hu-HU/q1/production/repositories/288/datasets/2f96e979012e15329cc158d1e0f496aac3539f45/scriptnoprint.jpg = 95)

`@script`
Tegyük bele az előbbi parancsot egy szkriptbe, amit itt találsz a DataCamp felületén. A következő lépés a szkript futtatása, a Submit Answer gombra kattintva. Ha lefuttatod ezt a szkriptet a DataCamp felületén, az eredménypanelen nem jelenik meg semmi. Ez azért van, mert a szkriptekben kifejezetten a print parancsot kell használnod, ha szeretnéd, hogy valamilyen eredmény jelenjen meg a futtatás során.

---

## Python-szkript

```yaml
type: FullSlide
key: c7a9d02fb6
disable_transition: true
code_zoom: 90
```

`@part1`
![python_script_print.gif](https://assets.datacamp.com/img/translations/hu-HU/production/repositories/288/datasets/8b13d046bb54dcb11aa49f0da7363781129d1561/scriptwithprint.jpg = 95)

- Használd a `print()`-et, hogy kimenetet kapj a szkriptből

`@script`
Csomagoljuk be az előző számítást egy print hívásba, és futtassuk újra a szkriptet! Ez alkalommal ugyanaz az eredmény jelenik meg, mint korábban, remek! Ha a kódodat Python szkriptekbe írod, ahelyett hogy minden lépést újra begépelnél interaktívan, könnyebben tartod a struktúrát, és nem kell mindent újra beírnod, ha változtatni szeretnél. Egyszerűen csak megváltoztatod a szkriptet, és újra lefuttatod az egészet.

---

## DataCamp felület

```yaml
type: FullSlide
key: 693ba1cd14
```

`@part1`
![Képernyőkép a DataCamp felületéről](https://assets.datacamp.com/img/translations/hu-HU/q1/production/repositories/288/datasets/a9e8440bb8fbd49e4a73e4c36ef1cd677c0dd55f/pyexercise.jpg)

`@script`
Most, hogy már van fogalmad a Pythonnal való munka különböző módjairól, javaslom, hogy vágj bele a gyakorlatokba! Az IPython Shellt használd kísérletezésre, a Python szkriptszerkesztőt pedig a végleges megoldás megírására. Ha a Submit Answer gombra kattintasz, a szkripted lefut, és a rendszer ellenőrzi, hogy helyes-e.

---

## Gyakoroljunk!

```yaml
type: FinalSlide
key: 7445cd202e
```

`@script`
Kezdj el kódolni, és közben jól érezd magad!
