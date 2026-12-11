---
title: "2017/18: Fokarium"
parent: Kolokwia
nav_order: 6
---

# SQL (Oracle): kolokwium „Fokarium” (2017/18), rozwiązania i wnioski

Rozwiązania 6 zadań z kolokwium o fokarium (zwierzęta, sponsorzy, datki), z wynikami, wyjaśnieniem i pułapkami. Na końcu jest też zadanie 7, które nie występuje w treści kolokwium, ale jest w pliku z rozwiązaniami prowadzącego. Wyniki zostały sprawdzone przez wykonanie zapytań na podanych danych (w PostgreSQL, na odpowiedniku skryptu `fokarium.sql`). W notatce zapytania są w składni Oracle.

Kolokwium sprawdza głównie materiał z lekcji o złączeniach, podzapytaniach i grupowaniu:

| Zadanie | Główna technika |
|---|---|
| 1 | prosta agregacja `SUM` |
| 2 | podzapytanie skorelowane z `NVL(SUM(…), 0)` albo `LEFT JOIN` + `GROUP BY` + `HAVING` |
| 3 | agregacja dwupoziomowa (suma na zwierzę, potem `AVG` na gatunek), `LEFT JOIN` |
| 4 | maksimum sum: CTE + podzapytanie z `MAX`, `RANK`, `>= ALL` |
| 5 | podzapytanie skorelowane „suma pozostałych” albo `SUM … OVER (PARTITION BY)` |
| 6 | antyzłączenie (`NOT EXISTS` / `LEFT JOIN … IS NULL`) + `GROUP BY` |
| 7 (dodatkowe) | równość zbiorów przez dwa `NOT EXISTS (… MINUS …)` |

---

## 0. Dane i ich pułapki

### Schemat

- `zwierze(imie PK, gatunek, koszt)`: `koszt` to miesięczny koszt utrzymania,
- `sponsor(id PK, ulubiony)`: `ulubiony` to ulubiony gatunek (bez klucza obcego, to zwykły napis),
- `datek(kto → sponsor, komu → zwierze, ile)`, **klucz główny `(kto, komu)`**: jeden sponsor ma co najwyżej jeden kontrakt na dane zwierzę.

Czego brakuje w definicji:
- `gatunek`, `koszt`, `ulubiony` i `ile` **mogą być NULL** (brak `NOT NULL`),
- nie ma `CHECK`, więc `koszt` i `ile` mogą być zerowe albo nawet ujemne,
- nie ma tabeli gatunków. Gatunek „istnieje” tylko wtedy, gdy ma go jakieś zwierzę.

> `set lin 160` w skrypcie to polecenie **SQL*Plus** (szerokość wydruku), a nie SQL.

### Zwierzęta i wpłaty na nie

| IMIE | GATUNEK | KOSZT | KONTRAKTY | WPŁATY | Pokryte? |
|---|---|---:|---:|---:|---|
| Masza | foka | 10 | 1 (Bolek 10) | 10 | ✔ (równo) |
| Sasza | foka | 15 | 1 (Bolek 15) | 15 | ✔ (równo) |
| Gerald | mors | 20 | **0** | **0** | ✘ |
| Gudrun | mors | 25 | 2 (Jacek 10, Agatka 10) | 20 | ✘ |
| Dolores | uchatka | 20 | 1 (Agatka 20) | 20 | ✔ (równo) |
| Pepe | uchatka | 25 | 2 (Jacek 25, Agatka 20) | **45** | ✔ (z nadwyżką) |

### Sponsorzy

| ID | ULUBIONY | KONTRAKTY | SUMA WPŁAT |
|---|---|---:|---:|
| Agatka | uchatka | 3 | **50** |
| Jacek | mors | 2 | 35 |
| Bolek | foka | 2 | 25 |
| Lolek | foka | **0** | 0 |
| Rumcajs | mors | **0** | 0 |

### Na co uważać

