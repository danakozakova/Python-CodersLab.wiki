# 01 JupyterLab - prostředí (LMS: Introduction to programming / Python)
[LMS](https://lms.coderslab.cz/material/304/4-2/813410f1-5b9a-4f1d-82fe-ac63f6990b98)
## [Notebook 01 - Příprava na práci v **JupyterLab**: ](https://github.com/danakozakova/Python-CodersLab/blob/main/01_uvod_jupyter_lab.ipynb)
1. Viacúrovňové nadpisy (H1, H2, H3) -  nastavovanie Markdown buniek
2. Prehľad klávesových skratiek - skratky A, B, M, Y, C, V, X, DD, Z
3. Jednoduché príklady kódu: 
- print("Ahoj, svet!")
- Základné matematické operácie (5 + 8, 7 * 6)
- Premenné (a = 10, b = 5)
- Práca s textom
Tri cvičenia na konci

## [TEST 01](https://forms.gle/psFdEVvXcSuXBqPn9)
<img width="100" height="100" alt="Image" src="https://github.com/user-attachments/assets/3da21c01-5ca3-4497-924f-e0fadd0bde78" />

# 02 LMS: Data types in Python - Proměnné a datové typy
[LMS](https://lms.coderslab.cz/material/304/4-2/54668b88-7385-43c6-a581-64898a460c2f)
## Numerické datové typy
### [Notebook 02_01 Proměnné a datové typy](https://github.com/danakozakova/Python-CodersLab/blob/main/02_01_promenne_a_typy.ipynb)
1. Zjišťování typů - ukázky s type() pro int, float, str
2. Zobrazování výstupů - demonstrace, že Python vypíše jen poslední hodnotu bez print()
3. Uvozovky - že je jedno jestli 'text' nebo "text"
4. Neplatné názvy proměnných: 
- 1 = 5 (začíná číslicí)
- 1a = 10 (začíná číslicí)
- 1_ = 20 (začíná číslicí)
5. Platné názvy: a, a1, a_b_c___95, _abc, _1a
6. Špatné názvy (i když technicky fungují): 
- Mezery (nefunguje)
- Speciální znaky %% (nefunguje)
- Nesmyslné názvy asdf
- Diakritika uživatel
7. Konstanty 
8. Sekce "Rezervovaná slova (keywords)" s kompletním seznamem všech 35 rezervovaných slov Pythonu
9. Tři ukázkové buňky s pokusy použít for, if a class jako názvy proměnných
10. Vysvětlení chyby - že Python vrátí SyntaxError: invalid syntax

### [TEST 02 Datové typy](https://forms.gle/9CvKDaq58zNKA42M6)
<img width="100" height="100" alt="Image" src="https://github.com/user-attachments/assets/5e71778a-0bac-4994-abe5-2b0cdf99708f" />

### [Notebook 02_02 Operace s čísly](https://github.com/danakozakova/Python-CodersLab/blob/main/02_02_operace_s_cisly.ipynb)
1. Základní aritmetické operace (+, -, *, /)
2. Celočíselné dělení (//) s vysvětlením rozdílu oproti běžnému dělení
3. Modulo (%) - zbytek po dělení, včetně praktického použití (sudé/liché číslo)
4. Umocňování ()** včetně druhé odmocniny
5. Pořadí operací - závorky a přednost operátorů
6. Typy čísel při operacích - co se stane když kombinujeme int a float
7. Chyby - dělení nulou (ZeroDivisionError)
8. Zkrácené operátory (+=, -=, *=, /=, **=)

## [TEST 03 Operace s čísly ](https://forms.gle/dg2DCTcv1ZKniMaL7)

## Stringy a seznamy
### [Notebook 02_03 Stringy a seznamy](https://github.com/danakozakova/Python-CodersLab/blob/main/02_03_stringy_a_seznamy.ipynb)
#### ČÁST 1: STRINGY (Textové řetězce)
**Základy:**
* Vytváření stringů ('...' vs "...")
* Víceřádkové stringy ("""...""")
* Escape sekvence (\n, \t, \")
* Raw stringy (r"...")
**Operace:**
* Spojování (+) a opakování (*)
* Funkce len()
* Indexování (pozitivní i negativní)
* F-stringy pro formátování
**Metody:**
* .upper(), .lower(), .capitalize(), .strip()
* Vysvětlení, že stringy jsou immutable

#### ČÁST 2: SEZNAMY (Lists)
**Základy:**
* Vytváření seznamů
* Indexování (pozitivní i negativní)
* Změna prvků (seznamy jsou mutable)
* Funkce len()
**Operace:**
* Spojování (+) a opakování (*)
**Metody:**
* Přidávání: .append(), .extend(), .insert()
* Odebírání: .remove(), .pop()
* Rozdíly mezi append() a extend() (s ukázkami)
** Kontrola:**
* Operátor in a not in

### [TEST 04 Textové řetězce a seznamy](https://forms.gle/UsnmXNAcmgvzx6ns6)

# 03 (LMS: Standard library)
## Vstup, výstup, konverze
### [Notebook 03_01 Vstup, výstup, konverze](https://github.com/danakozakova/Python-CodersLab/blob/main/03_01_vstup_vystup_a_konverze.ipynb)
* Funkce print() - základní i pokročilé použití
* F-stringy pro formátování výstupu
* Funkce input() - získávání dat od uživatele
* Konverze typů: int(), float(), str(), bool()
* Aritmetické operátory a zkrácené zápisy (+=, -=, atď.)

### [TEST 05 Vstup, výstup a konverze typů](https://forms.gle/553jZZjhXr8xT9A7A)

## Užitečné funkce knihovny
### [Notebook 03_02 Užitečné funkce](https://github.com/danakozakova/Python-CodersLab/blob/main/03_02_uzitecne_funkce_knihovny.ipynb)
* Matematické funkce: abs(), min(), max(), sum(), round()
* Funkce pro kolekce: len(), sorted(), reversed()
* Funkce type() pro zjištění datového typu
* Kombinování funkcí pro složitější operace

### [TEST 06 Užitečné funkce standardní knihovny ](https://forms.gle/15stTSx3PZC59JPh7)

# 04 (LMS: Flow control)
## Podmínky if, elif, else
### [Notebook 04_01 Podmínky IF/ELIF/ELSE](https://github.com/danakozakova/Python-CodersLab/blob/main/04_01_podminky_if_elif_else.ipynb)
* Základní podmínky a porovnávací operátory
* Logické operátory (and, or, not)
* Bloky kódu a odsazení (indentation)
* Vnořené podmínky
* Klíčové slovo pass
* Pravdivostní hodnoty v Pythonu

## Cyklus FOR
### [Notebook 04_02 Cyklus FOR](https://github.com/danakozakova/Python-CodersLab/blob/main/04_02_cyklus_for.ipynb)
* Procházení seznamů, stringů
* Funkce range() (všechny varianty)
* Vnořené cykly
* enumerate(), break, continue
* List comprehension

## Cyklus WHILE
### [Notebook 04_03 Cyklus WHILE](https://github.com/danakozakova/Python-CodersLab/blob/main/04_03_cyklus_while.ipynb)
* Základní syntaxe
* Porovnání for vs while
* Validace vstupu, nekonečné cykly
* Pattern while True s break
* Časté chyby a jak se jim vyhnout