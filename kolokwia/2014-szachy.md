---
title: "2014/15: Szachy"
parent: Kolokwia
nav_order: 10
---

# SQL (Oracle): kolokwium „Szachy” (2014/15), rozwiązania i wnioski

Rozwiązania 8 zadań z kolokwium o graczach i partiach szachowych, z wynikami, wyjaśnieniem i pułapkami.

> **Ważne: oryginalne dane nie są dostępne.** Pliki `szachy-oracle.sql` i `szachy-sqlite.sql` nie dały się pobrać. Schemat odtworzono z treści zadań i z rozwiązań prowadzącego, a **wszystkie wyniki w tej notatce dotyczą własnych, małych danych testowych** (25 graczy, 35 partii, pełna lista w sekcji 0). Dane są celowo ułożone tak, żeby **pokazać przypadki brzegowe**: imienników, remisy w rankingu na granicy „pierwszej dwudziestki”, miesiące bez partii, partie z 2013 i 2015 roku. Zapytania sprawdzono przez wykonanie (w PostgreSQL, z równoważną składnią), a w notatce podano wersje Oracle.

Kolokwium sprawdza głównie złączenia, grupowanie i podzapytania:

| Zadanie | Główna technika |
|---|---|
| 1 | `LEFT JOIN` z warunkiem `OR` w `ON`, `COUNT(kolumna)` zamiast `COUNT(*)` |
| 2 | średnia z wygranych, sortowanie z `NULL`-ami (gracze bez wygranych) |
| 3 | „zwycięzca / pokonany” przez `CASE`, `AVG` w `HAVING`, grupowanie po kluczu |
| 4 | `NOT EXISTS` (anti-join) albo `GROUP BY kraj HAVING COUNT(*) = 1` |
| 5 | liczenie warunkowe z zerami: podzapytanie skorelowane albo `LEFT JOIN` |
| 6 | „top N z remisami”: `RANK`, `FETCH FIRST … WITH TIES`, pułapka `ROWNUM` |
| 7 | złączenie gra–gracz–gracz, filtr daty, `HAVING COUNT(*) >= 2` |
| 8 (*) | generowanie 12 miesięcy, maksimum w grupie z remisami, `LEFT JOIN` dla pustych miesięcy |

---

## 0. Dane i ich pułapki

### Schemat (odtworzony)

- `gracz(id PK, imie, nazwisko, ranking, kraj, dataur)`
- `gra(id PK, gracz1id → gracz, gracz2id → gracz, wynik, czas, data)`
- `wynik`: **`NULL` = remis**, `1` = wygrał gracz 1, `2` = wygrał gracz 2.
- **Większy ranking = lepszy gracz.** Tak przyjmuje prowadzący w zadaniach 3 i 5 („lepszy” to `wygrany.ranking < przegrany.ranking`), i tak jest w szachach (Elo).

Wersja Oracle testowego schematu:

```sql
CREATE TABLE gracz (
  id       NUMBER PRIMARY KEY,
  imie     VARCHAR2(30),
  nazwisko VARCHAR2(30),
  ranking  NUMBER,
  kraj     VARCHAR2(3),
  dataur   DATE
);
CREATE TABLE gra (
  id       NUMBER PRIMARY KEY,
  gracz1id NUMBER REFERENCES gracz,
  gracz2id NUMBER REFERENCES gracz,
  wynik    NUMBER(1) CHECK (wynik IN (1, 2)),   -- NULL = remis
  czas     NUMBER,                              -- czas partii (minuty)
  data     DATE
);
```

### Gracze (dane testowe)

| ID | IMIE NAZWISKO | RANKING | KRAJ | DATAUR | Uwagi |
|---:|---|---:|---|---|---|
| 1 | Magnus Carlsen | 2870 | NOR | 1990-11-30 | |
| 2 | Fabiano Caruana | 2820 | USA | 1992-07-30 | |
| 3 | Hikaru Nakamura | 2800 | USA | 1987-12-09 | |
| 4 | Liren Ding | 2790 | CHN | 1992-10-24 | |
| 5 | Wesley So | 2780 | USA | 1993-10-09 | |
| 6 | Ian Nepomniachtchi | 2770 | RUS | 1990-07-14 | |
| 7 | Levon Aronian | 2760 | **ARM** | 1982-10-06 | jedyny z kraju |
| 8 | Anish Giri | 2750 | **NED** | 1994-06-28 | jedyny z kraju |
| 9 | Sergey Karjakin | 2740 | RUS | 1990-01-12 | |
| 10 | Viswanathan Anand | 2730 | IND | 1969-12-11 | najstarszy |
| 11 | Yi Wei | 2720 | CHN | 1999-06-02 | |
| 12 | Jan-Krzysztof Duda | 2710 | POL | 1998-04-26 | |
| 13 | Radosław Wojtaszek | 2700 | POL | 1987-01-13 | |
| 14 | Vladimir Kramnik | 2690 | RUS | 1975-06-25 | |
| 15 | Pentala Harikrishna | 2680 | IND | 1986-05-10 | |
| 16 | Yangyi Yu | 2670 | CHN | 1994-06-08 | |
| 17 | Alexander Grischuk | 2660 | RUS | 1983-10-31 | |
| 18 | Peter Svidler | 2650 | RUS | 1976-06-17 | |
| 19 | Vidit Gujrathi | **2640** | IND | 1994-10-24 | remis rankingowy na miejscach 19–21 |
| 20 | Bartosz Socko | **2640** | POL | 1978-11-10 | remis rankingowy na miejscach 19–21 |
| 21 | Aryan Tari | **2640** | NOR | 1999-06-04 | remis rankingowy na miejscach 19–21 |
| 22 | **Jan Kowalski** | 2500 | POL | 1990-01-01 | imiennik nr 23, ten sam ranking |
| 23 | **Jan Kowalski** | 2500 | POL | 1995-05-05 | imiennik nr 22, ten sam ranking |
| 24 | Anna Nowak | 2400 | **NULL** | 2000-01-01 | brak kraju |
| 25 | Ewa Zielińska | 2350 | **SWE** | 1985-03-03 | jedyna z kraju, **nie grała** |

Gracze 22–25 zostali wstawieni **jako pierwsi** (przed graczem 1). Ma to znaczenie tylko dla demonstracji pułapki `ROWNUM` w zadaniu 6.

