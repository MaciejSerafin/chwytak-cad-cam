**Akademia Górniczo-Hutnicza im. Stanisława Staszica w Krakowie**

Systemy CAD/CAM, projekt semestralny

# Chwytak do podnoszenia figur szachowych napędzany serwem MG996R

Autor: Maciej Serafin  
Prowadzący: dr inż. Jakub Bryła  
Kierunek: Automatyka i Robotyka Przemysłowa  
Kraków, grudzień 2026

> 📄 Pełne sprawozdanie w PDF: [Sprawozdanie_CAD_CAM_Chwytak_Maciej_Serafin.pdf](Sprawozdanie_CAD_CAM_Chwytak_Maciej_Serafin.pdf)

## Zawartość repozytorium

| Ścieżka | Opis |
|---|---|
| `Sprawozdanie_CAD_CAM_Chwytak_Maciej_Serafin.pdf` | sprawozdanie (PDF) |
| `Rysunek_zlozeniowy.pdf` | rysunek złożeniowy z BOM |
| `cad_kopia.iam` + pliki `.ipt` | model Autodesk Inventor 2027 (złożenie główne `cad_kopia.iam`) |
| `*.stl` | modele części do druku 3D |
| `Szczeka.ipt Raport analizy naprężeń 18.12.2026.html` | raport MES szczęki z Inventora |
| `chwytak-cad-cam/chwytak-cad-cam/docs/img/` | zrzuty ekranu użyte w sprawozdaniu |

# 1. Opis zadania

Celem projektu jest zaprojektowanie chwytaka do podnoszenia figury szachowej, wykonanie jego modelu CAD, symulacji kinematycznej, analizy MES wybranej części, dokumentacji technicznej oraz plików CAM do produkcji. Jedynym narzuconym elementem jest napęd: serwomechanizm modelarski MG996R.

## 1.1 Pionek

<img src="chwytak-cad-cam/chwytak-cad-cam/docs/img/070d389a.jpg" width="420" />

*Rys. 1. Chwytana figura: hetman wydrukowany w PLA*

Chwytaną figurą jest hetman wydrukowany na drukarce 3D z PLA, o skręconej (spiralnej) bryle korpusu. Wymiary zmierzone na rzeczywistej figurze:

| Parametr                    | Wartość                                                         |
|---------------------------------|---------------------------------------------------------------------|
| Wysokość całkowita              | 65 mm                                                               |
| Średnica podstawy               | 20 mm                                                               |
| Średnica korpusu pod kołnierzem | ok. 17 mm                                                           |
| Materiał                        | PLA, ρ = 1,24 g/cm³                                                 |
| Masa (szacunek)                 | 7 do 10 g; do obliczeń przyjęto 10 g, a jako wartość graniczną 30 g |

Masę oszacowano z objętości obwiedni figury (ok. 11 cm³) przy wypełnieniu wydruku ok. 50%: m ≈ 11 · 0,5 · 1,24 ≈ 7 g. Do obliczeń przyjęto z zapasem 10 g.

### Założenia dotyczące chwytu

Figura jest chwytana dwiema szczękami poruszającymi się równolegle, tuż pod kołnierzem korony (średnica ok. 17 mm). Takie miejsce chwytu daje trzy korzyści. Po pierwsze jest powyżej środka ciężkości, więc figura wisi stabilnie i nie przewraca się w szczękach. Po drugie kołnierz nad szczękami działa jak zaczep kształtowy: nawet przy poślizgu figura nie wysunie się w dół, więc chwyt jest częściowo kształtowy, a częściowo cierny. Po trzecie szczęki nie zasłaniają podstawy, więc figurę można postawić na sąsiednim polu planszy bez kolizji z innymi figurami.

Wymagany skok szczęk: rozwarcie musi być większe od największej średnicy figury (podstawa 20 mm) z luzem na niedokładne pozycjonowanie, a zamknięcie musi dojść do średnicy korpusu 17 mm. W modelu CAD do sprawdzenia kolizji i pozycji chwytu użyto uproszczonej figury („Skoczek.ipt”), oznaczonej w BOM jako element odniesienia (nie wchodzi do zestawienia części).

## 1.2 Chwytak: wybór schematu kinematycznego

<img src="chwytak-cad-cam/chwytak-cad-cam/docs/img/db79b2d6.jpg" width="520" />

*Rys. 2. Schemat kinematyczny nr 14: dwa zazębione koła zębate i równoległowody*

Wybrano schemat nr 14: dwa jednakowe koła zębate zazębione ze sobą, z których każde napędza ramię równoległowodu (czworoboku przegubowego) niosącego szczękę. Przełożenie siły dla tego schematu to:

**P / F = 2 · l₂ · cos θ / (l₁ · sin θ)**

Powody wyboru:

- Serwo MG996R daje ruch obrotowy, który wystarczy osadzić na osi jednego koła; drugie koło obraca się z tą samą prędkością w przeciwną stronę, więc obie szczęki zamykają się symetrycznie bez dodatkowego mechanizmu.
- Równoległowód utrzymuje szczęki stale równoległe do siebie, więc powierzchnie chwytne zawsze przylegają całą powierzchnią do figury, niezależnie od jej średnicy.
- Konstrukcja składa się z prostych płaskich części (podstawa, 4 wahacze, 2 szczęki, 2 koła), które łatwo wydrukować w 3D bez podpór.
- Napęd bezpośredni z serwa (bez śruby i nakrętki) daje szybkie zamykanie (ok. 0,1 s) i prostą regulację PWM.

# 2. Chwytak

## 2.1 Obliczenia analityczne

### Założenia projektowe i dane

| Wielkość                                            | Symbol | Wartość                 | Źródło              |
|---------------------------------------------------------|------------|-----------------------------|-------------------------|
| Moment serwa (4,8 V)                                    | M_s        | 9,4 kg·cm ≈ 0,92 N·m        | karta katalogowa MG996R |
| Moment serwa (6 V)                                      | M_s6       | 11 kg·cm ≈ 1,08 N·m         | karta katalogowa MG996R |
| Prędkość serwa                                          | ω          | 0,17 s / 60° (4,8 V)        | karta katalogowa        |
| Przełożenie kół                                         | i          | 1:1 (2 × 44 zęby, m = 1 mm) | model CAD               |
| Długość ramienia wahacza (rozstaw otworów)              | l₂         | 30 mm                       | model CAD               |
| Promień rozmieszczenia sworznia na kole                 | r_k        | 12 mm                       | model CAD               |
| Zakres obrotu wahaczy                                   | Δθ         | 30° (od 30° do 0°)          | wiązanie Kątowe:1       |
| Współczynnik tarcia PLA–PLA                             | μ          | 0,3                         | przyjęto                |
| Współczynnik dynamiczny (przyspieszenia ruchu ramienia) | k_d        | 1,5                         | przyjęto                |
| Współczynnik bezpieczeństwa chwytu                      | S          | 2                           | przyjęto                |
| Masa figury                                             | m          | 10 g (granicznie 30 g)      | pkt 1.1                 |

### Wymagana siła chwytu

Figurę trzymają dwie szczęki, a każda działa siłą normalną F. Siła tarcia na obu szczękach musi przenieść ciężar figury z zapasem:

2 · μ · F ≥ m · g · k_d · S → F_min = m · g · k_d · S / (2 · μ)

F_min = 0,010 · 9,81 · 1,5 · 2 / (2 · 0,3) = **0,49 N** (dla 30 g: 1,47 N)

Wartość jest bardzo mała, bo figura jest lekka. Dodatkowo kołnierz figury działa jako zaczep kształtowy, więc obliczenie tarciowe jest konserwatywne.

### Siła chwytu dostępna z serwa (adaptacja schematu 14)

We wzorze schematu siłę wejściową P przykłada ramię l₁, a moment wejściowy wynosi M = P · l₁ · sin θ. W projekcie napęd jest obrotowy, więc tę wielkość zastępuje się bezpośrednio momentem serwa M_s. Moment rozkłada się na dwa koła (przełożenie 1:1), a każde koło napędza swój wahacz o długości l₂. Po podstawieniu:

F = M_s / (2 · l₂ · cos θ)

| Położenie                     | cos θ | F na szczękę (4,8 V)        | F na szczękę (6 V) |
|-----------------------------------|-----------|---------------------------------|------------------------|
| θ = 0° (szczęki zamknięte, chwyt) | 1,000     | 0,92 / (2 · 0,030) = **15,3 N** | 18,0 N                 |
| θ = 30° (szczęki otwarte)         | 0,866     | 17,7 N                          | 20,8 N                 |

Zapas siły chwytu względem wymaganej: n = 15,3 / 0,49 ≈ **31** (dla figury 30 g: ok. 10). Serwo w praktyce nie musi pracować z pełnym momentem; siłę chwytu można ograniczyć, zatrzymując serwo w położeniu tuż za stykiem z figurą.

### Skok szczęk i czas zamykania

Przemieszczenie poprzeczne jednej szczęki przy obrocie wahacza o 30°:

s = l₂ · sin 30° = 30 · 0,5 = **15 mm na szczękę**, czyli ok. 30 mm zmiany rozwarcia

Jednocześnie szczęka przesuwa się wzdłuż osi chwytaka o l₂ · (1 − cos 30°) = 30 · 0,134 ≈ 4 mm (cecha równoległowodu, uwzględniona przy podchodzeniu do figury). Skok 30 mm z zapasem pokrywa zakres od średnicy korpusu 17 mm do rozwarcia większego niż podstawa 20 mm.

t = 0,17 s · 30° / 60° ≈ **0,09 s** (czas pełnego zamknięcia)

### Sprawdzenie sworznia i otworu w kole

Siła obwodowa na sworzniu łączącym koło z wahaczem (każde koło przenosi połowę momentu):

F_k = (M_s / 2) / r_k = 0,46 / 0,012 ≈ **38 N**

Nacisk powierzchniowy w otworze koła (sworzeń M2,5, grubość koła 5 mm): p = F_k / (d · g) = 38 / (2,5 · 5) ≈ **3 MPa**, czyli wielokrotnie mniej niż wytrzymałość PLA na ściskanie (ok. 50 MPa).

### Obciążenie przyjęte do MES

Do analizy MES przyjęto przypadek najgorszy: serwo zasilane 6 V z pełnym momentem, zablokowane na figurze. Siła na ramieniu wynosi 1,08 / 0,030 = 36 N, a po zaokrągleniu w górę przyjęto **40 N**.

## 2.2 Model CAD

Model wykonano w Autodesk Inventor 2027 jako złożenie cad_kopia.iam. Części własne: Podstawa, Wahacz (4 wystąpienia), Szczęka (2 wystąpienia), Przekładnia walcowa 1 i 2. Elementy zakupowe: serwo MG996R i orczyk okrągły (zaimportowane z plików STEP) oraz elementy złączne z Content Center (normy ISO/DIN).

<img src="chwytak-cad-cam/chwytak-cad-cam/docs/img/4bfc9560.jpg" width="600" />

*Rys. 3. Złożenie chwytaka, widok z góry: podstawa, serwo, koła zębate, wahacze, szczęki i figura*

### Koła zębate

Koła zaprojektowano generatorem „Przekładnia walcowa” (Design Accelerator): moduł 1 mm, 44 zęby każde, przełożenie 1,0, kąt przyporu 20°, szerokość wieńca 5 mm, odległość osi 44 mm. Generator potwierdził poprawność projektu („Obliczenia wskazują na zgodność projektu”). Koło 1 jest napędzane przez serwo, koło 2 obraca się w przeciwną stronę. Oba koła leżą w jednej płaszczyźnie (wiązanie Zestawiające typu Wyrównane między czołami kół).

<img src="chwytak-cad-cam/chwytak-cad-cam/docs/img/d76df0eb.jpg" width="600" />

*Rys. 4. Generator przekładni walcowej: m = 1 mm, z = 44/44, a = 44 mm, b = 5 mm*

<img src="chwytak-cad-cam/chwytak-cad-cam/docs/img/e6e7c8ac.jpg" width="520" />

*Rys. 5. Koła zębate po wyrównaniu do wspólnej płaszczyzny*

### Wahacze i sworznie

Wahacze to płaskie łączniki z dwoma otworami w rozstawie 30 mm (l₂). Górne wahacze są połączone z kołami sworzniami M2,5 dokręconymi nakrętkami ISO 4032. Na kole 2 zastosowano śrubę ISO 7045 M2,5x20, a na kole 1 śrubę z łbem stożkowym ISO 7046-1 M2,5x16 w gnieździe stożkowym 5,5 mm / 90°. Łeb stożkowy jest schowany w kole, więc nie koliduje z orczykiem serwa, a nakrętka jest po stronie wahacza.

<img src="chwytak-cad-cam/chwytak-cad-cam/docs/img/389608e3.jpg" width="520" />

*Rys. 6. Wahacz: dwa otwory przegubowe w rozstawie 30 mm*

<img src="chwytak-cad-cam/chwytak-cad-cam/docs/img/fd07310a.jpg" width="520" />

*Rys. 7. Sworznie przechodzące przez koła i wahacze*

<img src="chwytak-cad-cam/chwytak-cad-cam/docs/img/721da8f8.jpg" width="520" />

*Rys. 8. Nakrętki ISO 4032 na sworzniach*

<img src="chwytak-cad-cam/chwytak-cad-cam/docs/img/702cc99f.jpg" width="520" />

