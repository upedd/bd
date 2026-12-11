---
title: "2016/17 A: Dieta"
parent: Kolokwia
nav_order: 7
---

# SQL (Oracle): kolokwium „Dieta” (2016/17), rozwiązania i wnioski

Rozwiązania 7 zadań z kolokwium o posiłkach i zapotrzebowaniu na składniki odżywcze (wersja A), z wynikami, wyjaśnieniem i pułapkami. Wyniki zostały sprawdzone przez wykonanie zapytań na danych z pliku `dieta.sql`.

Prawie każde zadanie opiera się na jednym pomocniczym zbiorze: **zawartość składnika w posiłku** = suma `porcje × zawartość w porcji`. Opłaca się go zapisać raz, jako CTE `zawartosc`.

| Zadanie | Główna technika |
|---|---|
| 1 | `GROUP BY` + `COUNT` |
| 2 | złączenie z warunkiem w `ON`, `SUM(a*b)`, `ORDER BY … DESC` |
| 3 | self-join po produkcie, `a.posilek < b.posilek`, `HAVING COUNT(*) >= 3` |
| 4 | agregacja + dzielenie przez stałą z drugiej tabeli (złączenie lub podzapytanie skalarne) |
| 5 | argmin/argmax w grupie: `MIN`/`MAX` + złączenie zwrotne albo `RANK() OVER (PARTITION BY …)` |
| 6 | kwantyfikator „istnieje”: `EXISTS` / `JOIN` + `DISTINCT`, `LEFT JOIN` + `COALESCE` |
| 7 | agregacja dwupoziomowa (`MAX − MIN` z udziałów procentowych), sortowanie po wyrażeniu |

---

## 0. Dane i ich pułapki

### Schemat

- `dostarcza(co, czego, ile)`, PK `(co, czego)`: produkt `co` zawiera `ile` jednostek składnika `czego` w jednej porcji.
- `potrzebuje(kto, czego, ile)`, PK `(kto, czego)`: osoba kategorii `kto` (`M`, `K`, `D`: mężczyzna, kobieta, dziecko) potrzebuje `ile` jednostek składnika `czego`.
- `obejmuje(posilek, co, ile)`, PK `(posilek, co)`: posiłek zawiera `ile` porcji produktu `co`.

Czego brakuje:
- **Nie ma kluczy obcych.** `obejmuje.co` może wskazywać produkt, którego nie ma w `dostarcza`, a w `dostarcza` może brakować wiersza dla jakiegoś składnika.
- **Nie ma tabeli posiłków ani składników.** Posiłek „istnieje” tylko przez swoje wiersze w `obejmuje`, a lista składników to wartości `czego`.
- **`ile` nie ma `NOT NULL`** w żadnej tabeli. `obejmuje.ile` to `NUMBER(1)`, czyli najwyżej 9 porcji.

> `set lin 160` to polecenie **SQL*Plus** (szerokość wydruku), a nie SQL. W innym narzędziu można je pominąć.

### Posiłki i zawartość składników

Zawartość = `SUM(obejmuje.ile * dostarcza.ile)` w obrębie posiłku i składnika.

| POSILEK | SKŁAD (porcje) | PRODUKTY | ENERGIA | BIALKO | TLUSZCZE | CUKRY |
|---|---|---:|---:|---:|---:|---:|
| Andzela | awokado×1, lody×4, ryz×2 | 3 | 1338 | 24 | 41 | **221** |
| Dublin | ostrygi×2, piwo×5 | 2 | **380** | 35 | 10 | **35** |
| Dzesika | gruszka×3, homar×2, ryz×2, wino×2 | 4 | 1204 | 55 | **4** | 206 |
| Halina | endywia×2, indyk×1, ryz×1 | 3 | 493 | 32 | 6 | 81 |
| Jadzia | muesli×2 | 1 | 740 | 18 | 14 | 136 |
| Janusz | bigos×6, chleb×2, kisiel×2, piwo×5 | 4 | **1564** | **71** | **62** | 181 |
| Janusz light | bigos×4, kisiel×2, piwo×3 | 3 | 836 | 39 | 40 | 81 |
| Kazio | chleb×2, nutella×1 | 2 | 925 | **16** | 33 | 139 |
| Leniwy Roman | chleb×2, udziec×1 | 2 | 626 | 28 | 20 | 82 |
| Nicea | jajo×1, ryz×2, tunczyk×1 | 3 | 1037 | 53 | 22 | 159 |
| Post | dorsz×2, endywia×4, ziemniaki×3 | 3 | 469 | 46 | **4** | 64 |
| Radom | chleb×1, ser×1 | 2 | 526 | 34 | 24 | 43 |
| Roman | udziec×1, ziemniaki×2 | 2 | 408 | 22 | 18 | 40 |
| Wege | endywia×2, fasola×1, ryz×1 | 3 | 729 | 32 | 5 | 143 |