### Partie (dane testowe, chronologicznie)

| ID | GRACZ1 | GRACZ2 | WYNIK | ZWYCIĘZCA | CZAS | DATA |
|---:|---|---|---|---|---:|---|
| 33 | Carlsen (1) | Gujrathi (19) | 2 | Gujrathi (19) | 50 | 2013-11-05 |
| 34 | Gujrathi (19) | Kowalski (22) | 1 | Gujrathi (19) | 30 | 2013-11-06 |
| 35 | Kowalski (22) | Gujrathi (19) | 2 | Gujrathi (19) | 40 | 2013-11-07 |
| 28 | Carlsen (1) | Anand (10) | 1 | Carlsen (1) | 40 | 2013-12-31 |
| 1 | Carlsen (1) | Caruana (2) | 1 | Carlsen (1) | 45 | 2014-01-10 |
| 2 | Nakamura (3) | Carlsen (1) | 2 | Carlsen (1) | 60 | 2014-01-20 |
| 3 | Caruana (2) | Ding (4) | 1 | Caruana (2) | 30 | 2014-01-25 |
| 4 | Nepomniachtchi (6) | Karjakin (9) | 1 | Nepomniachtchi (6) | 50 | 2014-02-05 |
| 5 | Karjakin (9) | Kramnik (14) | 1 | Karjakin (9) | 70 | 2014-02-15 |
| 6 | So (5) | Nepomniachtchi (6) | NULL | remis | 90 | 2014-02-20 |
| 7 | Giri (8) | Aronian (7) | NULL | remis | 40 | 2014-03-15 |
| 8 | Kowalski (22) | Wojtaszek (13) | 1 | Kowalski (22) | 55 | 2014-04-03 |
| 9 | Wojtaszek (13) | Kowalski (22) | 2 | Kowalski (22) | 65 | 2014-04-04 |
| 10 | Socko (20) | Kowalski (22) | 1 | Socko (20) | 20 | 2014-06-10 |
| 11 | Kowalski (22) | Socko (20) | 2 | Socko (20) | 25 | 2014-06-11 |
| 12 | Socko (20) | Kowalski (22) | 1 | Socko (20) | 30 | 2014-06-12 |
| 13 | Carlsen (1) | Socko (20) | 2 | Socko (20) | 80 | 2014-07-01 |
| 14 | Socko (20) | Caruana (2) | 1 | Socko (20) | 40 | 2014-07-02 |
| 15 | Nakamura (3) | Socko (20) | 2 | Socko (20) | 35 | 2014-07-03 |
| 16 | Anand (10) | Harikrishna (15) | 1 | Anand (10) | 45 | 2014-08-31 |
| 17 | Kramnik (14) | Wei (11) | 1 | Kramnik (14) | 50 | 2014-08-31 |
| 18 | Wei (11) | Anand (10) | 2 | Anand (10) | 60 | **2014-09-01** |
| 19 | Kramnik (14) | Duda (12) | 1 | Kramnik (14) | 40 | 2014-09-15 |
| 20 | Giri (8) | Svidler (18) | 2 | Svidler (18) | 55 | 2014-10-01 |
| 21 | Svidler (18) | Tari (21) | 1 | Svidler (18) | 45 | 2014-10-02 |
| 22 | Anand (10) | Duda (12) | 1 | Anand (10) | 35 | 2014-10-10 |
| 32 | Gujrathi (19) | Tari (21) | 1 | Gujrathi (19) | 60 | 2014-10-20 |
| 23 | Kowalski (22) | Kowalski (23) | 1 | Kowalski (22) | 30 | 2014-11-01 |
| 24 | Nowak (24) | Kowalski (23) | 2 | Kowalski (23) | 25 | 2014-11-02 |
| 25 | Kowalski (23) | Wojtaszek (13) | 1 | Kowalski (23) | 50 | 2014-11-03 |
| 26 | Nepomniachtchi (6) | Carlsen (1) | 1 | Nepomniachtchi (6) | 70 | 2014-12-01 |
| 27 | Anand (10) | Wei (11) | NULL | remis | 100 | 2014-12-12 |
| 29 | Kowalski (23) | Kowalski (22) | 1 | Kowalski (23) | 30 | **2015-01-05** |
| 30 | Kowalski (23) | Kowalski (22) | 1 | Kowalski (23) | 35 | **2015-01-06** |
| 31 | Kowalski (23) | Kowalski (22) | 1 | Kowalski (23) | 40 | **2015-01-07** |

W Oracle wstawia się je zwykłymi `INSERT`-ami, np. `INSERT INTO gra VALUES (18, 11, 10, 2, 60, DATE '2014-09-01');`.

### Przydatny „widok” na partie

Prawie każde zadanie potrzebuje par **(zwycięzca, pokonany)**. Zwycięzca może siedzieć w kolumnie `gracz1id` albo `gracz2id`, zależnie od `wynik`. Najczyściej rozwiązać to raz, przez `CASE`:

```sql
SELECT id,
       CASE wynik WHEN 1 THEN gracz1id WHEN 2 THEN gracz2id END AS zwyciezca,
       CASE wynik WHEN 1 THEN gracz2id WHEN 2 THEN gracz1id END AS pokonany,
       czas, data
FROM gra
WHERE wynik IN (1, 2);          -- remisy (NULL) odpadają
```

Prowadzący zamiast tego pisze w każdym zadaniu warunek `(w.id = gracz1id AND wynik = 1) OR (w.id = gracz2id AND wynik = 2)`. To równoważne, ale łatwo pomylić się w jednym z dwóch członów.

### Na co uważać