*Rys. 9. Pierwotna kolizja nakrętki sworznia z orczykiem, która wymusiła zmianę na śrubę z łbem stożkowym*

<img src="chwytak-cad-cam/chwytak-cad-cam/docs/img/17801581.jpg" width="520" />

*Rys. 10. Gniazdo stożkowe 5,5 mm / 90° w kole 1*

<img src="chwytak-cad-cam/chwytak-cad-cam/docs/img/cbad3600.jpg" width="520" />

*Rys. 11. Koło 1 z orczykiem; śruba stożkowa schowana w gnieździe nie wystaje ponad czoło koła*

<img src="chwytak-cad-cam/chwytak-cad-cam/docs/img/a27a69cf.jpg" width="520" />

*Rys. 12. Wyjście gwintu po stronie wahacza z nakrętką*

### Serwo i orczyk

Serwo MG996R jest przykręcone do podstawy czterema śrubami ISO 7045 M2,5x8 z podkładkami ISO 7089, wkręcanymi w mosiężne wkładki gwintowane wtopione w słupki podstawy (otwory Ø3,5 mm, głębokość 5 mm, wysokość słupka 18,1 mm). Koło 1 jest osadzone na okrągłym orczyku serwa (oś orczyka współosiowa z kołem, płaska tylna powierzchnia orczyka dosunięta do czoła koła) i przykręcone do niego czterema wkrętami M2x6 przez otwory Ø2,4 mm w kole. Wałek wielowypustowy serwa nie dotyka koła; moment przenosi wyłącznie orczyk.

<img src="chwytak-cad-cam/chwytak-cad-cam/docs/img/cd383f4c.jpg" width="560" />

*Rys. 13. Słupki podstawy z otworami Ø3,5 mm na wkładki gwintowane*

<img src="chwytak-cad-cam/chwytak-cad-cam/docs/img/94ebeb24.jpg" width="520" />

*Rys. 14. Śruby M2,5x8 z podkładkami na uszach serwa (stan końcowy)*

<img src="chwytak-cad-cam/chwytak-cad-cam/docs/img/302289d7.jpg" width="520" />

*Rys. 15. Wałek serwa nie dotyka koła, napęd przez orczyk*

<img src="chwytak-cad-cam/chwytak-cad-cam/docs/img/3528e08a.jpg" width="560" />

*Rys. 16. Orczyk przykręcony do koła 1 czterema wkrętami M2x6*

<img src="chwytak-cad-cam/chwytak-cad-cam/docs/img/b738fca6.jpg" width="520" />

*Rys. 17. Odległość łbów wkrętów orczyka od obudowy serwa (1,5 mm przy łbie 1,6 mm)*

Uwaga konstrukcyjna: łby wkrętów orczyka (1,6 mm) są o 0,1 mm wyższe niż szczelina do korpusu serwa (1,5 mm). W wykonaniu rzeczywistym problem usuwa podkładka 0,5 mm pod każdym uchem serwa (podniesienie serwa), co uwzględniono w liczbie podkładek w kosztorysie.

### Rysunek złożeniowy i BOM

<img src="chwytak-cad-cam/chwytak-cad-cam/docs/img/4eb9672e.jpg" width="640" />

*Rys. 18. Rysunek złożeniowy chwytaka z numerami pozycji i listą części*

| Poz. | Nazwa / norma                        | Ilość | Uwagi                            |
|----------|------------------------------------------|-----------|--------------------------------------|
| 1        | Podstawa                                 | 1         | druk 3D PLA                          |
| 2        | Wahacz                                   | 4         | druk 3D PLA                          |
| 3        | Szczęka                                  | 2         | druk 3D PLA                          |
| 4        | Przekładnia walcowa 1 (koło napędzające) | 1         | druk 3D PLA, m = 1, z = 44           |
| 5        | Przekładnia walcowa 2 (koło napędzane)   | 1         | druk 3D PLA, m = 1, z = 44           |
| 6        | Serwo MG996R                             | 1         | zakupowy                             |
| 7        | Nakrętka ISO 4032 M2,5                   | 7         |                                      |
| 8        | Śruba ISO 7045 M2,5x12                   | 1         |                                      |
| 9        | Śruba ISO 7045 M2,5x8                    | 4         | mocowanie serwa                      |
| 10       | Śruba ISO 7045 M2,5x16                   | 1         |                                      |
| 11       | Śruba ISO 4762 (DIN 912) M2,5x20         | 4         | przeguby wahaczy                     |
| 12       | Śruba ISO 7045 M2,5x20                   | 1         | sworzeń koła 2                       |
| 13       | Podkładka ISO 7089 2,5                   | 2         | w modelu; w realizacji 24 (dystanse) |
| 14       | Orczyk okrągły MG996R (arm_round)        | 1         | z zestawu serwa                      |
| 15       | Śruba ISO 7046-1 M2,5x16 (stożkowa)      | 1         | sworzeń koła 1                       |
| 16       | Wkręt ISO 7045 M2x6                      | 4         | orczyk–koło                          |

