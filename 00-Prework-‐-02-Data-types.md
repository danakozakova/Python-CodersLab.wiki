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

### [TEST 02_01 Datové typy](https://forms.gle/9CvKDaq58zNKA42M6)

## Operace s čísly
### [Notebook 02_02 Operace s čísly](https://github.com/danakozakova/Python-CodersLab/blob/main/02_02_operace_s_cisly.ipynb)
1. Základní aritmetické operace (+, -, *, /)
2. Celočíselné dělení (//) s vysvětlením rozdílu oproti běžnému dělení
3. Modulo (%) - zbytek po dělení, včetně praktického použití (sudé/liché číslo)
4. Umocňování ()** včetně druhé odmocniny
5. Pořadí operací - závorky a přednost operátorů
6. Typy čísel při operacích - co se stane když kombinujeme int a float
7. Chyby - dělení nulou (ZeroDivisionError)
8. Zkrácené operátory (+=, -=, *=, /=, **=)

### [TEST 02_02 Operace s čísly ](https://forms.gle/dg2DCTcv1ZKniMaL7)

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

### [TEST 02_03 Textové řetězce a seznamy](https://forms.gle/UsnmXNAcmgvzx6ns6)