- **Remis to `NULL` w `wynik`.** `CASE wynik WHEN 1 … WHEN 2 …` daje dla remisu `NULL`, więc remis nie ma zwycięzcy. Warunki `wynik = 1` czy `wynik <> 2` dla remisu dają UNKNOWN.
- **Imiennicy:** dwóch graczy „Jan Kowalski” z tym samym rankingiem (22 i 23). **Grupowanie po `imie, nazwisko` (bez `id`) skleja ich w jednego gracza.** Ten błąd jest w rozwiązaniach wzorcowych zadań 3, 5 i 7 i na tych danych zmienia wyniki zadań 5 i 7.
- **Gracze bez wygranych** (14 z 25) i **gracz bez żadnej partii** (Zielińska). Zwykły `JOIN` z `gra` ich gubi (zadania 1, 2, 5).
- **Remis rankingowy na granicy pierwszej dwudziestki:** miejsca 19–21 mają ten sam ranking 2640 (zadanie 6).
- **Gracz bez kraju** (Nowak, `kraj IS NULL`, zadanie 4).
- **Partie spoza 2014 roku:** 2013-11, 2013-12 i 2015-01. Styczeń 2015 łatwo pomylić ze styczniem 2014, jeśli patrzy się tylko na numer miesiąca (zadanie 8).
- **Granica daty:** partie z 2014-08-31 i dokładnie 2014-09-01 (zadanie 7).
- **Miesiące bez wygranych partii:** marzec (tylko remis), maj (brak partii) (zadanie 8).

---

## Zadanie 1. Liczba wygranych każdego gracza

> Dla każdego gracza (id) wypisz liczbę wygranych partii.

**Pomysł:** `LEFT JOIN` od tabeli `gracz` do partii, które ten gracz wygrał, i `COUNT` po kolumnie z prawej strony złączenia.

```sql
SELECT g.id, COUNT(x.id) AS wygrane
FROM gracz g
LEFT JOIN gra x
       ON (g.id = x.gracz1id AND x.wynik = 1)
       OR (g.id = x.gracz2id AND x.wynik = 2)
GROUP BY g.id
ORDER BY wygrane DESC, g.id;
```

**Wynik (25 wierszy):**

| ID | WYGRANE |
|---:|---:|
| 20 | 6 |
| 23 | 5 |
| 19 | 4 |
| 1 | 3 |
| 10 | 3 |
| 22 | 3 |
| 6 | 2 |
| 14 | 2 |
| 18 | 2 |
| 2 | 1 |
| 9 | 1 |
| 3, 4, 5, 7, 8, 11, 12, 13, 15, 16, 17, 21, 24, 25 | 0 (po jednym wierszu dla każdego) |

**Kontrola poprawności:** suma wygranych to 6+5+4+3+3+3+2+2+2+1+1 = **32**, a partii jest 35, w tym **3 remisy**. Zgadza się.

**Wyjaśnienie i wnioski:**
- **Warunek „wygrał” musi być w `ON`, nie w `WHERE`.** Przeniesienie `wynik = 1` do `WHERE` zamienia `LEFT JOIN` w zwykły `JOIN` i gracze bez wygranych znikają. To ta sama pułapka „`ON` czy `WHERE`” co w lekcji o złączeniach.
- **`COUNT(x.id)`, a nie `COUNT(*)`.** Gracz bez wygranych ma jeden wiersz dopełniony `NULL`-ami. `COUNT(*)` policzyłby go jako **1 wygraną**. Na tych danych 14 graczy dostałoby wtedy 1 zamiast 0.
- **Typowy błąd: zwykły `JOIN`.** Daje tylko **11 wierszy** (gracze z co najmniej jedną wygraną). Treść mówi „dla każdego gracza”.
- Rozwiązanie wzorcowe jest poprawne i identyczne z powyższym.

**Wersja alternatywna:** podzapytanie skorelowane z `CASE` (zwraca 0 samo, bez `LEFT JOIN`).
```sql
SELECT g.id,
       (SELECT COUNT(*) FROM gra x
         WHERE CASE x.wynik WHEN 1 THEN x.gracz1id WHEN 2 THEN x.gracz2id END = g.id) AS wygrane
FROM gracz g;
```

---

## Zadanie 2. Gracze posortowani według średniego czasu wygranej

> Posortuj graczy (wszystkie kolumny) według średniego czasu wygranej (nie patrzymy na przegrane partie).

**Pomysł:** dla każdego gracza średnia `czas` z partii, które wygrał. Gracze bez wygranych mają średnią `NULL`. Treść każe „posortować graczy”, więc ich **nie usuwamy**, tylko stawiamy na końcu.

```sql
SELECT g.*,
       (SELECT AVG(x.czas) FROM gra x
         WHERE CASE x.wynik WHEN 1 THEN x.gracz1id WHEN 2 THEN x.gracz2id END = g.id) AS sr_czas
FROM gracz g
ORDER BY sr_czas NULLS LAST, g.id;
```

**Wynik (25 wierszy; kolumny `ranking`, `kraj`, `dataur` pominięte):**

| ID | IMIE NAZWISKO | SR_CZAS |
|---:|---|---:|
| 2 | Fabiano Caruana | 30 |
| 23 | Jan Kowalski | 36 |
| 20 | Bartosz Socko | 38,33 |
| 14 | Vladimir Kramnik | 45 |
| 19 | Vidit Gujrathi | 45 |
| 10 | Viswanathan Anand | 46,67 |
| 1 | Magnus Carlsen | 48,33 |
| 18 | Peter Svidler | 50 |
| 22 | Jan Kowalski | 50 |
| 6 | Ian Nepomniachtchi | 60 |
| 9 | Sergey Karjakin | 70 |
| 3, 4, 5, 7, 8, 11, 12, 13, 15, 16, 17, 21, 24, 25 | `NULL` (brak wygranych) |

**Wyjaśnienie i wnioski:**
- **Uwaga do rozwiązania wzorcowego:** zwykłe złączenie `gracz, gra` z warunkiem wygranej zwraca tylko **11 graczy z wygranymi**. Pozostałych 14 znika. Jeśli „posortuj graczy” rozumieć dosłownie, to błąd. Warto na kolokwium napisać, którą interpretację się wybiera.
- **`NULLS LAST`:** w Oracle przy `ASC` `NULL` i tak jest domyślnie na końcu (traktowany jak największa wartość), ale jawne `NULLS LAST` dokumentuje intencję i chroni przed zmianą na `DESC`.
- **Remisy w średniej:** Kramnik i Gujrathi mają po 45, Svidler i Kowalski (22) po 50. Dodatkowe `g.id` w `ORDER BY` daje deterministyczną kolejność.
- **`GROUP BY` po wszystkich kolumnach** (jak we wzorcu) jest konieczny, jeśli wybieramy `g.*` z agregacją w tym samym zapytaniu. Podzapytanie skalarne tego unika.
- Remisy partii (`wynik IS NULL`) nie mają zwycięzcy, więc nie wchodzą do żadnej średniej.