Pogrubione są minima i maksima z zadania 5.

### Zapotrzebowanie i progi 20%

| SKŁADNIK | M | K | D | 20% M | 20% K | 20% D |
|---|---:|---:|---:|---:|---:|---:|
| energia | 3000 | 2200 | 2450 | 600 | 440 | 490 |
| bialko | 75 | 70 | 90 | 15 | 14 | 18 |
| tluszcze | 75 | 65 | 90 | 15 | 13 | 18 |
| cukry | 415 | 365 | 450 | 83 | 73 | 90 |

### Na co uważać

- **Dane są „pełne”:** każdy z 22 produktów ma w `dostarcza` dokładnie 4 wiersze (88 wierszy), każdy produkt z `obejmuje` jest w `dostarcza`, a `potrzebuje` ma wszystkie 3 × 4 kombinacje. Dlatego wiele niedbałych zapytań daje tu dobre wyniki. Zasady mówią jednak, że **zapytania mają działać dla dowolnych danych zgodnych z definicją tabel**, a ta nie gwarantuje pełności (brak FK, brak `NOT NULL`).
- **„Kalorie” to składnik `energia`.** Treść mówi wprost, że energia też jest substancją odżywczą, więc w zadaniach 5–7 liczy się ją razem z białkiem, tłuszczami i cukrami.
- **Wartości dokładnie na progu 20%:** Jadzia ma **18** białka (dokładnie 20% z 90 dla dzieci), a Roman **18** tłuszczy (też dokładnie 20%). „Nie zapewnia 20%” to `<`, a nie `<=` (zadanie 6).
- **Remisy:** Dzesika i Post mają po **4** jednostki tłuszczy (minimum w zadaniu 5), a Wege i Halina po 32 białka (zadanie 4).
- **Złączenie `obejmuje` z `dostarcza` bez filtra po składniku mnoży wiersze ×4** (np. Janusz: 4 produkty → 16 wierszy). Każde `COUNT(*)` po takim złączeniu liczy pary (produkt, składnik), a nie produkty.
- **Dzielenie:** w Oracle `NUMBER / NUMBER` jest dokładne, więc `100 * 32 / 90 = 35,55…`. W bazach z typami całkowitymi (np. Postgres z `INTEGER`) wyszłoby 35. Dlatego mnożymy przez 100 **przed** dzieleniem i nie liczymy na dzielenie całkowite.

---

## Zadanie 1. Liczba różnych produktów w posiłku

> Dla każdego posiłku wypisz, ile różnych produktów obejmuje.

**Pomysł:** zwykłe grupowanie po posiłku.

```sql
SELECT posilek, COUNT(*) AS ile_produktow
FROM obejmuje
GROUP BY posilek
ORDER BY posilek;
```

**Wynik:** 14 wierszy.

| POSILEK | ILE_PRODUKTOW |
|---|---:|
| Andzela | 3 |
| Dublin | 2 |
| Dzesika | 4 |
| Halina | 3 |
| Jadzia | 1 |
| Janusz | 4 |
| Janusz light | 3 |
| Kazio | 2 |
| Leniwy Roman | 2 |
| Nicea | 3 |
| Post | 3 |
| Radom | 2 |
| Roman | 2 |
| Wege | 3 |

**Wyjaśnienie i wnioski:**
- **`COUNT(*)` wystarczy, bo `(posilek, co)` to klucz główny.** Ten sam produkt nie wystąpi w posiłku dwa razy. Bez tego klucza trzeba by pisać `COUNT(DISTINCT co)`. Wersja wzorcowa używa `COUNT(co)`, co tu daje to samo (`co` jest częścią PK, więc nie jest NULL).
- **Nie łącz z `dostarcza`.** Zapytanie `FROM obejmuje JOIN dostarcza … GROUP BY posilek` z `COUNT(*)` dałoby Januszowi **16** zamiast 4 (każdy produkt × 4 składniki). Pomogłoby `COUNT(DISTINCT o.co)`, ale złączenie jest tu po prostu zbędne.
- Posiłek bez produktów nie istnieje w tych danych (nie ma tabeli posiłków), więc nie ma problemu z „zerami”.

---

## Zadanie 2. Posiłki według kaloryczności

> Posortuj posiłki względem malejącej sumarycznej liczby kalorii (wypisz identyfikator posiłku i liczbę kalorii).

**Pomysł:** kalorie posiłku to suma `porcje × energia w porcji` po jego produktach. Złączamy `obejmuje` z wierszami `dostarcza` dla energii.

```sql
SELECT o.posilek,
       COALESCE(SUM(o.ile * d.ile), 0) AS kalorie
FROM obejmuje o
LEFT JOIN dostarcza d ON d.co = o.co AND d.czego = 'energia'
GROUP BY o.posilek
ORDER BY kalorie DESC;
```

**Wynik:** 14 wierszy.