Figura (Skoczek.ipt) ma w strukturze BOM ustawioną wartość „Odniesienie”, więc nie występuje w zestawieniu.

# 3. Analiza

## 3.1 Analiza ruchu

### Nadanie wiązań

Podstawa jest elementem nieruchomym. Wiązania zastosowane w złożeniu:

- Wstawiające: połączenia sworzniowe wahaczy z kołami, podstawą i szczękami (oś plus płaszczyzna), śruby i nakrętki.
- Zestawiające (oś–oś, płaszczyzna–płaszczyzna, Wyrównane): koła współpłaszczyznowe, serwo na słupkach z odsunięciem 0,5 mm na podkładki, orczyk współosiowo z kołem.
- Kątowe:1 jako wiązanie sterujące: kąt wahacza względem podstawy, sterowany w zakresie od 30° (otwarty) do 0° (zamknięty) poleceniem „Steruj”.

Aby sterowanie wiązaniem działało, trzeba było wyłączyć opcję „Adaptacyjny” na kole 1. Adaptacyjność powstała przy edycji części w kontekście złożenia (rzutowanie geometrii innych części) i blokowała rozwiązanie łańcucha kinematycznego („Nie znaleziono rozwiązania”).

<img src="chwytak-cad-cam/chwytak-cad-cam/docs/img/7b0eefdd.jpg" width="640" />

*Rys. 19. Drzewo wiązań złożenia z wiązaniem sterującym Kątowe:1*

### Kluczowe pozycje chwytaka

<img src="chwytak-cad-cam/chwytak-cad-cam/docs/img/eb55b1db.jpg" width="620" />

*Rys. 20. Pozycja otwarta (Kątowe:1 = 30°): podejście do figury*

<img src="chwytak-cad-cam/chwytak-cad-cam/docs/img/6aad1f95.jpg" width="620" />

*Rys. 21. Pozycja zamknięta (Kątowe:1 = 0°): chwyt figury pod kołnierzem*

<img src="chwytak-cad-cam/chwytak-cad-cam/docs/img/ba6df1f9.jpg" width="560" />

*Rys. 22. Pozycja otwarta, widok od strony serwa*

<img src="chwytak-cad-cam/chwytak-cad-cam/docs/img/3b8ca3e5.jpg" width="560" />

*Rys. 23. Pozycja zamknięta, widok od strony serwa*

### Analiza kolizji

Analizę wpływu (kolizji) przeprowadzono na całym złożeniu z opcją dokładnej analizy gwintu. Pierwsze uruchomienie wykazało 22 przecięcia, w tym kolizje kół z sobą, kół ze śrubami i koła z orczykiem. Po poprawkach (wyrównanie kół, śruba stożkowa, zmiana otworów) wynik końcowy to 16 przecięć, wszystkie zamierzone:

- 7 połączeń gwintowych (śruba w nakrętce lub wkładce);
- 4 części z Content Center bez gwintu modelowanego;
- 4 wkręty samogwintujące M2 w otworach orczyka (ok. 3 mm³ każdy, gwint wcina się w tworzywo);
- wałek wielowypustowy serwa w piaście orczyka (26,3 mm³, połączenie wciskowe).

<img src="chwytak-cad-cam/chwytak-cad-cam/docs/img/b3cd74b5.jpg" width="560" />

*Rys. 24. Pierwsza analiza kolizji: 22 przecięcia*

<img src="chwytak-cad-cam/chwytak-cad-cam/docs/img/fbd794bb.jpg" width="560" />

*Rys. 25. Końcowa analiza kolizji: 16 przecięć, wyłącznie zamierzone*

## 3.2 Obliczenia MES

### Wybór krytycznej części

Za część krytyczną uznano szczękę. Przenosi ona bezpośrednio siłę chwytu na długim, wysuniętym ramieniu, a jest mocowana tylko w dwóch otworach przegubowych, więc pracuje jak wspornik zginany. Koła i wahacze są krótsze i obciążone głównie na ścinanie i docisk, co sprawdzono analitycznie w pkt 2.1.