**Wersja alternatywna:** `LEFT JOIN` + `GROUP BY` po wszystkich kolumnach.
```sql
SELECT g.id, g.imie, g.nazwisko, g.ranking, g.kraj, g.dataur, AVG(x.czas) AS sr_czas
FROM gracz g
LEFT JOIN gra x ON (g.id = x.gracz1id AND x.wynik = 1) OR (g.id = x.gracz2id AND x.wynik = 2)
GROUP BY g.id, g.imie, g.nazwisko, g.ranking, g.kraj, g.dataur
ORDER BY sr_czas NULLS LAST, g.id;
```

---

## Zadanie 3. Ranking niższy niż średni ranking pokonanych

> Wypisz graczy (imie, nazwisko), których ranking jest niższy niż średni ranking graczy, z którymi wygrali.

**Pomysł:** pary (zwycięzca, pokonany), dołączamy ranking pokonanego, grupujemy **po zwycięzcy (po `id`!)** i porównujemy w `HAVING`.

```sql
WITH wygrane AS (
    SELECT CASE wynik WHEN 1 THEN gracz1id ELSE gracz2id END AS zwyciezca,
           CASE wynik WHEN 1 THEN gracz2id ELSE gracz1id END AS pokonany
    FROM gra
    WHERE wynik IN (1, 2)
)
SELECT w.imie, w.nazwisko
FROM wygrane x
JOIN gracz w ON w.id = x.zwyciezca
JOIN gracz p ON p.id = x.pokonany
GROUP BY w.id, w.imie, w.nazwisko, w.ranking
HAVING w.ranking < AVG(p.ranking);
```

**Wynik (6 wierszy):**

| IMIE | NAZWISKO |
|---|---|
| Ian | Nepomniachtchi |
| Vladimir | Kramnik |
| Peter | Svidler |
| Bartosz | Socko |
| Jan | Kowalski |
| Jan | Kowalski |

**Analiza (średnia liczona po partiach):**

| Gracz | Ranking | Śr. ranking pokonanych | Partie | Spełnia? |
|---|---:|---:|---:|---|
| Carlsen (1) | 2870 | 2783,3 | 3 | ✘ |
| Caruana (2) | 2820 | 2790 | 1 | ✘ |
| Nepomniachtchi (6) | 2770 | 2805 | 2 | ✔ |
| Karjakin (9) | 2740 | 2690 | 1 | ✘ |
| Anand (10) | 2730 | 2703,3 | 3 | ✘ |
| Kramnik (14) | 2690 | 2715 | 2 | ✔ |
| Svidler (18) | 2650 | 2695 | 2 | ✔ |
| Gujrathi (19) | 2640 | **2627,5** | 4 | ✘ (ale patrz niżej) |
| Socko (20) | 2640 | 2665 | 6 | ✔ |
| Kowalski (22) | 2500 | 2633,3 | 3 | ✔ |
| Kowalski (23) | 2500 | 2520 | 5 | ✔ |

**Wyjaśnienie i wnioski:**
- **Uwaga do rozwiązania wzorcowego:** `GROUP BY wygrany.imie, wygrany.nazwisko, wygrany.ranking` **nie zawiera `id`**. Dwaj Kowalscy (ten sam ranking 2500) sklejają się w jedną grupę i wzorzec wypisuje **5 wierszy** zamiast 6. Tutaj obaj i tak spełniają warunek, ale przy innych danych sklejenie może zmienić też samą odpowiedź (średnia z sumy dwóch graczy). **Grupuj po kluczu, wypisuj co trzeba.**
- **Niejednoznaczność: „średni ranking graczy, z którymi wygrali”.** Czy gracza pokonanego 3 razy liczyć 3 razy (średnia po **partiach**), czy raz (średnia po **różnych przeciwnikach**)? Dane rozstrzygają to przy Gujrathim: pokonał Kowalskiego (2500) **dwa razy**, Carlsena (2870) i Tariego (2640) po razie.
  - po partiach: (2500 + 2500 + 2870 + 2640) / 4 = **2627,5** < 2640, więc ✘,
  - po różnych przeciwnikach: (2500 + 2870 + 2640) / 3 = **2670** > 2640, więc ✔.

  Dosłownie „graczy, z którymi wygrali” to raczej zbiór przeciwników, czyli druga wersja (7 wierszy). Wzorzec liczy po partiach. Na kolokwium warto napisać, którą wersję się wybiera.
- **Ostra nierówność:** „niższy” to `<`. Gujrathi pokonał też Tariego o **równym** rankingu, co w średniej nic nie psuje, ale przy jednej takiej partii `2640 < 2640` byłoby fałszem.
- Gracze bez wygranych nie mają średniej (`AVG` z pustego zbioru), więc i tak by odpadli. Złączenie wewnętrzne jest tu właściwe.

**Wersja „po różnych przeciwnikach”:**
```sql
WITH wygrane AS (
    SELECT DISTINCT                          -- każdy przeciwnik raz
           CASE wynik WHEN 1 THEN gracz1id ELSE gracz2id END AS zwyciezca,
           CASE wynik WHEN 1 THEN gracz2id ELSE gracz1id END AS pokonany
    FROM gra
    WHERE wynik IN (1, 2)
)
SELECT w.imie, w.nazwisko
FROM wygrane x
JOIN gracz w ON w.id = x.zwyciezca
JOIN gracz p ON p.id = x.pokonany
GROUP BY w.id, w.imie, w.nazwisko, w.ranking
HAVING w.ranking < AVG(p.ranking);
```
Wynik: te same 6 osób **plus Vidit Gujrathi** (7 wierszy).

---

## Zadanie 4. Jedyni reprezentanci swojego kraju

> Wypisz graczy (wszystkie kolumny), którzy są pojedynczymi reprezentantami swojego kraju.

**Pomysł:** anti-join, czyli „nie istnieje inny gracz z tego samego kraju”.

```sql
SELECT *
FROM gracz g
WHERE g.kraj IS NOT NULL
  AND NOT EXISTS (SELECT 1 FROM gracz d
                   WHERE d.kraj = g.kraj AND d.id <> g.id);
```

**Wynik (3 wiersze):**