| POSILEK | KALORIE |
|---|---:|
| Janusz | 1564 |
| Andzela | 1338 |
| Dzesika | 1204 |
| Nicea | 1037 |
| Kazio | 925 |
| Janusz light | 836 |
| Jadzia | 740 |
| Wege | 729 |
| Leniwy Roman | 626 |
| Radom | 526 |
| Halina | 493 |
| Post | 469 |
| Roman | 408 |
| Dublin | 380 |

**Wyjaśnienie i wnioski:**
- **Mnożymy przed sumowaniem:** `SUM(o.ile * d.ile)`, a nie `SUM(o.ile) * SUM(d.ile)`. Dla Janusza: 6·126 + 2·196 + 2·103 + 5·42 = 756 + 392 + 206 + 210 = **1564**.
- **Warunek `d.czego = 'energia'` w `ON`, a nie w `WHERE`.** To ta sama pułapka co w lekcji o złączeniach zewnętrznych: warunek na tabelę „opcjonalną” w `WHERE` odrzuca wiersze z NULL-ami i `LEFT JOIN` zamienia się w zwykły `JOIN`.
- **Uwaga do rozwiązania wzorcowego:** ma `LEFT JOIN … WHERE dostarcza.czego = 'energia'`, czyli w praktyce złączenie wewnętrzne. Na tych danych wynik jest identyczny, ale po dodaniu posiłku `Woda` z produktem spoza `dostarcza` (sprawdzone w transakcji wycofanej `ROLLBACK`) wersja wzorcowa go **gubi**, a powyższa wypisuje `Woda | 0`.
- **`COALESCE(…, 0)`:** bez niego taki posiłek miałby `kalorie = NULL`. W Oracle przy `ORDER BY … DESC` NULL-e są domyślnie **na początku**, więc „posiłek bez kalorii” wylądowałby na szczycie listy najbardziej kalorycznych. Alternatywą jest `ORDER BY kalorie DESC NULLS LAST`.
- Brak `NOT NULL` na `obejmuje.ile`: wiersz z `ile = NULL` daje iloczyn NULL, który `SUM` pomija. To rozsądne zachowanie (nieznana liczba porcji nie dokłada kalorii).

---

## Zadanie 3. Pary posiłków z co najmniej 3 wspólnymi produktami

> Wypisz wszystkie pary różnych posiłków, które obejmują co najmniej 3 identyczne produkty.

**Pomysł:** self-join `obejmuje` po produkcie. Każdy wiersz złączenia to jeden wspólny produkt dwóch posiłków. Grupujemy po parze i liczymy.

```sql
SELECT a.posilek AS posilek1, b.posilek AS posilek2
FROM obejmuje a
JOIN obejmuje b ON b.co = a.co AND a.posilek < b.posilek
GROUP BY a.posilek, b.posilek
HAVING COUNT(*) >= 3;
```

**Wynik:**

| POSILEK1 | POSILEK2 |
|---|---|
| Janusz | Janusz light |

Wspólne produkty: **bigos, kisiel, piwo**. Następna w kolejności para (Halina, Wege) ma tylko 2 wspólne produkty (endywia, ryż).

**Wyjaśnienie i wnioski:**
- **`a.posilek < b.posilek`** robi dwie rzeczy naraz: wyklucza pary posiłku z samym sobą („pary **różnych** posiłków”) i wypisuje każdą parę raz.
- **Typowy błąd: brak warunku na różne posiłki.** Bez niego wynik ma **10** wierszy: wszystkie posiłki z co najmniej 3 produktami w parze z samymi sobą (np. `Andzela | Andzela`) oraz obie kolejności `Janusz | Janusz light` i `Janusz light | Janusz`.
- **`<>` zamiast `<`** daje 2 wiersze (obie kolejności). Treść nie mówi, czy para jest uporządkowana. Zwykle przyjmuje się, że `{A, B}` to ta sama para, więc `<` jest lepsze, ale `<>` raczej nie byłby błędem.
- **`COUNT(*)` liczy wspólne produkty**, bo `(posilek, co)` jest kluczem. Wzorcowe `COUNT(DISTINCT A.co)` jest bezpieczniejsze, gdyby klucza nie było.
- **Kryterium to wspólne produkty, a nie porcje.** Janusz ma 6 porcji bigosu, a Janusz light 4. To nadal jeden wspólny produkt.

**Wersja alternatywna (podzapytanie skorelowane):**
```sql
SELECT a.posilek AS posilek1, b.posilek AS posilek2
FROM (SELECT DISTINCT posilek FROM obejmuje) a,
     (SELECT DISTINCT posilek FROM obejmuje) b
WHERE a.posilek < b.posilek
  AND (SELECT COUNT(*)
       FROM obejmuje x JOIN obejmuje y ON y.co = x.co
       WHERE x.posilek = a.posilek AND y.posilek = b.posilek) >= 3;
```
Wynik ten sam (jeden wiersz). Wersja z `GROUP BY` jest krótsza i szybsza, bo nie sprawdza wszystkich 91 par posiłków osobno.