- **Gerald nie ma żadnego datku.** Każde zwykłe złączenie `zwierze JOIN datek` go zgubi. To kluczowe w zadaniach 2, 3 i 6.
- **Lolek i Rumcajs nic nie wpłacają.** Złączenie `sponsor JOIN datek` ich gubi (ważne w zadaniu 4 przy pustej tabeli `datek` i w zadaniu 7).
- **Suma pustego zbioru to NULL, a nie 0.** `SUM(ile)` dla zwierzęcia bez datków daje NULL, a porównanie z NULL daje UNKNOWN. Stąd wszędzie `NVL(SUM(ile), 0)`.
- **Granice nierówności:** aż trzy zwierzęta (Masza, Sasza, Dolores) mają wpłaty **dokładnie równe** kosztowi, a w zadaniu 5 Pepe po zerwaniu kontraktu Agatki ma **dokładnie** 25 = koszt. „Pokryty” znaczy `>=`, więc `>` zamiast `>=` (lub odwrotnie) zmienia wyniki zadań 2 i 5.
- **Pepe ma dwa kontrakty**, Gudrun też. Złączenie `zwierze – datek` daje kilka wierszy na zwierzę, więc liczby „na zwierzę” trzeba najpierw zsumować (zadanie 3).

---

## Zadanie 1. Łączny miesięczny koszt utrzymania

> Jaki jest łączny miesięczny koszt utrzymania wszystkich mieszkańców fokarium?

**Pomysł:** zwykła suma po całej tabeli, bez grupowania.

```sql
SELECT SUM(koszt) AS laczny_koszt
FROM zwierze;
```

**Wynik:**

| LACZNY_KOSZT |
|---:|
| 115 |

(25 + 20 + 25 + 20 + 10 + 15. Po gatunkach: foka 25, mors 45, uchatka 45.)

**Wyjaśnienie i wnioski:**
- `SUM` **pomija NULL-e**. Zwierzę z nieznanym kosztem po prostu się nie liczy. To rozsądne, ale warto o tym wiedzieć.
- Dla **pustej tabeli** wynik to NULL, a nie 0. Jeśli ma być 0: `NVL(SUM(koszt), 0)`.
- Zapytanie z funkcją agregującą i bez `GROUP BY` **zawsze** zwraca dokładnie jeden wiersz (także dla pustej tabeli).

---

## Zadanie 2. Zwierzęta, których koszt nie jest pokryty

> Wypisz zwierzęta, których koszt utrzymania nie jest pokryty przez datki na nie.

**Pomysł:** dla każdego zwierzęcia porównujemy koszt z sumą datków na nie. Brak datków to suma **0**, a nie NULL.

```sql
SELECT z.*
FROM zwierze z
WHERE z.koszt > (SELECT NVL(SUM(d.ile), 0)
                 FROM datek d
                 WHERE d.komu = z.imie);
```

**Wynik:**

| IMIE | GATUNEK | KOSZT | (wpłaty) |
|---|---|---:|---:|
| Gudrun | mors | 25 | 20 |
| Gerald | mors | 20 | 0 |

(Kolumna wpłat dodana dla wyjaśnienia.)

**Wersja przez złączenie zewnętrzne i grupowanie:**
```sql
SELECT z.imie, z.koszt, NVL(SUM(d.ile), 0) AS wplaty
FROM zwierze z
LEFT JOIN datek d ON d.komu = z.imie
GROUP BY z.imie, z.koszt
HAVING NVL(SUM(d.ile), 0) < z.koszt;
```
Wynik ten sam: Gerald (0 < 20) i Gudrun (20 < 25).

**Wyjaśnienie i wnioski:**
- **Najważniejsza pułapka: Gerald bez datków.** Oba typowe błędy gubią właśnie jego i zwracają **tylko Gudrun**:
  ```sql
  -- ŹLE 1: brak NVL. Dla Geralda podzapytanie zwraca NULL, a 20 > NULL to UNKNOWN
  SELECT imie FROM zwierze WHERE koszt > (SELECT SUM(ile) FROM datek WHERE komu = imie);

  -- ŹLE 2: zwykły JOIN. Gerald nie ma par w datek, więc w ogóle nie trafia do grupowania
  SELECT z.imie FROM zwierze z JOIN datek d ON d.komu = z.imie
  GROUP BY z.imie, z.koszt HAVING SUM(d.ile) < z.koszt;
  ```
  A przecież zwierzę bez żadnego datku to **najbardziej** niepokryte zwierzę.