| ID | IMIE | NAZWISKO | RANKING | KRAJ | DATAUR |
|---:|---|---|---:|---|---|
| 7 | Levon | Aronian | 2760 | ARM | 1982-10-06 |
| 8 | Anish | Giri | 2750 | NED | 1994-06-28 |
| 25 | Ewa | Zielińska | 2350 | SWE | 1985-03-03 |

**Wyjaśnienie i wnioski:**
- **Gracz z `kraj IS NULL` (Nowak).** W rozwiązaniu wzorcowym (bez `g.kraj IS NOT NULL`) warunek `d.kraj = g.kraj` jest dla niej zawsze UNKNOWN, więc `NOT EXISTS` jest prawdziwe i **Nowak trafia do wyniku** (4 wiersze). Gracz bez kraju nie jest „reprezentantem swojego kraju”, więc lepiej go wykluczyć jawnie. Przy dwóch graczach bez kraju wzorzec wypisałby **obu** jako „jedynych”.
- **Wersja z `GROUP BY` traktuje `NULL` inaczej:** `GROUP BY` wrzuca wszystkie `NULL`-e do **jednej** grupy, ale `kraj IN (…)` z `NULL` nigdy nie jest prawdą. Nowak odpada sama.
  ```sql
  SELECT *
  FROM gracz
  WHERE kraj IN (SELECT kraj FROM gracz GROUP BY kraj HAVING COUNT(*) = 1);
  ```
  Wynik: te same **3 wiersze**.
- **Funkcja okienkowa** `COUNT(*) OVER (PARTITION BY kraj)` partycjonuje `NULL`-e razem (tak jak `GROUP BY`), więc przy jednym graczu bez kraju **zwróciłaby Nowak** (4 wiersze). Trzy techniki, trzy różne zachowania przy `NULL`. Dobry przykład, że trzeba to przemyśleć.
  ```sql
  SELECT id, imie, nazwisko, ranking, kraj, dataur
  FROM (SELECT g.*, COUNT(*) OVER (PARTITION BY kraj) AS ile FROM gracz g)
  WHERE ile = 1 AND kraj IS NOT NULL;
  ```
- `d.id <> g.id` jest konieczne. Bez niego każdy gracz znajduje sam siebie i wynik jest pusty.

---

## Zadanie 5. Co najwyżej dwie wygrane z lepszymi od siebie

> Wypisz graczy (imie, nazwisko), którzy wygrali co najwyżej dwa razy z graczami lepszymi od siebie w sensie rankingu.

**Pomysł:** dla **każdego** gracza liczymy wygrane z silniejszymi (`p.ranking > g.ranking`). „Co najwyżej dwa” obejmuje **zero**, więc gracze bez takich wygranych też muszą być w wyniku. Podzapytanie skorelowane daje 0 samo.

```sql
SELECT g.imie, g.nazwisko
FROM gracz g
WHERE 2 >= (SELECT COUNT(*)
            FROM gra x
            JOIN gracz p
              ON p.id = CASE x.wynik WHEN 1 THEN x.gracz2id WHEN 2 THEN x.gracz1id END
            WHERE CASE x.wynik WHEN 1 THEN x.gracz1id WHEN 2 THEN x.gracz2id END = g.id
              AND p.ranking > g.ranking);
```

**Wynik: 24 wiersze**, czyli wszyscy oprócz **Bartosza Socko**.

**Analiza (wygrane z lepszymi):**

| Gracz | Ranking | Wygrane z lepszymi | Spełnia? |
|---|---:|---|---|
| Socko (20) | 2640 | **3** (Carlsen, Caruana, Nakamura) | ✘ |
| Kramnik (14) | 2690 | **2** (Wei 2720, Duda 2710) | ✔ (granica) |
| Kowalski (22) | 2500 | **2** (Wojtaszek ×2) | ✔ |
| Kowalski (23) | 2500 | 1 (Wojtaszek) | ✔ |
| Nepomniachtchi (6), Svidler (18), Gujrathi (19) | | 1 | ✔ |
| pozostałych 18 | | 0 | ✔ |

**Wyjaśnienie i wnioski:**
- **Uwaga do pierwszego rozwiązania wzorcowego** (`LEFT JOIN … GROUP BY wygrany.imie, wygrany.nazwisko`): idea jest dobra (dwa złączenia zewnętrzne, warunek „lepszy” w `ON`, `COUNT(przegrany.id)`), ale **grupowanie bez `id` skleja imienników**. Kowalscy mają 2 + 1 = **3** i wzorzec **usuwa obu**. Wynik wzorca to **22 wiersze** zamiast 24. Ponadto wzorzec wypisuje dodatkową kolumnę `COUNT(gra.id)` (wszystkie wygrane), której nie było w poleceniu.
- **Rozwiązania studentów dołączone do wzorca** (Błaziak, Krakowiak) używają podzapytań skorelowanych po `a.id` i są **poprawne** (24 wiersze).
- **Typowy błąd: złączenie wewnętrzne + `HAVING COUNT(*) <= 2`.** Gracz bez wygranych z lepszymi nie ma żadnego wiersza, więc nie ma też grupy. Wynik ma tylko **6 wierszy** (6, 14, 18, 19, 22, 23), a gubi 18 graczy z zerem.
- **„Lepszy” to ściśle wyższy ranking.** Wygrana Gujrathiego (2640) z Tarim (2640) się nie liczy.
- **`COUNT(*)` vs `COUNT(kolumna)`:** w podzapytaniu skorelowanym `COUNT(*)` jest w porządku, bo nie ma sztucznych wierszy z `NULL`-ami. W wersji z `LEFT JOIN` trzeba liczyć `COUNT(p.id)`.

**Wersja alternatywna: `LEFT JOIN` (poprawiona wersja wzorca):**
```sql
SELECT w.imie, w.nazwisko
FROM gracz w
LEFT JOIN gra x
       ON (x.wynik = 1 AND w.id = x.gracz1id) OR (x.wynik = 2 AND w.id = x.gracz2id)
LEFT JOIN gracz p
       ON p.id = CASE x.wynik WHEN 1 THEN x.gracz2id ELSE x.gracz1id END
      AND p.ranking > w.ranking
GROUP BY w.id, w.imie, w.nazwisko         -- id w GROUP BY!
HAVING COUNT(p.id) <= 2;
```