<img src="chwytak-cad-cam/chwytak-cad-cam/docs/img/5bffb36e.jpg" width="520" />

*Rys. 26. Szczęka w złożeniu: czoło ramienia styka się z figurą*

### Warunki brzegowe

| Parametr    | Wartość                                                                                            |
|-----------------|--------------------------------------------------------------------------------------------------------|
| Materiał        | ABS z biblioteki Inventora (brak PLA w bibliotece): Re = 20 MPa, Rm = 29,6 MPa, E = 2,24 GPa, ν = 0,38 |
| Utwierdzenie    | Nieruchome na powierzchniach 2 otworów przegubowych                                                    |
| Obciążenie      | Siła 40 N na czole ramienia szczęki (powierzchnia styku z figurą), kierunek −X                         |
| Siatka          | średni rozmiar 0,1, minimalny 0,2, gradacja 1,5, elementy zakrzywione                                  |
| Objętość części | 5558,63 mm³                                                                                            |

<img src="chwytak-cad-cam/chwytak-cad-cam/docs/img/ecab718e.jpg" width="520" />

*Rys. 27. Wybór materiału ABS*

<img src="chwytak-cad-cam/chwytak-cad-cam/docs/img/7c3fe656.jpg" width="520" />

*Rys. 28. Utwierdzenia na otworach przegubowych*

<img src="chwytak-cad-cam/chwytak-cad-cam/docs/img/eb4c44c1.jpg" width="480" />

*Rys. 29. Siła 40 N przyłożona do czoła szczęki*

### Wyniki

| Wielkość                            | Wynik             |
|-----------------------------------------|-----------------------|
| Naprężenie zredukowane von Misesa (max) | 4,10 MPa              |
| Przemieszczenie (max)                   | 0,068 mm              |
| Współczynnik bezpieczeństwa (min)       | 4,88                  |
| Reakcja w utwierdzeniu                  | 40 N, moment 0,66 N·m |

<img src="chwytak-cad-cam/chwytak-cad-cam/docs/img/4d178d69.jpg" width="620" />

*Rys. 30. Naprężenia zredukowane von Misesa: max 4,10 MPa*

<img src="chwytak-cad-cam/chwytak-cad-cam/docs/img/f5bf2c54.jpg" width="620" />

*Rys. 31. Przemieszczenia: max 0,068 mm*

<img src="chwytak-cad-cam/chwytak-cad-cam/docs/img/39bb9626.jpg" width="620" />

*Rys. 32. Współczynnik bezpieczeństwa: min 4,88*

Wnioski z MES: nawet przy najgorszym przypadku (pełny moment serwa przy 6 V) szczęka z ABS ma współczynnik bezpieczeństwa 4,88, a ugięcie 0,07 mm jest pomijalne dla chwytu. Dla PLA, z którego część będzie drukowana (Re ok. 50 MPa), współczynnik wyniósłby ok. 12. Należy pamiętać, że wydruk 3D jest anizotropowy, a wytrzymałość między warstwami jest niższa, dlatego szczęki drukuje się na płasko, tak aby warstwy były równoległe do płaszczyzny zginania.

# 4. CAM

## 4.1 Druk 3D

### Przygotowanie modeli

Wszystkie części własne (Podstawa, 4 × Wahacz, 2 × Szczęka, 2 koła zębate) wyeksportowano z plików .ipt do formatu STL. Części ułożono na stole płaską największą powierzchnią w dół (polecenie „Połóż na ścianie”), dzięki czemu nie wymagają podpór. Podstawę obrócono słupkami do góry. Wszystkie części zmieszczono na jednym stole (Auto-ułożenie).

<img src="chwytak-cad-cam/chwytak-cad-cam/docs/img/13506747.jpg" width="560" />

*Rys. 33. Bambu Studio: części przed ułożeniem (podstawa odwrócona)*

<img src="chwytak-cad-cam/chwytak-cad-cam/docs/img/0dc3ae3f.jpg" width="600" />

*Rys. 34. Bambu Studio: wynik cięcia, wszystkie części na jednym stole*

| Parametr      | Wartość                                                 |
|-------------------|-------------------------------------------------------------|
| Drukarka          | Bambu Lab P1S, dysza 0,4 mm, stół Textured PEI              |
| Materiał          | PLA Basic                                                   |
| Wysokość warstwy  | 0,2 mm                                                      |
| Zużycie filamentu | 35,62 g (11,75 m)                                           |
| Czas              | przygotowanie 6 min 14 s, druk 1 h 11 min, razem 1 h 17 min |

### Wybór materiału

Wybrano PLA, ponieważ:

- jest sztywny (E ok. 3,5 GPa), co daje małe ugięcia szczęk i dokładne zazębienie kół;
- ma wyższą granicę plastyczności niż ABS użyty w MES, więc wynik MES jest po stronie bezpiecznej;
- drukuje się bez komory i bez skurczu, co jest ważne przy kołach zębatych o module 1 mm;
- współczynnik tarcia PLA–PLA (ok. 0,3) przyjęty w obliczeniach odpowiada parze szczęka–figura.

Obciążenia są małe, a chwytak nie pracuje w podwyższonej temperaturze, więc ograniczenia PLA (mięknięcie ok. 55 °C) nie mają znaczenia.

### Wycena z filamentu

Filament PLA Rosa3D: 49,90 zł za szpulę 300 g, czyli 0,166 zł/g. Wydruk z zapasem na nieudane próby przyjęto jako 36 g: 36 · 0,166 ≈ **5,99 zł**. Bambu Studio przy domyślnej cenie filamentu podaje 0,71 zł; różnica wynika z ceny ustawionej w profilu slicera, a do kosztorysu przyjęto rzeczywistą cenę zakupu.

## 4.2 Wycena zlecenia wydruku (cadxpert)

<img src="chwytak-cad-cam/chwytak-cad-cam/docs/img/21199735.jpg" width="640" />

*Rys. 35. Wycena zlecenia druku w serwisie cadxpert.pl*

| Część                                 | Ilość | Cena \[zł netto\] |
|-------------------------------------------|-----------|-----------------------|
| Przekładnia walcowa 1                     | 1         | 14,52                 |
| Przekładnia walcowa 2                     | 1         | 14,68                 |
| Podstawa                                  | 1         | 60,62                 |
| Szczęka                                   | 2         | 2 × 11,51 = 23,02     |
| Wahacz                                    | 4         | 4 × 4,00 = 16,00      |
| **Razem netto**                           |           | **128,84**            |
| VAT 23%                                   |           | 29,64                 |
| **Razem brutto** (odbiór osobisty Kraków) |           | **158,48**            |

Uwaga: wycena została wygenerowana dla materiału TPU 90A w technologii SLS. TPU jest elastomerem (materiał giętki), więc nie nadaje się na koła zębate i wahacze chwytaka. Przy faktycznym zamówieniu należy wybrać PA12 (SLS) lub PLA (FDM); cena PA12 jest zbliżonego rzędu. Porównanie pokazuje, że druk na własnej drukarce (ok. 6 zł filamentu) jest kilkudziesięciokrotnie tańszy niż zlecenie zewnętrzne.

## 4.3 CNC

Nie dotyczy. Wszystkie części własne są wykonywane metodą druku 3D (FDM), więc wycena frezowania nie jest potrzebna.

# 5. Dokumentacja

## 5.1 Rysunki złożeniowe i wykonawcze

Rysunek złożeniowy (cad_kopia.idw) zawiera widok z przodu, dwa widoki boczne, dwa widoki izometryczne, listę części (BOM) oraz numery pozycji 1–16 (rys. 18). Kolumnę OPIS usunięto z listy części, żeby tabela zmieściła się w polu rysunku.

<img src="chwytak-cad-cam/chwytak-cad-cam/docs/img/7015f4a8.jpg" width="600" />

*Rys. 36. Lista części na rysunku złożeniowym*

Rysunki wykonawcze części własnych (Podstawa, Wahacz, Szczęka, Przekładnia walcowa 1 i 2): **do uzupełnienia**.

## 5.2 Instrukcja montażu

1.  Wydrukuj części z PLA zgodnie z pkt 4.1 i oczyść otwory wiertłem Ø2,5 mm (przeguby) oraz Ø2,4 mm (otwory orczyka w kole 1).
2.  Wtop lutownicą (ok. 200 °C) 4 wkładki gwintowane M2,5 w słupki podstawy (otwory Ø3,5 mm).
3.  Ustaw serwo w pozycji środkowej sygnałem PWM, zanim nałożysz orczyk.
4.  Przykręć orczyk okrągły do koła 1 czterema wkrętami M2x6 (od strony orczyka).
5.  Włóż śrubę stożkową M2,5x16 w gniazdo koła 1, a śrubę M2,5x20 w otwór koła 2.
6.  Połóż na słupki podstawy podkładki dystansowe 0,5 mm, ustaw serwo i przykręć je śrubami M2,5x8 z podkładkami do wkładek.
7.  Wciśnij orczyk z kołem 1 na wałek serwa i dokręć centralną śrubą M2,5x12. Załóż koło 2 na jego oś tak, aby zęby weszły w zazębienie przy pozycji, w której wahacze są ustawione symetrycznie.
8.  Załóż górne wahacze na sworznie kół i skontruj je nakrętkami M2,5 (dokręć tak, żeby przegub obracał się bez luzu osiowego).
9.  Połącz dolne wahacze z podstawą, a wszystkie wahacze ze szczękami śrubami M2,5x20 (ISO 4762) z podkładkami dystansowymi między częściami i nakrętkami.
10. Sprawdź ruch: przy obrocie serwa obie szczęki powinny zamykać się symetrycznie i równolegle bez zacięć w zakresie 30°. Ustaw w sterowniku skrajne położenia PWM odpowiadające pozycjom otwartej i zamkniętej.