---

## Zadanie 4. Procent zapotrzebowania dziecka na białko

> Posortuj posiłki (malejąco) względem procentowego zaspokojenia zapotrzebowania na białko u dzieci (wypisz identyfikator posiłku i procent pokrytego zapotrzebowania).

**Pomysł:** białko w posiłku liczymy jak kalorie w zadaniu 2, a potem dzielimy przez jedną liczbę: zapotrzebowanie `('D', 'bialko')` = 90.

```sql
SELECT o.posilek,
       ROUND(100 * SUM(o.ile * d.ile) / p.ile, 2) AS procent
FROM obejmuje o
JOIN dostarcza  d ON d.co = o.co AND d.czego = 'bialko'
JOIN potrzebuje p ON p.kto = 'D' AND p.czego = 'bialko'
GROUP BY o.posilek, p.ile
ORDER BY procent DESC;
```

**Wynik:** 14 wierszy.

| POSILEK | PROCENT |
|---|---:|
| Janusz | 78.89 |
| Dzesika | 61.11 |
| Nicea | 58.89 |
| Post | 51.11 |
| Janusz light | 43.33 |
| Dublin | 38.89 |
| Radom | 37.78 |
| Wege | 35.56 |
| Halina | 35.56 |
| Leniwy Roman | 31.11 |
| Andzela | 26.67 |
| Roman | 24.44 |
| Jadzia | 20.00 |
| Kazio | 17.78 |

**Wyjaśnienie i wnioski:**
- **`p.ile` w `GROUP BY`:** złączenie z `potrzebuje` dokłada do każdego wiersza tę samą liczbę 90. Żeby użyć jej obok `SUM` w `SELECT`, musi być w `GROUP BY` (albo w funkcji agregującej, np. `MAX(p.ile)`).
- **Wersja wzorcowa używa podzapytania skalarnego** `(SELECT ile FROM potrzebuje WHERE kto = 'D' AND czego = 'bialko')`. To równie dobre rozwiązanie i daje ten sam wynik. Podzapytanie zwraca dokładnie jeden wiersz dzięki kluczowi `(kto, czego)`.
- **Najpierw `100 *`, potem dzielenie.** W Oracle i tak wychodzi dokładnie, ale w bazie z dzieleniem całkowitym `SUM(...) / 90 * 100` dałoby 0 dla każdego posiłku poniżej 90 białka.
- **Remis Wege–Halina (35,56%):** kolejność między nimi jest nieokreślona. Jeśli ma być stała, dopisz drugi klucz sortowania (`ORDER BY procent DESC, o.posilek`).
- **Przypadek brzegowy:** gdyby w `potrzebuje` zabrakło wiersza `('D', 'bialko')`, wersja ze złączeniem zwróci **0 wierszy**, a wersja z podzapytaniem skalarnym zwróci wszystkie posiłki z procentem NULL. Żadna nie jest „lepsza”: zapotrzebowania po prostu nie ma.
- Kazio (17,78%) to jedyny posiłek poniżej 20% białka dla dziecka. Wraca to w zadaniu 6.

---

## Zadanie 5. Posiłek o minimalnej i maksymalnej zawartości każdego składnika

> Dla każdej substancji odżywczej wypisz posiłek o minimalnej i maksymalnej jej zawartości.

**Pomysł:** to klasyczne **argmin/argmax w grupie**. Najpierw liczymy zawartość każdego składnika w każdym posiłku (`zawartosc`), potem dla każdego składnika wyznaczamy `MIN` i `MAX`, a na końcu **wracamy złączeniem** do `zawartosc`, żeby dowiedzieć się, który posiłek tę wartość osiąga.

```sql
WITH zawartosc AS (
    SELECT o.posilek, d.czego, SUM(o.ile * d.ile) AS ile
    FROM obejmuje o
    JOIN dostarcza d ON d.co = o.co
    GROUP BY o.posilek, d.czego
),
minmax AS (
    SELECT czego, MIN(ile) AS mn, MAX(ile) AS mx
    FROM zawartosc
    GROUP BY czego
)
SELECT m.czego, zmin.posilek AS posilek_min, m.mn,
               zmax.posilek AS posilek_max, m.mx
FROM minmax m
JOIN zawartosc zmin ON zmin.czego = m.czego AND zmin.ile = m.mn
JOIN zawartosc zmax ON zmax.czego = m.czego AND zmax.ile = m.mx
ORDER BY m.czego;
```

**Wynik:**

| CZEGO | POSILEK_MIN | MN | POSILEK_MAX | MX |
|---|---|---:|---|---:|
| bialko | Kazio | 16 | Janusz | 71 |
| cukry | Dublin | 35 | Andzela | 221 |
| energia | Dublin | 380 | Janusz | 1564 |
| tluszcze | Dzesika | 4 | Janusz | 62 |
| tluszcze | Post | 4 | Janusz | 62 |