---

## Zadanie 6. Kraje z co najmniej trzema graczami z pierwszej dwudziestki

> Wypisz kraje, z których pochodzi co najmniej trzech graczy, którzy są w pierwszej dwudziestce w sensie rankingu.

**Pomysł:** gracz jest w pierwszej dwudziestce, jeśli **mniej niż 20 graczy ma ściśle wyższy ranking** (to samo co `RANK() <= 20`). Remisujący na 20. miejscu wchodzą wszyscy. Potem zwykłe `GROUP BY kraj HAVING COUNT(*) >= 3`.

```sql
SELECT g.kraj
FROM gracz g
WHERE (SELECT COUNT(*) FROM gracz l WHERE l.ranking > g.ranking) < 20
GROUP BY g.kraj
HAVING COUNT(*) >= 3;
```

**Wynik:**

| KRAJ | Ilu w top 20 |
|---|---:|
| CHN | 3 |
| IND | 3 |
| POL | 3 |
| RUS | 5 |
| USA | 3 |

**Pierwsza dwudziestka (z remisem) według krajów:**

| KRAJ | Gracze |
|---|---|
| RUS | Nepomniachtchi 2770, Karjakin 2740, Kramnik 2690, Grischuk 2660, Svidler 2650 |
| POL | Duda 2710, Wojtaszek 2700, **Socko 2640** |
| CHN | Ding 2790, Wei 2720, Yu 2670 |
| IND | Anand 2730, Harikrishna 2680, **Gujrathi 2640** |
| USA | Caruana 2820, Nakamura 2800, So 2780 |
| NOR | Carlsen 2870, **Tari 2640** |
| ARM, NED | po 1 |

Miejsca 19–21 zajmują ex aequo Gujrathi, Socko i Tari (2640). Przy interpretacji „z remisami” w top 20 jest **21 graczy**.

**Wyjaśnienie i wnioski:**
- **Uwaga do pierwszego rozwiązania wzorcowego:** `WHERE lepszy.ranking >= gorszy.ranking … HAVING count(*) <= 20` liczy, ilu graczy ma ranking **nie wyższy** niż dany. Warunek „takich jest ≤ 20” spełnia **ostatnia dwudziestka**, a nie pierwsza (przy większym rankingu = lepszy, jak w zadaniach 3 i 5). Na tych danych wybiera graczy od Nepomniachtchiego (2770) do Zielińskiej (2350) i zwraca **IND, POL, RUS**: bez CHN i USA. Poprawnie byłoby `lepszy.ranking <= gorszy.ranking` (ilu jest nie gorszych), choć i to przy remisach liczy remisujących jako „lepszych”, więc odcina **wszystkich trzech** z miejsc 19–21.
- **Uwaga do drugiego rozwiązania wzorcowego:** `SELECT * FROM gracz WHERE rownum <= 20 ORDER BY ranking` to **klasyczna pułapka `ROWNUM`** z lekcji o złączeniach i podzapytaniach: `ROWNUM` jest nadawany **przed** `ORDER BY`. Zapytanie bierze 20 dowolnych wierszy (zwykle w kolejności fizycznej) i dopiero je sortuje. Tutaj gracze 22–25 zostali wstawieni jako pierwsi, więc „pierwsze 20” to gracze 22, 23, 24, 25, 1, …, 16 i wynik to **CHN, POL, RUS, USA** (POL dzięki obu Kowalskim spoza czołówki). Do tego `ORDER BY ranking` jest **rosnące**, więc nawet poprawnie zapisane `SELECT * FROM (… ORDER BY ranking) WHERE ROWNUM <= 20` wzięłoby najsłabszych.
- **Remisy na granicy:** „pierwsza dwudziestka” jest niejednoznaczna przy równych rankingach.
  - `RANK() … <= 20` albo `FETCH FIRST 20 ROWS WITH TIES`: 21 graczy, wynik **CHN, IND, POL, RUS, USA**.
  - `ROW_NUMBER() … <= 20` albo `FETCH FIRST 20 ROWS ONLY`: dokładnie 20 graczy, ale **który z trzech remisujących odpadnie, jest losowe**. Przy dogrywce `ORDER BY ranking DESC, id` odpada Tari (wynik bez zmian), a przy `ORDER BY ranking DESC, id DESC` odpada Gujrathi i **IND znika z wyniku**. Wynik zależy wtedy od przypadku, więc ta interpretacja jest gorsza.
- Gracz z `ranking IS NULL` nie spełni `l.ranking > g.ranking`, więc w wersji z podzapytaniem dostałby 0 lepszych i trafiłby do czołówki. W `RANK() OVER (ORDER BY ranking DESC)` Oracle stawia `NULL` **na początku** przy `DESC`. W obu przypadkach warto dodać `WHERE ranking IS NOT NULL`.

**Wersje alternatywne:**
```sql
-- funkcja okienkowa
SELECT kraj
FROM (SELECT kraj, RANK() OVER (ORDER BY ranking DESC) AS miejsce FROM gracz)
WHERE miejsce <= 20
GROUP BY kraj
HAVING COUNT(*) >= 3;

-- Oracle 12c+: FETCH FIRST z remisami
SELECT kraj
FROM (SELECT * FROM gracz ORDER BY ranking DESC FETCH FIRST 20 ROWS WITH TIES)
GROUP BY kraj
HAVING COUNT(*) >= 3;
```
Obie dają ten sam wynik: **CHN, IND, POL, RUS, USA**.

---

## Zadanie 7. Co najmniej dwie wygrane z młodszymi od 2014-09-01

> Znajdź wszystkich graczy (imie, nazwisko), którzy od 2014-09-01 wygrali przynajmniej dwie partie z graczami, którzy są od nich młodsi.

**Pomysł:** pary (zwycięzca, pokonany), filtr `data >= DATE '2014-09-01'`, „młodszy” to **późniejsza data urodzenia** (`p.dataur > w.dataur`), grupowanie po zwycięzcy (po `id`).