- **`NVL` musi obejmować `SUM`, a nie `ile`.** `SUM(NVL(d.ile, 0))` w podzapytaniu nadal zwraca NULL, gdy datków nie ma wcale (suma pustego zbioru).
- **Granica:** „nie jest pokryty” to `koszt > wpłaty`. Masza, Sasza i Dolores mają wpłaty **równe** kosztowi, czyli są pokryte. Warunek `koszt >= wpłaty` dodałby całą trójkę.
- **`z.koszt` w `GROUP BY`** (wersja 2): kolumna użyta w `HAVING` poza agregatem musi być w `GROUP BY`. `imie` jest kluczem, więc dodanie `koszt` nie zmienia grup.
- Zwierzę z `koszt` = NULL nie trafi do wyniku (porównanie z NULL). To dopuszczalne: nie wiadomo, czy jest pokryte.

---

## Zadanie 3. Średnia łączna kwota wpłat na przedstawiciela gatunku

> Dla każdego gatunku wypisz średnią łączną kwotę wpłat na przedstawiciela; posortuj malejąco wg tej średniej.

**Pomysł:** agregacja **na dwóch poziomach**. Najpierw łączna kwota wpłat na **każde zwierzę** (0, jeśli nic nie dostaje), potem średnia tych kwot w **gatunku**.

```sql
SELECT gatunek, AVG(suma) AS srednia
FROM (
    SELECT z.imie, z.gatunek, NVL(SUM(d.ile), 0) AS suma
    FROM zwierze z
    LEFT JOIN datek d ON d.komu = z.imie
    GROUP BY z.imie, z.gatunek
)
GROUP BY gatunek
ORDER BY srednia DESC;
```

**Wynik:**

| GATUNEK | SREDNIA |
|---|---:|
| uchatka | 32,5 |
| foka | 12,5 |
| mors | 10 |

Uchatki: (45 + 20) / 2. Foki: (10 + 15) / 2. Morsy: (20 + **0**) / 2.

**Wyjaśnienie i wnioski:**
- **„Na przedstawiciela” to dzielenie przez liczbę zwierząt, a nie przez liczbę datków.** Trzy typowe błędy:

  | Zapytanie | uchatka | foka | mors | Co psuje |
  |---|---:|---:|---:|---|
  | poprawne | 32,5 | 12,5 | 10 | – |
  | `JOIN` zamiast `LEFT JOIN` | 32,5 | 12,5 | **20** | Gerald znika, morsy mają średnią z jednego zwierzęcia |
  | `AVG(ile)` na `zwierze LEFT JOIN datek` | **21,67** | 12,5 | 10 | średnia **kontraktów**, a nie zwierząt: (25+20+20)/3 |

  Uwaga: trzeci błąd dla morsów **przypadkiem** daje dobre 10 (dwa datki po 10, NULL Geralda `AVG` pomija), a dla fok też (po jednym datku na zwierzę). Myli się tylko na uchatkach. To dobry przykład, że „wynik wygląda sensownie” nie znaczy, że zapytanie jest poprawne.