**Wyjaśnienie i wnioski:**
- **Nie da się tego zrobić samym `GROUP BY czego`.** `SELECT czego, MIN(ile), posilek … GROUP BY czego` jest błędem (`ORA-00979`), bo `posilek` nie jest stały w grupie. Trzeba albo złączenia zwrotnego, albo funkcji okienkowych (niżej).
- **Remisy:** tłuszcze mają **dwa** posiłki z minimum (Dzesika i Post, po 4). Oba są poprawną odpowiedzią, więc oba wypisujemy. Przy remisach i po stronie min, i po stronie max powstałby iloczyn kartezjański remisujących posiłków. W tym układzie (jeden wiersz na składnik) to nieuniknione; czytelniejszy jest format „jeden wiersz na posiłek” z wersji okienkowej.
- **Uwaga do rozwiązania wzorcowego: literówka w drugim złączeniu.** Jest
  ```sql
  JOIN zawartosc maxZaw ON M.czego=minZaw.czego AND maxZaw.ile=max
  ```
  zamiast `M.czego = maxZaw.czego`. Warunek `M.czego = minZaw.czego` jest już spełniony z pierwszego złączenia, więc `maxZaw` **nie jest związany ze składnikiem**. Pasuje do niego dowolny wiersz `zawartosc`, którego ilość *dowolnego* składnika równa się maksimum danego składnika. Na oryginalnych danych przypadkiem nic takiego nie zachodzi (maksima 71, 221, 1564, 62 nie występują przy innych składnikach) i wynik jest poprawny. Po dodaniu posiłku `Fasolka` = fasola×1 (cukry **62**, tłuszcze 2) wersja wzorcowa wypisuje fałszywy wiersz `tluszcze | Fasolka | Fasolka`: Fasolka jest „maksimum tłuszczy”, bo ma 62 **cukrów** (sprawdzone w transakcji wycofanej `ROLLBACK`).
- **„Zawartość” to ilość bezwzględna,** a nie procent zapotrzebowania. Procenty pojawiają się dopiero w zadaniach 4, 6, 7.
- **Przypadek brzegowy:** posiłek, którego żaden produkt nie ma wiersza dla danego składnika, nie ma wiersza w `zawartosc`, więc nie może zostać minimum (choć zawiera 0). Na tych danych to nie występuje, a pełną odporność daje wersja z zadania 6: `posilki × składniki LEFT JOIN zawartosc` z `COALESCE(ile, 0)`.

**Wersja z funkcjami okienkowymi** (jeden wiersz na posiłek-ekstremum):
```sql
WITH zawartosc AS (
    SELECT o.posilek, d.czego, SUM(o.ile * d.ile) AS ile
    FROM obejmuje o
    JOIN dostarcza d ON d.co = o.co
    GROUP BY o.posilek, d.czego
),
rankingi AS (
    SELECT czego, posilek, ile,
           RANK() OVER (PARTITION BY czego ORDER BY ile ASC)  AS r_min,
           RANK() OVER (PARTITION BY czego ORDER BY ile DESC) AS r_max
    FROM zawartosc
)
SELECT czego,
       CASE WHEN r_min = 1 THEN 'MIN' ELSE 'MAX' END AS rodzaj,
       posilek, ile
FROM rankingi
WHERE r_min = 1 OR r_max = 1
ORDER BY czego, rodzaj DESC, posilek;
```

| CZEGO | RODZAJ | POSILEK | ILE |
|---|---|---|---:|
| bialko | MIN | Kazio | 16 |
| bialko | MAX | Janusz | 71 |
| cukry | MIN | Dublin | 35 |
| cukry | MAX | Andzela | 221 |
| energia | MIN | Dublin | 380 |
| energia | MAX | Janusz | 1564 |
| tluszcze | MIN | Dzesika | 4 |
| tluszcze | MIN | Post | 4 |
| tluszcze | MAX | Janusz | 62 |

- **`RANK`, a nie `ROW_NUMBER`:** `ROW_NUMBER` przy remisie wybrałby losowo tylko Dzesikę albo tylko Post.
- Filtr `r_min = 1` musi być w zapytaniu zewnętrznym (`ORA-30483` przy funkcji okienkowej w `WHERE`).
- Gdyby wszystkie posiłki miały tę samą ilość składnika, ten sam posiłek byłby jednocześnie MIN i MAX, a `CASE` oznaczyłby go tylko jako MIN. Na tych danych to nie zachodzi.

**Wersja tylko dla Oracle (nie testowana w Postgresie):** `MIN(posilek) KEEP (DENSE_RANK FIRST ORDER BY ile)` i `MIN(posilek) KEEP (DENSE_RANK LAST ORDER BY ile)` z `GROUP BY czego`. Jest najkrótsza, ale przy remisie zwraca **jeden** posiłek (tu alfabetycznie pierwszy, czyli Dzesika), więc gubi Post.