```sql
SELECT w.imie, w.nazwisko
FROM gra x
JOIN gracz w ON w.id = CASE x.wynik WHEN 1 THEN x.gracz1id WHEN 2 THEN x.gracz2id END
JOIN gracz p ON p.id = CASE x.wynik WHEN 1 THEN x.gracz2id WHEN 2 THEN x.gracz1id END
WHERE x.data >= DATE '2014-09-01'
  AND p.dataur > w.dataur
GROUP BY w.id, w.imie, w.nazwisko
HAVING COUNT(*) >= 2;
```

**Wynik (2 wiersze):**

| IMIE | NAZWISKO |
|---|---|
| Viswanathan | Anand |
| Peter | Svidler |

**Analiza (wygrane z młodszymi od 2014-09-01):**

| Gracz | Liczba | Partie |
|---|---:|---|
| Anand (10, ur. 1969) | **2** | 18 (Wei, **dokładnie 2014-09-01**), 22 (Duda) |
| Svidler (18, ur. 1976) | **2** | 20 (Giri, jako gracz 2), 21 (Tari) |
| Kowalski (22, ur. 1990) | 1 | 23 (Kowalski 23) |
| Kowalski (23, ur. 1995) | 1 | 24 (Nowak). Wygrane z Wojtaszkiem i 3× z Kowalskim 22 to wygrane ze **starszymi** |
| Nepomniachtchi, Kramnik, Gujrathi | 1 | |

**Wyjaśnienie i wnioski:**
- **Uwaga do rozwiązania wzorcowego:** `GROUP BY wygrany.imie, wygrany.nazwisko` znów skleja imienników. Każdy Kowalski ma **1** wygraną z młodszym, razem 2, więc wzorzec wypisuje **„Jan Kowalski”, który w rzeczywistości nie spełnia warunku** (wynik wzorca: 3 wiersze, w tym fałszywy).
- **Granica daty:** „od 2014-09-01” to `>=`. Z `>` Anand traci partię 18 i odpada (zostaje tylko Svidler).
- **Bez filtra daty** wynik byłby inny: doszliby **Kramnik** (dodatkowa wygrana z 2014-08-31, razem 2) i **Socko** (6 wygranych z czerwca i lipca, wszyscy pokonani są od niego młodsi).
- **„Młodszy” = urodzony później**, czyli `dataur` **większa**. Odwrócenie nierówności to najczęstszy błąd w tym zadaniu.
- **Kolumna `DATE` w Oracle zawiera godzinę.** Gdyby partia z 1 września miała godzinę 15:00, `data >= DATE '2014-09-01'` nadal ją obejmuje (porównanie z północą). Problem pojawia się dopiero przy górnych granicach typu `data <= DATE '2014-09-30'`. Wtedy lepiej pisać `data < DATE '2014-10-01'`.

---

## Zadanie 8 (*). Najwięcej wygranych w każdym miesiącu 2014

> Dla każdego miesiąca roku 2014 wypisz wszystkich graczy, którzy wygrali najwięcej partii w danym miesiącu (null, jeśli w danym miesiącu nie było żadnych rozgrywek nieremisowych).

**Pomysł:**
1. wygeneruj **12 miesięcy** (`CONNECT BY LEVEL <= 12`), żeby puste miesiące też były w wyniku,
2. policz wygrane dla par (miesiąc, zwycięzca) **tylko w 2014 roku**,
3. w każdym miesiącu wybierz wszystkich z maksymalną liczbą (`RANK() = 1`, remisy zostają),
4. **`LEFT JOIN`** od miesięcy, więc miesiąc bez zwycięzców daje wiersz z `NULL`-ami.

```sql
WITH miesiace AS (
    SELECT LEVEL AS mies FROM dual CONNECT BY LEVEL <= 12
),
wygrane AS (
    SELECT EXTRACT(MONTH FROM data) AS mies,
           CASE wynik WHEN 1 THEN gracz1id WHEN 2 THEN gracz2id END AS zwyciezca
    FROM gra
    WHERE data >= DATE '2014-01-01' AND data < DATE '2015-01-01'
      AND wynik IN (1, 2)
),
licznik AS (
    SELECT mies, zwyciezca, COUNT(*) AS ile,
           RANK() OVER (PARTITION BY mies ORDER BY COUNT(*) DESC) AS r
    FROM wygrane
    GROUP BY mies, zwyciezca
)
SELECT m.mies, g.id, g.imie, g.nazwisko, l.ile
FROM miesiace m
LEFT JOIN licznik l ON l.mies = m.mies AND l.r = 1
LEFT JOIN gracz g   ON g.id = l.zwyciezca
ORDER BY m.mies, g.id;
```

**Wynik (15 wierszy):**

| MIES | ID | IMIE | NAZWISKO | ILE |
|---:|---:|---|---|---:|
| 1 | 1 | Magnus | Carlsen | 2 |
| 2 | 6 | Ian | Nepomniachtchi | 1 |
| 2 | 9 | Sergey | Karjakin | 1 |
| 3 | | | | |
| 4 | 22 | Jan | Kowalski | 2 |
| 5 | | | | |
| 6 | 20 | Bartosz | Socko | 3 |
| 7 | 20 | Bartosz | Socko | 3 |
| 8 | 10 | Viswanathan | Anand | 1 |
| 8 | 14 | Vladimir | Kramnik | 1 |
| 9 | 10 | Viswanathan | Anand | 1 |
| 9 | 14 | Vladimir | Kramnik | 1 |
| 10 | 18 | Peter | Svidler | 2 |
| 11 | 23 | Jan | Kowalski | 2 |
| 12 | 6 | Ian | Nepomniachtchi | 1 |

- **Marzec**: jedyna partia (7) to remis, więc `NULL`.
- **Maj**: brak partii, więc `NULL`.
- **Luty, sierpień, wrzesień**: remis w liczbie wygranych, więc po **dwóch** graczy.
- **Październik**: Svidler 2, Anand 1, Gujrathi 1, więc tylko Svidler.

**Wyjaśnienie i wnioski:**
- **Uwaga do rozwiązania wzorcowego (dwa błędy):**
  1. **Brak górnej granicy roku:** `WHERE data >= DATE '2014-01-01'` łapie też partie z **2015**. `EXTRACT(month …)` daje dla nich „1”, więc styczeń 2015 miesza się ze styczniem 2014. Na tych danych w styczniu wzorzec wypisuje **Kowalskiego (23) z 3 wygranymi** (wszystkie z 2015!) zamiast Carlsena z 2.
  2. **Miesiące bez wygranych znikają:** po `LEFT JOIN statystyki` następuje **zwykły `JOIN gracz`** oraz `WHERE ile >= ALL (…)`. Dla pustego miesiąca `zwyciezca` jest `NULL`, więc `JOIN gracz` usuwa wiersz (a `ile >= ALL` z `ile = NULL` też dałoby UNKNOWN). Wymaganych wierszy z `NULL` dla marca i maja **nie ma**. Wzorzec zwraca 13 wierszy, a powinien 15.