## 5.3 Zestawienie kosztów

Ceny elementów zakupowych pochodzą ze wspólnego kosztorysu grupy (arkusz „Kosztorysy CAD”). „Cena opakowania” to koszt zakupu całego opakowania, a „Koszt zużycia” to część ceny przypadająca na liczbę sztuk zużytych w chwytaku.

| Element                        | Cena opakowania \[zł\] | Szt. w opakowaniu | Ilość | Koszt zużycia \[zł\] |
|------------------------------------|----------------------------|-----------------------|-----------|--------------------------|
| Śruba M2,5x20 DIN 912 / ISO 4762   | 1,60                       | 10                    | 5         | 0,80                     |
| Śruba M2,5x8 ISO 7045              | 1,59                       | 20                    | 4         | 0,32                     |
| Śruba M2,5x12 ISO 7045             | 1,00                       | 25                    | 1         | 0,04                     |
| Śruba M2,5x16 ISO 7045             | 1,01                       | 10                    | 1         | 0,10                     |
| Nakrętka M2,5 ISO 4032             | 1,70                       | 30                    | 7         | 0,40                     |
| Podkładka M2,5 ISO 7089            | 1,50                       | 100                   | 24        | 0,36                     |
| Wkładka gwintowana M2,5            | 5,50                       | 10                    | 5         | 2,75                     |
| Filament PLA (Rosa3D), g           | 49,90                      | 300                   | 36        | 5,99                     |
| Serwo MG996R                       | 24,00                      | 1                     | 1         | 24,00                    |
| Śruba M2,5x16 DIN 965 / ISO 7046-1 | 53,59                      | 100                   | 1         | 0,54                     |
| **Suma**                           | **141,39**                 |                       |           | **35,29**                |

<img src="chwytak-cad-cam/chwytak-cad-cam/docs/img/6fcd4f7f.jpg" width="640" />

*Rys. 37. Pozycje kosztorysu (wiersze 17–26)*

<img src="chwytak-cad-cam/chwytak-cad-cam/docs/img/8f3b7e84.jpg" width="560" />

*Rys. 38. Podsumowanie kosztorysu grupy*

Koszt materiałowy jednego chwytaka (zużyte ilości) wynosi ok, **35,29 zł**, a koszt zakupu wszystkich opakowań ok, **141,39 zł**. Najdroższa pozycja w zakupie to opakowanie 100 śrub DIN 965 z RS Components, z którego potrzebna jest jedna sztuka; w kosztach jednostkowych dominuje serwo MG996R.

# 6. Wnioski

- Zaprojektowano chwytak według schematu 14 (dwa koła zębate i równoległowody), napędzany jednym serwem MG996R, z równoległym ruchem szczęk o skoku ok. 30 mm.
- Siła chwytu z serwa (15,3 N na szczękę) jest ok. 31 razy większa od wymaganej do utrzymania hetmana, a chwyt pod kołnierzem dodatkowo zabezpiecza figurę kształtowo.
- Symulacja ruchu (wiązanie Kątowe:1, 30°→0°) potwierdziła poprawną kinematykę, a analiza kolizji po poprawkach wykazała wyłącznie zamierzone przecięcia.
- MES szczęki przy 40 N daje naprężenia 4,1 MPa i współczynnik bezpieczeństwa 4,9 (ABS), a dla PLA ok. 12.
- Wszystkie części drukują się bez podpór w 1 h 17 min z 36 g PLA. Koszt materiałów jednego egzemplarza to ok. 35 zł, z czego większość stanowi serwo.
- Do poprawy w kolejnej iteracji: szczelina między łbami wkrętów orczyka a korpusem serwa (obecnie rozwiązana podkładkami pod serwem), rysunki wykonawcze części oraz wycena zewnętrzna w materiale sztywnym (PA12).
