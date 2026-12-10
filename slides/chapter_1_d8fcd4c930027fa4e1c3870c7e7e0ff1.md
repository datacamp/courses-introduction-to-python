---
title: Insert title here
key: d8fcd4c930027fa4e1c3870c7e7e0ff1
video_link:
  mp3: >-
    https://videos.datacamp.com/mp3/translations/course_735/sk-SK/1ccf2d1a-44ab-40fb-938c-66b418ccc9bc-8c0ef06b24b24e7be2798d9f53abb169.mp3
---

## Ahoj, Python!

```yaml
type: TitleSlide
key: f743ca8c41
```

`@lower_third`
name: Hugo Bowne-Anderson
title: Data Scientist at DataCamp

`@script`
ahoj, volám sa hugo a budem vaším sprievodcom kurzom úvod do pythonu pre dátovú vedu.

som dátový vedec a lektor v DataCamp.

---

## Ako sa budete učiť

```yaml
type: FullSlide
key: 30ee08a725
disable_transition: true
```

`@part1`
![Rozhranie DataCamp](https://assets.datacamp.com/production/repositories/288/datasets/729574d2168960686381caefe79baf5978e27d0d/liveexercise.gif)

`@script`
v tomto kurze sa naučíte python pre dátovú vedu prostredníctvom video lekcií, ako je táto, a interaktívnych cvičení. získate vlastnú python session, v ktorej môžete experimentovať a skúšať nájsť správny kód na splnenie zadaní. učíte sa priamo praxou a zároveň dostávate okamžitú spätnú väzbu na mieru pre vašu prácu.

---

## Python

```yaml
type: FullSlide
key: 3f23b93572
```

`@part1`
![guido-hba.png](https://assets.datacamp.com/img/translations/sk-SK/q1/production/repositories/288/datasets/fb3e4b8dc114529dafffb37d33f2b2244210d40f/guido-hba.jpg = 38){{1}}

- Univerzálny jazyk: môžete ním vytvoriť čokoľvek{{2}}

- Open source! Zadarmo!{{3}}

- Balíky pre python aj na dátovú vedu{{4}}

	- Mnoho aplikácií a oblastí{{5}}

`@script`
python vytvoril guido van rossum. tu môžete vidieť fotku, na ktorej som s guidom. to, čo sa začalo ako hobby projekt, sa čoskoro stalo univerzálnym programovacím jazykom: dnes môžete python použiť na vytvorenie prakticky akéhokoľvek softvéru. ale ako sa to stalo? v prvom rade je python open source. je voľne dostupný na používanie. po druhé, v pythone je veľmi jednoduché vytvárať balíky, teda kód, ktorý môžete zdieľať s ostatnými ľuďmi na riešenie konkrétnych problémov. postupom času vzniklo čoraz viac balíkov vytvorených priamo pre dátovú vedu. predstavte si, že chcete vytvoriť pôsobivé vizualizácie predajov vašej firmy. na to existuje balík. alebo čo keby ste sa chceli pripojiť k databáze a analyzovať údaje zo senzorov? aj na to existuje balík.
ľudia často hovoria o pythone ako o švajčiarskom nožíku medzi programovacími jazykmi, pretože sa s ním dá robiť takmer čokoľvek.
v tomto kurze budeme postupne, krok za krokom, budovať vaše zručnosti v programovaní pre dátovú vedu, takže zostaňte s nami a uvidíte, aký mocný tento jazyk dokáže byť.

---

## IPython Shell

```yaml
type: FullSlide
key: 43a91a7217
```

`@part1`
**Spúšťajte príkazy v pythone**

![ipython_shell.png](https://assets.datacamp.com/production/repositories/288/datasets/a9e8440bb8fbd49e4a73e4c36ef1cd677c0dd55f/pyexercise.png = 95)

`@script`
keďže už ste plní očakávania z pythonu, poďme začať experimentovať. začnem s

---

## IPython Shell

```yaml
type: FullSlide
key: 9c51ee700d
disable_transition: true
```

`@part1`
**Spúšťajte príkazy v pythone**

![ipython_shell_highlighted.png](https://assets.datacamp.com/production/repositories/288/datasets/dd43cc0183b15b43a072eb0fbab4caa72dee9250/pyexercise_shell.jpg = 95)

`@script`
python shellom, miestom, kde môžete písať python kód a okamžite vidieť výsledky. v rozhraní cvičení DataCamp je tento shell zabudovaný práve tu. začnime jednoducho a použime python ako kalkulačku.

---

## IPython Shell

```yaml
type: FullSlide
key: 524e4c20a7
disable_transition: true
```

`@part1`
&nbsp;

![Výpočty v shelli IPython v DataCampe](https://assets.datacamp.com/production/repositories/288/datasets/cee32b788a62e4b9a1234ccde56ac9ebb49cfa72/shelladdition.gif = 95)

`@script`
napíšem 4 + 5 a stlačím enter. python interpretuje to, čo ste napísali, a vypíše výsledok výpočtu, čiže 9. python shell, ktorý tu používame, v skutočnosti nie je ten pôvodný; používame IPython, skrátene z interactive python, čo je taká vylepšená verzia bežného pythonu, ktorá sa vám bude neskôr hodiť.

IPython vytvoril fernando pérez a je súčasťou širšieho ekosystému Jupyter. okrem interaktívnej práce s pythonom môžete python nechať spúšťať aj takzvané

---

## Skript v pythone

```yaml
type: FullSlide
key: 78ef256bc0
```

`@part1`
- Textové súbory - `.py`{{1}}

- Zoznam príkazov v pythone{{2}}

- Podobné písaniu v shelli IPython{{3}}

![Skript v pythone v DataCampe](https://assets.datacamp.com/img/translations/sk-SK/q1/production/repositories/288/datasets/59f196e96536543a4fb8801228019fc4106f3791/pyexercise_script.jpg = 78){{3}}

`@script`
python skripty. tieto python skripty sú jednoducho textové súbory s príponou (bodka) py. v podstate ide o zoznam príkazov pythonu, ktoré sa postupne vykonávajú, takmer akoby ste ich sami zadávali do shellu riadok po riadku.

---

## Skript v pythone

```yaml
type: FullSlide
key: 717d124175
disable_transition: true
```

`@part1`
![GIF: napísanie 4 + 5 do skriptu a kliknutie na Odoslať odpoveď. Nezobrazí sa žiadny výstup.](https://assets.datacamp.com/production/repositories/288/datasets/2f96e979012e15329cc158d1e0f496aac3539f45/scriptnoprint.gif = 95)

`@script`
vložme teraz predchádzajúci príkaz do skriptu, ktorý nájdete tu v rozhraní DataCamp. ďalším krokom je spustenie skriptu kliknutím na tlačidlo 'Submit Answer'. ak tento skript spustíte v rozhraní DataCamp, vo výstupnom paneli sa nič nezobrazí. je to preto, že ak chcete počas vykonávania skriptu získať nejaký výstup, musíte v skripte výslovne použiť print.

---

## Skript v pythone

```yaml
type: FullSlide
key: c7a9d02fb6
disable_transition: true
code_zoom: 90
```

`@part1`
![python_script_print.gif](https://assets.datacamp.com/production/repositories/288/datasets/8b13d046bb54dcb11aa49f0da7363781129d1561/scriptwithprint.gif = 95)

- Použite `print()` na vygenerovanie výstupu zo skriptu

`@script`
zabaľme teda náš predchádzajúci výpočet do volania print a skript znova spustime. tentokrát sa vygeneruje rovnaký výstup ako predtým, výborne! ak svoj kód umiestnite do python skriptov namiesto manuálneho prepisovania každého kroku interaktívne, pomôže vám to udržať si prehľadnú štruktúru a vyhnúť sa opakovanému prepisovaniu všetkého, keď chcete niečo zmeniť; stačí vykonať zmenu priamo v skripte a znova spustiť celý skript.

---

## Rozhranie DataCamp

```yaml
type: FullSlide
key: 693ba1cd14
```

`@part1`
![Snímka obrazovky rozhrania DataCamp](https://assets.datacamp.com/production/repositories/288/datasets/a9e8440bb8fbd49e4a73e4c36ef1cd677c0dd55f/pyexercise.png)

`@script`
teraz, keď už máte predstavu o rôznych spôsoboch práce s pythonom, odporúčam prejsť na cvičenia. použite IPython shell na experimentovanie a editor python skriptov na napísanie samotnej odpovede. keď kliknete na Submit Answer, váš skript sa spustí a skontroluje sa jeho správnosť.

---

## Poďme si to precvičiť!

```yaml
type: FinalSlide
key: 7445cd202e
```

`@script`
pustite sa do programovania a nezabudnite si to užiť!