- **`NVL(SUM(d.ile), 0)` w podzapytaniu jest konieczne.** Bez niego Gerald miałby NULL, a `AVG` pominąłby go i morsy dostałyby 20.
- **Dzielenie:** w Oracle `NUMBER / NUMBER` daje 32,5. W bazach z dzieleniem całkowitym (np. PostgreSQL na kolumnach `INTEGER`) ręczne `SUM(...) / COUNT(...)` dałoby 32. `AVG` nie ma tego problemu.
- **Uwaga do rozwiązania wzorcowego.** Prowadzący liczy `SUM(ile) / COUNT(DISTINCT imie)` na `zwierze LEFT JOIN datek`. Mianownik jest dobry (liczba różnych zwierząt, łącznie z Geraldem), a licznik pomija NULL-e, więc na tych danych wynik jest poprawny. Ale **gatunek, na który nikt nic nie wpłaca, dostaje NULL zamiast 0**. Sprawdzone po dodaniu delfina Nemo bez datków: wzorcowe zwraca `delfin | NULL` i to **na pierwszym miejscu**, bo w Oracle przy `ORDER BY … DESC` NULL-e są domyślnie na początku. Poprawka: `NVL(SUM(ile), 0) / COUNT(DISTINCT imie)` albo `ORDER BY srednia DESC NULLS LAST`. Nasza wersja daje `delfin | 0` na końcu.
- Zwierzęta z `gatunek` = NULL tworzą jedną wspólną grupę „NULL”. Tak działa `GROUP BY`.

---

## Zadanie 4. Sponsorzy, którzy wpłacają najwięcej

> Wypisz sponsorów, którzy miesięcznie wpłacają najwięcej.

**Pomysł:** liczymy sumę wpłat każdego sponsora, a potem wybieramy tych, których suma równa się **maksimum** tych sum. „Sponsorów” w liczbie mnogiej: przy remisie trzeba wypisać wszystkich.

```sql
WITH ranking AS (
    SELECT s.id, NVL(SUM(d.ile), 0) AS suma
    FROM sponsor s
    LEFT JOIN datek d ON d.kto = s.id
    GROUP BY s.id
)
SELECT id, suma
FROM ranking
WHERE suma = (SELECT MAX(suma) FROM ranking);
```

**Wynik:**

| ID | SUMA |
|---|---:|
| Agatka | 50 |

(Agatka 20 + 10 + 20 = 50, Jacek 35, Bolek 25, Lolek i Rumcajs 0.)

**Wersje alternatywne (ten sam wynik):**
```sql
-- funkcja rankingowa: RANK, a nie ROW_NUMBER, żeby nie zgubić remisów
SELECT id, suma
FROM (
    SELECT kto AS id, SUM(ile) AS suma,
           RANK() OVER (ORDER BY SUM(ile) DESC) AS r
    FROM datek
    GROUP BY kto
)
WHERE r = 1;

-- >= ALL
SELECT kto, SUM(ile)
FROM datek
GROUP BY kto
HAVING SUM(ile) >= ALL (SELECT SUM(ile) FROM datek GROUP BY kto);

-- tylko Oracle: zagnieżdżone agregaty MAX(SUM(...))
SELECT kto
FROM datek
GROUP BY kto
HAVING SUM(ile) = (SELECT MAX(SUM(ile)) FROM datek GROUP BY kto);
```

**Wyjaśnienie i wnioski:**
- **Remisy.** `ORDER BY suma DESC FETCH FIRST 1 ROW ONLY` (albo `ROWNUM = 1`) zwraca jednego sponsora nawet wtedy, gdy kilku ma tę samą maksymalną sumę. To błąd. To samo dotyczy `ROW_NUMBER`. Bezpieczne są: porównanie z `MAX`, `RANK`/`DENSE_RANK` = 1, `>= ALL`.
- **Nie da się napisać `SELECT kto, MAX(SUM(ile)) … GROUP BY kto`.** Zagnieżdżony agregat w Oracle zwija wszystkie grupy do jednego wiersza, więc nie może stać obok `kto`. Dlatego maksimum liczymy w osobnym podzapytaniu.
- **`LEFT JOIN` od `sponsor`** nie zmienia wyniku na tych danych, ale ma znaczenie, gdy tabela `datek` jest pusta: wtedy wersja wzorcowa wypisuje wszystkich sponsorów z sumą 0 (każdy „wpłaca najwięcej”), a wersje po samym `datek` zwracają pusty wynik. Obie interpretacje da się obronić; warto ją napisać w komentarzu.
- **Pułapka z `>= ALL` i NULL-ami:** gdyby jakiś sponsor miał wszystkie `ile` = NULL, jego `SUM` byłby NULL, a `x >= ALL (…, NULL)` nigdy nie jest TRUE. Wynik byłby pusty. Wersja z `MAX` jest odporna (MAX pomija NULL-e).
- Rozwiązanie wzorcowe (CTE + `MAX`) jest poprawne.