---

## Zadanie 6. Posiłki, które nie dają 20% zapotrzebowania

> Wypisz posiłki, które nie zapewniają 20% zapotrzebowania na choć jeden składnik odżywczy wśród choć jednej kategorii osób.

**Pomysł:** posiłek jest w wyniku, jeśli **istnieje** para (kategoria osób, składnik), dla której zawartość < 0,2 × zapotrzebowanie. Dwa kwantyfikatory „choć jeden” to jedno `EXISTS` po wierszach `potrzebuje`.

```sql
WITH zawartosc AS (
    SELECT o.posilek, d.czego, SUM(o.ile * d.ile) AS ile
    FROM obejmuje o
    JOIN dostarcza d ON d.co = o.co
    GROUP BY o.posilek, d.czego
),
posilki AS (
    SELECT DISTINCT posilek FROM obejmuje
)
SELECT p.posilek
FROM posilki p
WHERE EXISTS (
    SELECT 1
    FROM potrzebuje pt
    LEFT JOIN zawartosc z ON z.posilek = p.posilek AND z.czego = pt.czego
    WHERE COALESCE(z.ile, 0) < 0.2 * pt.ile
)
ORDER BY p.posilek;
```

**Wynik:** 11 wierszy.

| POSILEK | Niedobory (zawartość < próg) |
|---|---|
| Dublin | cukry (M, K, D), energia (M, K, D), tłuszcze (M, K, D) |
| Dzesika | tłuszcze: 4 < 13 / 15 / 18 (K, M, D) |
| Halina | cukry (M, D), energia (M), tłuszcze (M, K, D) |
| Jadzia | tłuszcze: 14 < 15 (M), 14 < 18 (D) |
| Janusz light | cukry: 81 < 83 (M), 81 < 90 (D) |
| Kazio | **tylko** białko dla dzieci: 16 < 18 |
| Leniwy Roman | cukry: 82 < 83 (M), 82 < 90 (D) |
| Post | cukry (M, K, D), energia (M, D), tłuszcze (M, K, D) |
| Radom | cukry (M, K, D), energia (M) |
| Roman | cukry (M, K, D), energia (M, K, D) |
| Wege | tłuszcze: 5 < 13 / 15 / 18 (K, M, D) |

(Druga kolumna dodana dla wyjaśnienia.) Warunek spełniają wszystkie posiłki **poza Andzelą, Januszem i Niceą**.

**Wyjaśnienie i wnioski:**
- **„Choć jeden” = `EXISTS` (albo `JOIN` + `DISTINCT`).** Wersja wzorcowa łączy `zawartosc` z `potrzebuje` po składniku, filtruje `zawartosc.ile < 0.2 * potrzebuje.ile` i robi `SELECT DISTINCT posilek`. Na tych danych daje te same 11 posiłków. `DISTINCT` jest konieczny, bo Dublin ma aż 9 niedoborów.
- **Granica `<`:** Jadzia ma 18 białka, czyli **dokładnie** 20% zapotrzebowania dziecka, i Roman 18 tłuszczy (też dokładnie 20%). Te wartości 20% **zapewniają**, więc nie są niedoborem. Wynik się nie zmienia, bo obaj mają inne niedobory, ale `<=` byłoby błędem.
- **Kazio pokazuje, po co jest „wśród choć jednej kategorii”.** Ma jeden niedobór i to tylko u dzieci. Zapytanie sprawdzające np. tylko `kto = 'M'` (albo średnie zapotrzebowanie) zgubiłoby go.
- **Uwaga do rozwiązania wzorcowego: brakujący wiersz w `dostarcza`.** Wersja wzorcowa porównuje tylko składniki, które **mają** wiersz w `zawartosc`. Jeśli żaden produkt posiłku nie ma wiersza dla danego składnika, posiłek „zawiera 0”, ale wiersza nie ma i niedobór jest niewidoczny. Test (w transakcji wycofanej `ROLLBACK`): po usunięciu wiersza `('muesli', 'tluszcze')` wersja wzorcowa **gubi Jadzię** (10 wierszy), a powyższa wersja ją zachowuje dzięki `LEFT JOIN` od strony `potrzebuje` i `COALESCE(z.ile, 0)`.
- **`LEFT JOIN zawartosc` od strony `potrzebuje`,** a nie odwrotnie: chcemy przejść po **wszystkich wymaganiach** i dla każdego sprawdzić zawartość (brak = 0).

**Wersja przez dopełnienie:** „nie zapewnia na choć jeden” to zaprzeczenie „zapewnia wszystkie”. Można więc wziąć wszystkie posiłki i odjąć (`MINUS`, w Postgresie `EXCEPT`) te, które nie mają żadnego niedoboru. Dało to te same 11 posiłków (dobre są tylko Andzela, Janusz i Nicea). Jednak „nie mają żadnego niedoboru” trzeba i tak zapisać przez `NOT EXISTS`, więc bezpośrednie `EXISTS` jest prostsze.