- **Poprawka minimalna wzorca:** `data < DATE '2015-01-01'` w filtrze, a warunek maksimum przenieść do `ON` złączenia zewnętrznego i dołączyć gracza też przez `LEFT JOIN` (jak w wersji alternatywnej niżej).
- **`RANK`, a nie `ROW_NUMBER`:** treść mówi „wszystkich graczy”, więc remisy (luty, sierpień, wrzesień) muszą zostać.
- **`RANK() OVER (… ORDER BY COUNT(*) DESC)`** w tym samym zapytaniu co `GROUP BY` jest dozwolone: funkcje okienkowe liczą się **po** grupowaniu, na wierszach grup.
- **Filtr `r = 1` w `ON`, nie w `WHERE`.** W `WHERE` (`WHERE l.r = 1`) wiersze pustych miesięcy (gdzie `l.r IS NULL`) odpadłyby. To ta sama pułapka „`ON` czy `WHERE`” co w zadaniu 1.
- **Generowanie miesięcy w Oracle:** `SELECT LEVEL FROM dual CONNECT BY LEVEL <= 12` (wzorzec używa `rownum`, to samo). W PostgreSQL to `generate_series(1, 12)`.
- Warto wypisać `id` obok imienia i nazwiska: przy imiennikach (np. listopad, gdyby obaj Kowalscy mieli po 2) sam napis „Jan Kowalski” dwa razy byłby nieczytelny.

**Wersja alternatywna bez funkcji okienkowych** (maksimum przez podzapytanie skorelowane w `ON`):
```sql
WITH miesiace AS (
    SELECT LEVEL AS mies FROM dual CONNECT BY LEVEL <= 12
),
licznik AS (
    SELECT EXTRACT(MONTH FROM data) AS mies,
           CASE wynik WHEN 1 THEN gracz1id ELSE gracz2id END AS zwyciezca,
           COUNT(*) AS ile
    FROM gra
    WHERE data >= DATE '2014-01-01' AND data < DATE '2015-01-01'
      AND wynik IS NOT NULL
    GROUP BY EXTRACT(MONTH FROM data),
             CASE wynik WHEN 1 THEN gracz1id ELSE gracz2id END
)
SELECT m.mies, g.imie, g.nazwisko
FROM miesiace m
LEFT JOIN (licznik l JOIN gracz g ON g.id = l.zwyciezca)
       ON l.mies = m.mies
      AND l.ile = (SELECT MAX(l2.ile) FROM licznik l2 WHERE l2.mies = l.mies)
ORDER BY m.mies, g.id;
```
Wynik: te same 15 wierszy.

---

## Najważniejsze wnioski z kolokwium

1. **Grupuj po kluczu (`id`), a nie po imieniu i nazwisku.** Wypisywać można tylko `imie, nazwisko`, ale `GROUP BY` musi zawierać `id`. Imiennicy psują rozwiązania wzorcowe zadań 3, 5 i 7 (w 5 i 7 zmieniają wynik: brakujący i fałszywy „Jan Kowalski”).
2. **Rozpisz partię na (zwycięzca, pokonany) raz, przez `CASE wynik`.** Remis (`NULL`) wypada sam, a reszta zapytań staje się zwykłymi złączeniami.
3. **„Dla każdego” i „co najwyżej” oznaczają, że zero też się liczy.** Potrzebny jest `LEFT JOIN` z `COUNT(kolumna)` albo podzapytanie skorelowane (zadania 1, 2, 5). `COUNT(*)` po `LEFT JOIN` liczy wiersz z `NULL`-ami jako 1.
4. **Warunki złączenia zewnętrznego wpisuj w `ON`.** W `WHERE` zamieniają `LEFT JOIN` w zwykły `JOIN` (zadania 1 i 8).
5. **„Top N” to `RANK` / `FETCH FIRST … WITH TIES`, a nie `ROWNUM` przed `ORDER BY`.** `ROWNUM` jest nadawany przed sortowaniem. Sprawdź też kierunek sortowania: wzorzec do zadania 6 bierze najsłabszych.
6. **Przy remisach na granicy (miejsce 20, maksimum w miesiącu) zdecyduj świadomie.** „Wszystkich graczy” to `RANK`, a `ROW_NUMBER` daje wynik zależny od przypadku.
7. **`NULL` w kolumnie grupującej:** `NOT EXISTS`, `GROUP BY` + `IN` i `COUNT(*) OVER (PARTITION BY …)` traktują gracza bez kraju różnie (zadanie 4).
8. **Zakres dat zapisuj jako przedział półotwarty:** `data >= DATE '2014-01-01' AND data < DATE '2015-01-01'`. Sam `EXTRACT(MONTH …)` miesza lata (zadanie 8), a `DATE` w Oracle ma godzinę.
9. **Granice nierówności:** „od 2014-09-01” to `>=`, „niższy” i „lepszy” to ścisłe `<` / `>`, „młodszy” to większa `dataur`.
10. **„Średnia z przeciwników” jest niejednoznaczna:** po partiach czy po różnych graczach (`DISTINCT`). Napisz, którą interpretację wybierasz (zadanie 3, przypadek Gujrathiego).
11. **Wymuszanie wierszy dla pustych grup:** wygeneruj dziedzinę (`CONNECT BY LEVEL <= 12`) i dołącz do niej wyniki przez `LEFT JOIN`.
12. **Rozwiązania wzorcowe też trzeba testować na złośliwych danych.** Na tych testowych danych wzorcowe zapytania do zadań **5, 6, 7 i 8** dają błędny wynik, w zadaniu 3 sklejają dwa wiersze w jeden, a w zadaniach 2 i 4 wynik zależy od interpretacji (gracze bez wygranych, gracz bez kraju). Poprawne bez zastrzeżeń jest tylko zadanie 1.