---

## Zadanie 5. Kontrakty, które można rozwiązać

> Wypisz wszystkie kontrakty, które można by rozwiązać przy zachowaniu pokrycia kosztów danego zwierzaka.

**Pomysł:** kontrakt `(kto, komu)` można zerwać, jeśli **pozostałe** datki na to samo zwierzę nadal pokrywają jego koszt: `suma pozostałych >= koszt`. Każdy kontrakt rozpatrujemy osobno (pytanie nie dotyczy zrywania kilku naraz).

```sql
SELECT d.*
FROM datek d
JOIN zwierze z ON z.imie = d.komu
WHERE (SELECT NVL(SUM(i.ile), 0)
       FROM datek i
       WHERE i.komu = d.komu
         AND i.kto <> d.kto) >= z.koszt;
```

**Wynik:**

| KTO | KOMU | ILE |
|---|---|---:|
| Agatka | Pepe | 20 |

**Analiza wszystkich kontraktów:**

| KTO | KOMU | ILE | KOSZT | Pozostałe po zerwaniu | Można? |
|---|---|---:|---:|---:|---|
| Agatka | Dolores | 20 | 20 | 0 | ✘ |
| Agatka | Gudrun | 10 | 25 | 10 | ✘ |
| Jacek | Gudrun | 10 | 25 | 10 | ✘ |
| Bolek | Masza | 10 | 10 | 0 | ✘ |
| **Agatka** | **Pepe** | 20 | 25 | **25** | **✔** (równo) |
| Jacek | Pepe | 25 | 25 | 20 | ✘ |
| Bolek | Sasza | 15 | 15 | 0 | ✘ |

**Wersja z funkcją okienkową** (suma wszystkich datków na zwierzę minus bieżący):
```sql
SELECT kto, komu, ile
FROM (
    SELECT d.kto, d.komu, d.ile, z.koszt,
           SUM(d.ile) OVER (PARTITION BY d.komu) AS wszystkie
    FROM datek d
    JOIN zwierze z ON z.imie = d.komu
)
WHERE wszystkie - ile >= koszt;
```
Wynik ten sam: tylko (Agatka, Pepe, 20).

**Wyjaśnienie i wnioski:**
- **Granica decyduje o wyniku.** Po zerwaniu kontraktu Agatki Pepe ma **dokładnie** 25 = koszt. „Zachowanie pokrycia” to `>=`. Przy `>` wynik byłby **pusty**.
- **Trzeba wykluczyć bieżący kontrakt** (`i.kto <> d.kto`). Bez tego porównujemy koszt z sumą **wszystkich** datków, czyli pytamy „czy zwierzę jest pokryte”, a nie „czy po zerwaniu nadal będzie”. Wynik miałby wtedy 5 kontraktów: oba na Pepe oraz te na Dolores, Maszę i Saszę.
- **Klucz `(kto, komu)` pozwala identyfikować kontrakt parą.** Dzięki niemu `i.kto <> d.kto` przy tym samym `komu` oznacza dokładnie „inne kontrakty na to samo zwierzę”.
- **Uwaga do rozwiązania wzorcowego.** Prowadzący porównuje koszt z `SUM(ile)` pozostałych **bez `NVL`**. Gdy zwierzę ma tylko jeden kontrakt, suma pozostałych to NULL i warunek daje UNKNOWN. Na tych danych to nie szkodzi (koszty są dodatnie), ale dla zwierzęcia o koszcie 0 z jednym datkiem jest źle: kontrakt można zerwać (0 >= 0), a wzorcowe go nie wypisze. Sprawdzone na dodanym zwierzęciu Zero (koszt 0, jeden datek 5 od Lolka): nasza wersja zwraca (Lolek, Zero), wzorcowa nie.
- `datek` występuje w zapytaniu dwa razy, więc **aliasy są obowiązkowe** (`d` zewnętrzny, `i` wewnętrzny). W rozwiązaniu wzorcowym zewnętrzna tabela jest bez aliasu (`datek.kto`), co działa, ale łatwo się pomylić.