---

## Zadanie 7. Zbalansowanie posiłków dla dzieci

> Zbalansowanie posiłku mierzymy różnicą między minimalnym i maksymalnym udziałem w zapotrzebowaniu na różne składniki odżywcze. Posortuj posiłki według zbalansowania dla dzieci.

**Pomysł:** dwa poziomy agregacji. Najpierw dla każdego posiłku i składnika liczymy **udział procentowy** w zapotrzebowaniu dziecka (`100 * zawartość / zapotrzebowanie D`). Potem dla każdego posiłku liczymy `MAX(udział) − MIN(udział)`. Im mniejsza różnica, tym posiłek lepiej zbalansowany.

```sql
WITH zawartosc AS (
    SELECT o.posilek, d.czego, SUM(o.ile * d.ile) AS ile
    FROM obejmuje o
    JOIN dostarcza d ON d.co = o.co
    GROUP BY o.posilek, d.czego
),
udzial AS (
    SELECT z.posilek, z.czego, 100 * z.ile / p.ile AS proc
    FROM zawartosc z
    JOIN potrzebuje p ON p.czego = z.czego AND p.kto = 'D'
)
SELECT posilek,
       ROUND(MIN(proc), 2)             AS min_proc,
       ROUND(MAX(proc), 2)             AS max_proc,
       ROUND(MAX(proc) - MIN(proc), 2) AS niezbalansowanie
FROM udzial
GROUP BY posilek
ORDER BY MAX(proc) - MIN(proc), posilek;
```

**Wynik:** 14 wierszy, od najlepiej zbalansowanego.

| POSILEK | MIN_PROC | MAX_PROC | NIEZBALANSOWANIE |
|---|---:|---:|---:|
| Leniwy Roman | 18.22 | 31.11 | 12.89 |
| Jadzia | 15.56 | 30.22 | 14.67 |
| Roman | 8.89 | 24.44 | 15.56 |
| Kazio | 17.78 | 37.76 | 19.98 |
| Janusz light | 18.00 | 44.44 | 26.44 |
| Andzela | 26.67 | 54.61 | 27.95 |
| Radom | 9.56 | 37.78 | 28.22 |
| Halina | 6.67 | 35.56 | 28.89 |
| Wege | 5.56 | 35.56 | 30.00 |
| Dublin | 7.78 | 38.89 | 31.11 |
| Nicea | 24.44 | 58.89 | 34.44 |
| Janusz | 40.22 | 78.89 | 38.67 |
| Post | 4.44 | 51.11 | 46.67 |
| Dzesika | 4.44 | 61.11 | 56.67 |

Przykład: Leniwy Roman pokrywa 31,1% białka, 25,6% energii, 22,2% tłuszczy i 18,2% cukrów dziecka, więc różnica to 31,11 − 18,22 = **12,89**. Dzesika ma 61,1% białka, ale tylko 4,4% tłuszczy, więc jest najgorzej zbalansowana.

**Wyjaśnienie i wnioski:**
- **Porównujemy udziały procentowe, a nie surowe ilości.** Energia liczy się w setkach jednostek, a tłuszcze w pojedynczych, więc `MAX(ile) − MIN(ile)` po ilościach to w praktyce „energia minus tłuszcze”. **Typowy błąd:** taka wersja daje kolejność Dublin (370), Roman (390), Post (465), Halina (487), …, czyli Dublin i Post, które w poprawnej wersji są w dolnej połowie, trafiają na samą górę.
- **Agregacji nie da się zagnieździć w jednym kroku** (`MAX(SUM(...))` z `GROUP BY posilek` daje co innego niż chcemy). Stąd CTE `zawartosc` → `udzial` → grupowanie po posiłku.
- **Kierunek sortowania:** treść mówi tylko „według zbalansowania”. Mniejsza różnica = lepsze zbalansowanie, więc sortujemy rosnąco po różnicy (od najlepiej zbalansowanych). Warto to napisać w komentarzu. Wersja wzorcowa robi to samo i daje tę samą kolejność.
- **Warto wypisać miarę.** Wersja wzorcowa wypisuje tylko nazwy posiłków. To spełnia treść, ale bez wartości nie da się sprawdzić wyniku ani zauważyć remisów.
- **Wersja wzorcowa liczy udział podzapytaniem skorelowanym w `SELECT` z `GROUP BY`:** `(SELECT ile FROM potrzebuje WHERE kto = 'D' AND potrzebuje.czego = dostarcza.czego)`. Działa, bo `dostarcza.czego` jest kolumną grupującą. Złączenie z `potrzebuje` jest jednak czytelniejsze.
- **Przypadki brzegowe:** składnik bez zapotrzebowania dla dzieci po prostu odpada przy `JOIN` (nie da się policzyć udziału). Składnik bez wiersza w `zawartosc` (posiłek go „nie zawiera”) też odpada, choć powinien mieć udział 0%. Pełną odporność daje ten sam trik co w zadaniu 6: `posilki × potrzebuje(D) LEFT JOIN zawartosc` z `COALESCE(z.ile, 0)`.