---

## Zadanie 6. Sponsorzy, których ulubiony gatunek ma „zapomniane” zwierzęta

> Dla każdego sponsora, dla którego istnieje zwierzę jego ulubionego gatunku nie otrzymujące żadnego datku, wypisz liczbę takich zwierząt.

**Pomysł:** łączymy sponsora ze zwierzętami jego ulubionego gatunku, zostawiamy tylko zwierzęta **bez żadnego datku** (antyzłączenie) i liczymy w grupach sponsorów. Sponsor bez takich zwierząt sam znika, bo nie ma żadnego wiersza.

```sql
SELECT s.id, COUNT(*) AS liczba
FROM sponsor s
JOIN zwierze z ON z.gatunek = s.ulubiony
WHERE NOT EXISTS (SELECT 1 FROM datek d WHERE d.komu = z.imie)
GROUP BY s.id;
```

**Wynik:**

| ID | LICZBA |
|---|---:|
| Jacek | 1 |
| Rumcajs | 1 |

Jedynym zwierzęciem bez datku jest **Gerald** (mors). Morsy lubią Jacek i Rumcajs.

**Wersje alternatywne (ten sam wynik):**
```sql
-- antyzłączenie przez NOT IN; bezpieczne, bo datek.komu należy do klucza głównego (NOT NULL)
SELECT s.id, COUNT(*)
FROM sponsor s
JOIN zwierze z ON z.gatunek = s.ulubiony
WHERE z.imie NOT IN (SELECT komu FROM datek)
GROUP BY s.id;

-- antyzłączenie przez LEFT JOIN … IS NULL (jak u prowadzącego)
WITH opuszczone AS (
    SELECT z.imie, z.gatunek
    FROM zwierze z
    LEFT JOIN datek d ON d.komu = z.imie
    WHERE d.komu IS NULL
)
SELECT s.id, COUNT(o.imie)
FROM sponsor s
LEFT JOIN opuszczone o ON o.gatunek = s.ulubiony
GROUP BY s.id
HAVING COUNT(o.imie) > 0;
```

**Wyjaśnienie i wnioski:**
- **„Nie otrzymuje żadnego datku” to brak wiersza w `datek`**, a nie np. „datek innego sponsora”. Częsty błąd to warunek zależny od sponsora:
  ```sql
  -- ŹLE: "zwierzęta ulubionego gatunku, których TEN sponsor nie wspiera"
  SELECT s.id, COUNT(*)
  FROM sponsor s
  JOIN zwierze z ON z.gatunek = s.ulubiony
  LEFT JOIN datek d ON d.komu = z.imie
  WHERE d.kto <> s.id OR d.kto IS NULL
  GROUP BY s.id;
  ```
  Daje Agatka 1, Jacek 2, Lolek 2, Rumcajs 3: liczy **wiersze datków innych osób** (a więc zwierzęta wielokrotnie) i zwierzęta, które datki dostają, tylko nie od tego sponsora.
- **W wersji prowadzącego `COUNT(o.imie)`, a nie `COUNT(*)`, jest kluczowe.** Po `LEFT JOIN` sponsor bez zapomnianych zwierząt ma jeden wiersz z NULL-ami. `COUNT(*)` liczy go jako 1, więc `HAVING COUNT(*) > 0` przepuszcza **wszystkich 5 sponsorów**, każdego z liczbą 1. `COUNT(kolumna)` pomija NULL-e i daje 0.
- **W wersji z `LEFT JOIN … IS NULL` warunek `IS NULL` musi być w `WHERE`, a nie w `ON`.** Przeniesiony do `ON` nie filtruje niczego, bo `LEFT JOIN` i tak zachowuje każde zwierzę.
- **`NOT IN` jest tu bezpieczne, ale tylko dzięki kluczowi.** Gdyby `komu` mogło być NULL, jeden taki wiersz sprawiłby, że `NOT IN` nigdy nie jest TRUE, i wynik byłby pusty.
- **Interpretacja datku 0:** kontrakt z `ile = 0` (albo NULL) to formalnie „datek”, więc takie zwierzę nie jest „bez datku”. Kto uważa inaczej, może dopisać do podzapytania `AND d.ile > 0`. Na tych danych wynik się nie zmienia.
- Sponsor z `ulubiony` = NULL nigdy się nie połączy (`=` z NULL), więc nie trafi do wyniku. To poprawne.
- Rozwiązanie wzorcowe jest poprawne.

---

## Zadanie 7 (dodatkowe, tylko w rozwiązaniach prowadzącego). Pary sponsorów tych samych gatunków

> Wypisz pary osób (posortowane wg id), które sponsorują zwierzęta dokładnie tych samych gatunków.

Tego zadania **nie ma w treści kolokwium**, ale jest w pliku `klasowka1-2017-rozw.sql`.

**Pomysł:** dla każdego sponsora wyznaczamy zbiór sponsorowanych gatunków. Dwa zbiory są równe, gdy **A \ B = ∅ i B \ A = ∅**. W SQL: dwa `NOT EXISTS (… MINUS …)`, po jednym w każdą stronę.

```sql
WITH spon_gat AS (
    SELECT DISTINCT d.kto AS id, z.gatunek
    FROM datek d
    JOIN zwierze z ON z.imie = d.komu
)
SELECT s1.id AS id1, s2.id AS id2
FROM sponsor s1
JOIN sponsor s2 ON s1.id < s2.id
WHERE NOT EXISTS (SELECT gatunek FROM spon_gat WHERE id = s1.id
                  MINUS
                  SELECT gatunek FROM spon_gat WHERE id = s2.id)
  AND NOT EXISTS (SELECT gatunek FROM spon_gat WHERE id = s2.id
                  MINUS
                  SELECT gatunek FROM spon_gat WHERE id = s1.id)
ORDER BY id1, id2;
```

**Wynik:**

| ID1 | ID2 |
|---|---|
| Agatka | Jacek |
| Lolek | Rumcajs |

Agatka i Jacek sponsorują {mors, uchatka}. Lolek i Rumcajs nie sponsorują niczego, czyli mają ten sam (pusty) zbiór. Bolek ma {foka} i nie ma pary.

**Wyjaśnienie i wnioski:**
- **Uwaga do rozwiązania wzorcowego: oba `NOT EXISTS` są identyczne** (oba sprawdzają `s1 MINUS s2`). Zapytanie sprawdza więc tylko **zawieranie** zbioru `s1` w zbiorze `s2`, a nie równość. Na danych z kolokwium wynik przypadkiem się zgadza. Kontrprzykład (sprawdzony): Lolek dostaje kontrakty na Maszę (foka) i Geralda (mors). Wtedy {foka} ⊂ {foka, mors} i wzorcowe zwraca błędną parę **(Bolek, Lolek)**; poprawione zwraca tylko (Agatka, Jacek). Drugi warunek powinien mieć odwrócone strony `MINUS`.
- **`s1.id < s2.id`** daje każdą parę raz i bez par (X, X). `<>` dałoby każdą parę dwa razy.
- **Sponsorzy bez kontraktów.** W wersji wzorcowej `spon_gat` jest budowany przez `LEFT JOIN`, więc taki sponsor ma wiersz z gatunkiem NULL. Działa to, bo `MINUS` traktuje NULL-e jako równe (inaczej niż `=`). W naszej wersji sponsor bez kontraktów po prostu ma pusty zbiór. Obie wersje łączą Lolka z Rumcajsem. Kto uważa, że „nie sponsoruje nic” nie jest „sponsorowaniem tych samych gatunków”, dopisuje `AND EXISTS (SELECT 1 FROM datek WHERE kto = s1.id)`.
- **`MINUS` to składnia Oracle.** W standardzie SQL (i PostgreSQL) to `EXCEPT`.
- **Alternatywa przez porównanie napisów:** `LISTAGG(DISTINCT gatunek, ',') WITHIN GROUP (ORDER BY gatunek)` per sponsor i porównanie napisów. Działa (sprawdzone odpowiednikiem w PostgreSQL), ale trzeba posortować gatunki, usunąć powtórzenia (`DISTINCT` w `LISTAGG` jest od Oracle 19c) i osobno obsłużyć dwa NULL-e (puste zbiory), bo `NULL = NULL` to UNKNOWN.