**Wersja alternatywna: „pivot” + `GREATEST` / `LEAST`** (jeden wiersz na posiłek, składniki w kolumnach):
```sql
WITH proc AS (
    SELECT o.posilek,
           100 * SUM(CASE WHEN d.czego = 'energia'  THEN o.ile * d.ile ELSE 0 END)
               / MAX(CASE WHEN p.czego = 'energia'  THEN p.ile END) AS e,
           100 * SUM(CASE WHEN d.czego = 'bialko'   THEN o.ile * d.ile ELSE 0 END)
               / MAX(CASE WHEN p.czego = 'bialko'   THEN p.ile END) AS b,
           100 * SUM(CASE WHEN d.czego = 'tluszcze' THEN o.ile * d.ile ELSE 0 END)
               / MAX(CASE WHEN p.czego = 'tluszcze' THEN p.ile END) AS t,
           100 * SUM(CASE WHEN d.czego = 'cukry'    THEN o.ile * d.ile ELSE 0 END)
               / MAX(CASE WHEN p.czego = 'cukry'    THEN p.ile END) AS c
    FROM obejmuje o
    JOIN dostarcza  d ON d.co = o.co
    JOIN potrzebuje p ON p.czego = d.czego AND p.kto = 'D'
    GROUP BY o.posilek
)
SELECT posilek, ROUND(GREATEST(e, b, t, c) - LEAST(e, b, t, c), 2) AS niezbalansowanie
FROM proc
ORDER BY niezbalansowanie, posilek;
```
Wynik identyczny (od Leniwego Romana 12,89 do Dzesiki 56,67). Wada: **nazwy składników są wpisane na sztywno**, więc nowy składnik w danych zostanie pominięty. Wersja z grupowaniem działa dla dowolnej liczby składników, czego wymagają zasady kolokwium.

---

## Najważniejsze wnioski z kolokwium

1. **Zbuduj raz pomocniczy zbiór `zawartosc(posilek, czego, ile)`** jako CTE. Zadania 5, 6 i 7 to potem krótkie zapytania na nim.
2. **„Ilość w posiłku” to `SUM(porcje * zawartość_porcji)`.** Mnożenie wewnątrz `SUM`, nie iloczyn dwóch sum.
3. **Warunek na tabelę dołączaną przez `LEFT JOIN` piszemy w `ON`, nie w `WHERE`.** Inaczej złączenie zewnętrzne staje się wewnętrzne (zadanie 2, błąd we wzorcu).
4. **Brak wiersza to często „0”, a nie „nic”.** Bez kluczy obcych i `NOT NULL` dane mogą być niepełne. `LEFT JOIN` od strony tego, co musi być w wyniku, + `COALESCE(…, 0)` (zadania 2, 6).
5. **Pary różnych obiektów: self-join z `a.x < b.x`.** Usuwa pary „sam ze sobą” i powtórzenia w odwrotnej kolejności (zadanie 3).
6. **Argmin/argmax w grupie: `MIN`/`MAX` + złączenie zwrotne albo `RANK() OVER (PARTITION BY …)`.** Pilnuj, żeby **każde** złączenie zwrotne wiązało też klucz grupy; literówka we wzorcu (zadanie 5) przechodzi na tych danych tylko przypadkiem.
7. **Remisy przy ekstremach są realne** (Dzesika i Post po 4 tłuszczy). `RANK` je zachowuje, `ROW_NUMBER` i `KEEP (DENSE_RANK FIRST)` wybierają jeden wiersz.
8. **„Choć jeden … choć jednej” to jedno `EXISTS`** (albo `JOIN` + `DISTINCT`). „Wszystkie” to `NOT EXISTS (… NOT …)`.
9. **Granice nierówności sprawdzaj na danych:** Jadzia i Roman mają dokładnie 20% (18 z 90). „Nie zapewnia 20%” to `<`.
10. **Porównuj wielkości w tych samych jednostkach.** Zbalansowanie liczymy z udziałów procentowych, nie z surowych ilości (energia zdominowałaby wynik).
11. **Agregacja dwupoziomowa = dwa kroki** (CTE lub podzapytanie w `FROM`), a nie zagnieżdżone funkcje agregujące.
12. **Mnóż przez 100 przed dzieleniem** i pamiętaj, że NULL-e przy `ORDER BY … DESC` są w Oracle domyślnie na początku.
13. **Zapytanie ma działać dla dowolnych danych zgodnych ze schematem.** Pełne dane z pliku ukrywają większość błędów; warto sprawdzić zapytanie na zmodyfikowanych danych w transakcji zakończonej `ROLLBACK`.