---

## Najważniejsze wnioski z kolokwium

1. **Sprawdź dane przed pisaniem zapytań.** Gerald bez żadnego datku zmienia wyniki zadań 2, 3 i 6, a Lolek i Rumcajs bez kontraktów mają znaczenie w zadaniach 4 i 7.
2. **Suma pustego zbioru to NULL.** Gdy „brak” ma znaczyć 0, pisz `NVL(SUM(…), 0)`, a nie `SUM(NVL(…, 0))`. Porównanie z NULL po cichu usuwa wiersz (zadania 2 i 5).
3. **`LEFT JOIN` od tabeli, której każdy wiersz ma być w wyniku** (zwierzęta, sponsorzy). Zwykły `JOIN` gubi wiersze bez par.
4. **Najpierw agreguj na właściwym poziomie, potem dalej.** „Średnia na przedstawiciela” to `AVG` sum na zwierzę, a nie `AVG(ile)` po kontraktach (zadanie 3: 21,67 zamiast 32,5 dla uchatek).
5. **„Ci, którzy mają najwięcej” to porównanie z `MAX`, `RANK` albo `>= ALL`.** `ROWNUM = 1`, `FETCH FIRST` i `ROW_NUMBER` gubią remisy.
6. **Granice nierówności:** pokrycie to `>=`. Trzy zwierzęta mają wpłaty dokładnie równe kosztowi, a jedyny wynik zadania 5 (Pepe: 25 = 25) zniknąłby przy `>`.
7. **„Bez bieżącego wiersza” zapisuj jawnie:** podzapytanie z `i.kto <> d.kto` albo `SUM(…) OVER (PARTITION BY …) - ile`.
8. **Antyzłączenie** (`NOT EXISTS`, `LEFT JOIN … WHERE … IS NULL`, `NOT IN`) odpowiada na pytanie „nie ma żadnego”. `NOT IN` jest bezpieczne tylko wtedy, gdy podzapytanie nie zwraca NULL-i.
9. **Po `LEFT JOIN` licz `COUNT(kolumna)`, a nie `COUNT(*)`.** `COUNT(*)` liczy wiersz z NULL-ami jako 1.
10. **Równość zbiorów to dwa `NOT EXISTS (A MINUS B)` w obie strony.** Jeden kierunek sprawdza tylko zawieranie, co jest błędem w zadaniu 7 rozwiązania wzorcowego.
11. **NULL na końcu sortowania:** w Oracle `ORDER BY … DESC` stawia NULL-e **na początku**. Gatunek bez wpłat w rozwiązaniu wzorcowym zadania 3 wskoczyłby na pierwsze miejsce. Lepiej, żeby takich NULL-i nie było (`NVL`), albo `NULLS LAST`.
12. **Rozwiązania wzorcowe też mają luki:** NULL zamiast 0 w zadaniu 3, brak `NVL` w zadaniu 5 (zwierzę o koszcie 0) i powtórzony warunek w zadaniu 7. Na kolokwium warto opisać przypadki brzegowe w komentarzu.
