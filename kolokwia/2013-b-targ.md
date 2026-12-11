---
title: "2013/14 B: Targ"
parent: Kolokwia
nav_order: 11
---

# SQL (Oracle): kolokwium „Targ” (2013/14), rozwiązania i wnioski

Rozwiązania 8 zadań z kolokwium (wersja B) o transakcjach kupna-sprzedaży między klientami, z wynikami, wyjaśnieniem i pułapkami. Wyniki zostały sprawdzone przez wykonanie zapytań na podanych danych (`targ.sql`). Dwa zadania (2 i 4) dają na tych danych **pusty wynik**, więc dodatkowo sprawdziłem je na kilku dopisanych wierszach (pokazanych przy zadaniach).

> **Brak rozwiązań wzorcowych.** Plik `klasowka1-2013B-rozw.sql` podlinkowany na stronie kolokwium to w rzeczywistości strona błędu **404 Not Found**. Wszystkie rozwiązania poniżej są więc własne, bez porównania z wzorcem prowadzącego.

| Zadanie | Główna technika |
|---|---|
| 1 | `LEFT JOIN` + `GROUP BY` + `COALESCE`, `ORDER BY` po agregacie |
| 2 | `COUNT(DISTINCT …)` w `HAVING` |
| 3 | `LEFT JOIN` + `COALESCE(AVG(…), 0)` |
| 4 | `UNION ALL` dwóch ról + `GROUP BY`, złączenie z wynikiem agregacji |
| 5 | `UNION` (lub `EXISTS`) |
| 6 | `HAVING` z dwoma agregatami (`SUM`, `COUNT`) |
| 7 | dzielenie relacyjne: `COUNT` = liczba klientów − 1 albo podwójne `NOT EXISTS` |
| 8 (*) | ranking: `CUME_DIST` / `RANK` / `COUNT(*) OVER (ORDER BY …)`, remisy |

---

## 0. Dane i ich pułapki

### Schemat

- `Klient(id PK, imie NOT NULL, nazwisko NOT NULL)`
- `Transakcja(kupujacy → Klient, sprzedajacy → Klient, kwota NOT NULL, przedmiot, data NOT NULL)`, klucz główny **`(kupujacy, sprzedajacy, data)`**

Czego schemat **nie** zabrania:
- **ta sama para (kupujący, sprzedający) może handlować wiele razy**, byle w różne dni,
- **transakcji klienta z samym sobą** (`kupujacy = sprzedajacy`), bo nie ma `CHECK`,
- klienta, który nigdy nic nie kupił ani nie sprzedał.

> Skrypt jest pisany pod Oracle (`TO_DATE('01-SEP-2012', 'DD-MON-YYYY')`, `drop table` na początku). W Postgresie wystarczyło zamienić datę na `DATE '2012-09-01'` i usunąć `drop table`. Na końcu skryptu jest komentarz z **inną kolejnością zadań** i wersją zadania 8 „10%, lepiej 20%”. Numeracja poniżej jest zgodna ze stroną kolokwium.

### Klienci w liczbach

Wszystkie 17 transakcji ma tę samą datę (2012-09-01), więc **na tych danych żadna para nie powtarza się** (klucz główny by na to nie pozwolił). W ogólnym przypadku może.

| ID | KLIENT | KUPIŁ (ile / suma) | SPRZEDAŁ (ile / suma) | UDZIAŁ W TRANSAKCJACH | RÓŻNYCH PARTNERÓW |
|---:|---|---:|---:|---:|---:|
| 1 | JAN KOWALSKI | 2 / 2000 | 0 / 0 | 2 | 2 |
| 2 | ZOFIA BRODA | 3 / **11155** | 6 / 3600 | **9** | **9** |
| 3 | TEOFIL DOBRY | 1 / 500 | 1 / 100 | 2 | 2 |
| 4 | MALGORZATA WTOREK | 1 / 300 | 2 / **11250** | 3 | 3 |
| 5 | ZBIGNIEW PIATKOWSKI | 3 / 5150 | 3 / 4100 | 6 | 5 |
| 6 | STEFAN NIEDZIELAN | 1 / 50 | 2 / 205 | 3 | 2 |
| 7 | ANDRZEJ MALY | **0** / 0 | 3 / 3500 | 3 | 3 |
| 8 | ALEKSANDER WOZNY | 2 / 3090 | **0** / 0 | 2 | 2 |
| 9 | MICHALINA TRZASKA | 3 / 500 | **0** / 0 | 3 | 3 |
| 10 | JOZEF KRZYWICKI | 1 / 10 | **0** / 0 | 1 | 1 |

### Na co uważać

- **Cztery osoby nic nie sprzedały** (1, 8, 9, 10), a **jedna nic nie kupiła** (7). Zwykły `JOIN` je gubi. To kluczowe w zadaniach 1, 3 i 8.
- **Dwie role tej samej osoby.** Klient 4 **sprzedał** za 11250, ale **kupił** tylko za 300. Pomylenie `kupujacy` z `sprzedajacy` w zadaniu 6 daje wynik 4 zamiast 2.
- **Remisy:** czterech klientów ma sprzedaż 0. Kolejność między nimi w zadaniu 1 jest nieokreślona, a w zadaniu 8 remis na granicy 40% zmienia wynik.
- **Każdy klient uczestniczył w jakiejś transakcji**, więc zadanie 5 zwraca wszystkich 10. Zapytanie musi jednak działać też dla klienta bez transakcji.
- **Zadania 2 i 4 dają tu pusty wynik.** Nikt nie kupił od więcej niż 3 osób, a osoby z mniej niż 3 transakcjami (1, 3, 8, 10) nie handlowały ze sobą. Pusty wynik niczego nie dowodzi, więc trzeba sprawdzić zapytanie na dopisanych danych.
- **Transakcja z samym sobą** nie występuje w danych, ale schemat jej nie zabrania. Ma znaczenie w zadaniach 4 i 7.

---

## Zadanie 1. Klienci posortowani według łącznej kwoty sprzedaży

> Posortuj klientów według łącznej kwoty sprzedaży (wypisz imię, nazwisko i kwotę).

**Pomysł:** grupujemy transakcje po **sprzedającym**. Wychodzimy od tabeli `Klient` przez `LEFT JOIN`, żeby w wyniku byli **wszyscy klienci**, także ci, którzy nic nie sprzedali (z kwotą 0).

```sql
SELECT k.imie, k.nazwisko, COALESCE(SUM(t.kwota), 0) AS kwota
FROM klient k
LEFT JOIN transakcja t ON t.sprzedajacy = k.id
GROUP BY k.id, k.imie, k.nazwisko
ORDER BY kwota DESC, k.nazwisko, k.imie;
```

**Wynik:**

| IMIE | NAZWISKO | KWOTA |
|---|---|---:|
| MALGORZATA | WTOREK | 11250 |
| ZBIGNIEW | PIATKOWSKI | 4100 |
| ZOFIA | BRODA | 3600 |
| ANDRZEJ | MALY | 3500 |
| STEFAN | NIEDZIELAN | 205 |
| TEOFIL | DOBRY | 100 |
| JAN | KOWALSKI | 0 |
| JOZEF | KRZYWICKI | 0 |
| MICHALINA | TRZASKA | 0 |
| ALEKSANDER | WOZNY | 0 |

**Kontrola poprawności:** suma kolumny to 22755, czyli suma kwot wszystkich 17 transakcji. Każda transakcja ma dokładnie jednego sprzedającego.

**Wyjaśnienie i wnioski:**
- **`GROUP BY k.id`, a nie tylko po imieniu i nazwisku.** Dwóch różnych klientów może mieć to samo imię i nazwisko. Grupowanie po samych `imie, nazwisko` zsumowałoby ich sprzedaż razem.
- **Zwykły `JOIN` zwraca tylko 6 wierszy.** Czterech klientów bez sprzedaży znika. „Posortuj klientów” oznacza wszystkich klientów.
- **`LEFT JOIN` bez `COALESCE` daje NULL** u klientów bez sprzedaży. W Oracle `NULL` przy `ORDER BY … DESC` jest traktowany jako **największy**, więc te osoby lądują **na samej górze** rankingu:
  ```sql
  -- ŹLE: JAN, JOZEF, MICHALINA i ALEKSANDER z pustą kwotą przed MALGORZATĄ (11250)
  SELECT k.imie, k.nazwisko, SUM(t.kwota) AS kwota
  FROM klient k LEFT JOIN transakcja t ON t.sprzedajacy = k.id
  GROUP BY k.id, k.imie, k.nazwisko
  ORDER BY kwota DESC;
  ```
  (Można też dopisać `NULLS LAST`, ale `COALESCE` jest prostsze i daje czytelne 0.)
- **Drugi klucz sortowania** (`k.nazwisko, k.imie`) czyni kolejność remisów (cztery zera) deterministyczną. Bez niego zapytanie też jest poprawne, ale kolejność zer może się zmieniać.
- **Sortowanie po aliasie** `kwota` jest dozwolone, bo `ORDER BY` wykonuje się po `SELECT`.

---

## Zadanie 2. Klienci, którzy kupili od więcej niż 5 osób

**Pomysł:** grupujemy po kupującym i liczymy **różnych** sprzedających.

```sql
SELECT kupujacy AS id
FROM transakcja
GROUP BY kupujacy
HAVING COUNT(DISTINCT sprzedajacy) > 5;
```

**Wynik:** pusty (0 wierszy). Najwięcej różnych sprzedających (po 3) mają klienci 2, 5 i 9.

**Sprawdzenie na dopisanych danych:**
```sql
INSERT INTO transakcja VALUES (2, 1, 10, 'A', DATE '2012-09-02');
INSERT INTO transakcja VALUES (2, 3, 10, 'B', DATE '2012-09-02');
INSERT INTO transakcja VALUES (2, 4, 10, 'C', DATE '2012-09-03');  -- drugi raz od klienta 4
```

| KUPUJACY | COUNT(*) | COUNT(DISTINCT sprzedajacy) |
|---:|---:|---:|
| 2 | 6 | 5 |

- Poprawne zapytanie: **pusty wynik** (5 osób to nie „więcej niż 5”).
- Wersja z `COUNT(*) > 5`: **zwraca 2**, czyli błędnie. Liczy transakcje, a nie osoby.
- Po dopisaniu jeszcze `(2, 5, 10, 'D', DATE '2012-09-02')` klient 2 ma 6 różnych sprzedających i poprawne zapytanie zwraca **2**.

**Wyjaśnienie i wnioski:**
- **`DISTINCT` jest konieczny**, bo klucz `(kupujacy, sprzedajacy, data)` pozwala kupić od tej samej osoby wiele razy (w różne dni). Na oryginalnych danych `COUNT(*)` i `COUNT(DISTINCT …)` dają to samo, bo wszystkie transakcje mają jedną datę. To typowy błąd, którego dane nie wykrywają.
- **Granica:** „więcej niż 5” to `> 5`, a nie `>= 5`.
- Transakcja z samym sobą zaliczyłaby siebie jako „osobę, od której kupił”. Jeśli chcemy tego uniknąć, wystarczy `WHERE sprzedajacy <> kupujacy` przed grupowaniem.

---

## Zadanie 3. Średnia kwota zakupów każdego klienta (0, jeśli nic nie kupił)

**Pomysł:** jak w zadaniu 1, ale po **kupującym** i z `AVG`. `LEFT JOIN` od klientów zachowuje osoby bez zakupów, a `COALESCE` zamienia ich NULL na 0.

```sql
SELECT k.id, COALESCE(AVG(t.kwota), 0) AS srednia
FROM klient k
LEFT JOIN transakcja t ON t.kupujacy = k.id
GROUP BY k.id
ORDER BY k.id;
```

**Wynik** (zaokrąglony do 2 miejsc; bez `ROUND` Oracle wypisze pełną precyzję, np. 3718,33333…):

| ID | SREDNIA |
|---:|---:|
| 1 | 1000.00 |
| 2 | 3718.33 |
| 3 | 500.00 |
| 4 | 300.00 |
| 5 | 1716.67 |
| 6 | 50.00 |
| 7 | **0.00** |
| 8 | 1545.00 |
| 9 | 166.67 |
| 10 | 10.00 |

**Wyjaśnienie i wnioski:**
- **Klient 7 (ANDRZEJ MALY) nic nie kupił.** Wersja `SELECT kupujacy, AVG(kwota) FROM transakcja GROUP BY kupujacy` zwraca tylko 9 wierszy i go gubi.
- **`COALESCE(AVG(…), 0)`, a nie `AVG(COALESCE(kwota, 0))`.** Tu oba dają to samo, bo klient bez zakupów ma po `LEFT JOIN` jeden wiersz z NULL-em. Gdyby jednak `kwota` mogła być NULL-em (tu jest `NOT NULL`), `AVG(COALESCE(…))` wliczałby brakujące kwoty jako zera i zaniżał średnią. Pierwsza wersja wyraża dokładnie treść zadania: „średnia, a jeśli jej nie ma, to 0”.
- **`AVG` pomija NULL-e.** Dla klienta 7 `AVG(NULL)` to NULL, a nie 0. Dlatego `COALESCE` jest potrzebny.
- Dzielenie całkowite nie jest problemem: w Oracle `AVG` na `INTEGER` zwraca `NUMBER` z częścią ułamkową (w Postgresie `numeric`).

---

## Zadanie 4. Transakcje między osobami, które wykonały mniej niż 3 transakcje

> Wypisz transakcje (cały wiersz) między osobami, które wykonały mniej niż 3 transakcje.

**Pomysł:** najpierw liczymy, w ilu transakcjach **uczestniczyła** każda osoba (jako kupujący **albo** sprzedający). Obie role łączymy przez `UNION ALL`. Potem wybieramy transakcje, w których **obie strony** mają mniej niż 3.

```sql
WITH udzial AS (
    SELECT kupujacy AS id FROM transakcja
  UNION ALL
    SELECT sprzedajacy FROM transakcja
    WHERE sprzedajacy <> kupujacy          -- transakcja z samym sobą liczy się raz
),
liczba AS (
    SELECT id, COUNT(*) AS ile
    FROM udzial
    GROUP BY id
)
SELECT t.*
FROM transakcja t
JOIN liczba a ON a.id = t.kupujacy
JOIN liczba b ON b.id = t.sprzedajacy
WHERE a.ile < 3 AND b.ile < 3;
```

**Wynik:** pusty (0 wierszy).

Mniej niż 3 transakcje mają tylko klienci **10** (1 transakcja) oraz **1, 3, 8** (po 2). Każda ich transakcja jest jednak z kimś „aktywnym”: 1 handlował z 2 i 5, 3 z 2 i 9, 8 z 2 i 5, a 10 z 2.

**Sprawdzenie na dopisanych danych:**
```sql
INSERT INTO klient VALUES (11, 'ADAM', 'NOWY');
INSERT INTO klient VALUES (12, 'EWA', 'NOWA');
INSERT INTO klient VALUES (13, 'OLA', 'CICHA');
INSERT INTO transakcja VALUES (11, 12, 99, 'KSIAZKA', DATE '2012-09-02');
INSERT INTO transakcja VALUES (13, 13, 1, 'X', DATE '2012-09-02');  -- z samą sobą
INSERT INTO transakcja VALUES (13, 13, 1, 'Y', DATE '2012-09-03');  -- z samą sobą
```

| KUPUJACY | SPRZEDAJACY | KWOTA | PRZEDMIOT | DATA |
|---:|---:|---:|---|---|
| 13 | 13 | 1 | X | 2012-09-02 |
| 13 | 13 | 1 | Y | 2012-09-03 |
| 11 | 12 | 99 | KSIAZKA | 2012-09-02 |

**Wyjaśnienie i wnioski:**
- **`UNION ALL`, a nie `UNION`.** `UNION` usuwa duplikaty, więc z listy samych identyfikatorów zostałoby po jednym wystąpieniu każdej osoby. Każdy miałby `ile = 1` i zapytanie zwróciłoby **wszystkie 17 transakcji**.
- **`AND`, a nie `OR`.** Transakcja ma być **między** dwiema mało aktywnymi osobami. Z `OR` dostajemy 7 transakcji, w których tylko jedna strona jest mało aktywna (np. `1 → 2`, choć klient 2 ma 9 transakcji).
- **Transakcja z samym sobą:** bez warunku `sprzedajacy <> kupujacy` klientka 13 z dwiema transakcjami „z samą sobą” miałaby `ile = 4` i jej transakcje by odpadły. Wykonała jednak **2** transakcje. To przypadek brzegowy, który warto skomentować na kolokwium.
- Osoba bez transakcji nie ma wiersza w `liczba`, ale to nie szkodzi: nie może być stroną żadnej transakcji.

**Wersja z podzapytaniami skorelowanymi** (liczy transakcje, w których osoba występuje w dowolnej roli; transakcja z samym sobą liczy się automatycznie raz):
```sql
SELECT *
FROM transakcja t
WHERE (SELECT COUNT(*) FROM transakcja x
       WHERE t.kupujacy IN (x.kupujacy, x.sprzedajacy)) < 3
  AND (SELECT COUNT(*) FROM transakcja x
       WHERE t.sprzedajacy IN (x.kupujacy, x.sprzedajacy)) < 3;
```
Daje te same wyniki (0 wierszy na oryginalnych danych, 3 wiersze na dopisanych).

**Inna interpretacja:** „kupujący kupił mniej niż 3 razy i sprzedający sprzedał mniej niż 3 razy” (liczenie tylko w roli z danej transakcji). Na tych danych również daje pusty wynik, ale treść mówi o osobach, które **wykonały** transakcje, więc liczymy obie role.

---

## Zadanie 5. Klienci, którzy zawarli choć jedną transakcję

**Pomysł:** klient występuje jako kupujący **lub** jako sprzedający. Sumujemy obie listy, a `UNION` usuwa powtórzenia.

```sql
SELECT kupujacy AS id FROM transakcja
UNION
SELECT sprzedajacy FROM transakcja
ORDER BY id;
```

**Wynik:** wszyscy klienci, **1–10** (10 wierszy).

Na dopisanych danych z zadania 4 (klienci 11 i 12 z transakcją, 13 bez) wynik to 1–12, czyli bez klienta 13.

**Wyjaśnienie i wnioski:**
- Tutaj **`UNION` (bez `ALL`) jest właściwy**, bo chcemy zbioru identyfikatorów bez powtórzeń. Porównaj z zadaniem 4, gdzie duplikaty były potrzebne do liczenia.
- **Typowy błąd:** sprawdzanie tylko jednej roli (`SELECT DISTINCT kupujacy …`). Gubi klienta 7, który tylko sprzedawał. Samo `sprzedajacy` gubi czterech klientów (1, 8, 9, 10).
- Klucze obce gwarantują, że każdy `kupujacy` i `sprzedajacy` jest klientem, więc nie trzeba łączyć z tabelą `Klient`.

**Wersja z `EXISTS`** (wychodzi od klientów, więc łatwo dopisać imię i nazwisko):
```sql
SELECT k.id
FROM klient k
WHERE EXISTS (SELECT 1 FROM transakcja t
              WHERE k.id IN (t.kupujacy, t.sprzedajacy))
ORDER BY k.id;
```

---

## Zadanie 6. Kupcy, którzy wydali łącznie > 10000 w < 5 transakcjach

**Pomysł:** grupujemy po **kupującym** („wydali”) i w `HAVING` sprawdzamy dwa warunki naraz: suma kwot i liczba transakcji.

```sql
SELECT kupujacy AS id
FROM transakcja
GROUP BY kupujacy
HAVING SUM(kwota) > 10000 AND COUNT(*) < 5;
```

**Wynik:**

| ID |
|---:|
| 2 |

Klientka 2 (ZOFIA BRODA) kupiła 3 razy: SKODA 10900, ŁYŻWY 200, CIASTO 55, razem **11155**.

**Wyjaśnienie i wnioski:**
- **Pomylenie ról:** `GROUP BY sprzedajacy` zwraca **4** (MALGORZATA WTOREK sprzedała za 11250 w 2 transakcjach). „Wydali” dotyczy kupującego.
- **Ostre nierówności:** `> 10000` i `< 5`. Klientka 2 spełnia oba z zapasem, więc dane nie sprawdzają granic.
- **`COUNT(*)` liczy transakcje**, a nie różnych sprzedawców. Tu chodzi o transakcje, więc `DISTINCT` nie jest potrzebny (w odróżnieniu od zadania 2).

**Inna interpretacja:** „istnieje mniej niż 5 transakcji, które razem dają > 10000”, czyli **4 największe zakupy** przekraczają 10000 (nawet jeśli kupiec ma więcej transakcji). Zapis przez `ROW_NUMBER`:
```sql
SELECT kupujacy AS id
FROM (
    SELECT kupujacy, kwota,
           ROW_NUMBER() OVER (PARTITION BY kupujacy ORDER BY kwota DESC) AS nr
    FROM transakcja
)
WHERE nr <= 4
GROUP BY kupujacy
HAVING SUM(kwota) > 10000;
```
Na oryginalnych danych też zwraca **2**. Różnica wychodzi po dopisaniu klientce 2 dwóch drobnych zakupów (po 1 zł od klientów 1 i 3): ma wtedy 5 transakcji, więc pierwsza wersja zwraca pusty wynik, a druga dalej **2** (10900 + 200 + 55 + 1 > 10000). Naturalne odczytanie treści to pierwsza wersja („łącznie wydali … w mniej niż 5 transakcjach”). Warto zaznaczyć w komentarzu, którą interpretację się przyjmuje.

---

## Zadanie 7. Klienci, którzy zawarli transakcję z każdym innym klientem

**Pomysł:** to **dzielenie relacyjne** („dla każdego innego klienta istnieje transakcja”). Zbieramy pary partnerów w obu kierunkach, liczymy **różnych** partnerów każdego klienta (bez niego samego) i porównujemy z liczbą wszystkich klientów minus 1.

```sql
WITH para AS (
    SELECT kupujacy AS a, sprzedajacy AS b FROM transakcja
  UNION
    SELECT sprzedajacy, kupujacy FROM transakcja
)
SELECT a AS id
FROM para
WHERE a <> b
GROUP BY a
HAVING COUNT(*) = (SELECT COUNT(*) - 1 FROM klient);
```

**Wynik:**

| ID |
|---:|
| 2 |

Klientka 2 handlowała z każdym z pozostałych 9 klientów (kupiła od 4, 6, 7, sprzedała 1, 3, 5, 8, 9, 10). Następny jest klient 5 z 5 partnerami.

**Wyjaśnienie i wnioski:**
- **Obie role.** „Zawarł transakcję” to kupno albo sprzedaż. Dlatego para jest dopisywana w obu kierunkach.
- **`UNION` usuwa powtórzenia par**, więc `COUNT(*)` liczy różnych partnerów. Na przykład klienci 5 i 6 handlowali w obie strony (6 kupił od 5 słuchawki, a 5 od 6 spodnie), więc para (5, 6) pojawia się dwa razy. Przy `UNION ALL` klient 5 miałby 6 „partnerów” zamiast 5. Równoważnie można użyć `UNION ALL` i `COUNT(DISTINCT b)`.
- **`WHERE a <> b`:** po dopisaniu transakcji klientki 2 z samą sobą wersja bez tego warunku zwraca **pusty wynik** (2 ma wtedy 10 „partnerów” ≠ 9). Z warunkiem dalej zwraca 2.
- **„Każdy inny klient”**, a nie każdy klient. Stąd `COUNT(*) - 1`.

**Wersja z podwójnym `NOT EXISTS`** („nie istnieje inny klient, z którym nie ma transakcji”):
```sql
SELECT k.id
FROM klient k
WHERE NOT EXISTS (
    SELECT 1
    FROM klient i
    WHERE i.id <> k.id
      AND NOT EXISTS (SELECT 1
                      FROM transakcja t
                      WHERE (t.kupujacy = k.id AND t.sprzedajacy = i.id)
                         OR (t.kupujacy = i.id AND t.sprzedajacy = k.id)));
```
Też zwraca **2**.

**Przypadek brzegowy:** gdy w bazie jest **tylko jeden klient** (i brak transakcji), warunek „z każdym innym” jest spełniony w pusty sposób. Wersja z `NOT EXISTS` go zwraca, a wersja z `COUNT` zwraca pusty wynik, bo klient nie występuje w żadnej parze, więc nie ma grupy. Sprawdzone: po usunięciu wszystkich transakcji i klientów poza 1 wyniki to odpowiednio `1` i nic. Formalnie poprawna jest wersja z `NOT EXISTS`.

---

## Zadanie 8 (*). Klienci w 40% najaktywniejszych sprzedawców

> Wypisz id klientów, którzy mieszczą się w 40% najaktywniejszych sprzedawców (w rankingu wg łącznej kwoty sprzedaży).

**Pomysł:** liczymy łączną sprzedaż każdego klienta (jak w zadaniu 1), a potem dla każdego **jaką część wszystkich klientów stanowią ci, którzy sprzedali co najmniej tyle co on**. To dokładnie funkcja `CUME_DIST` przy sortowaniu malejącym. Bierzemy tych, u których ta część wynosi co najwyżej 40%.

```sql
WITH sprzedaz AS (
    SELECT k.id, COALESCE(SUM(t.kwota), 0) AS suma
    FROM klient k
    LEFT JOIN transakcja t ON t.sprzedajacy = k.id
    GROUP BY k.id
),
ranking AS (
    SELECT id, CUME_DIST() OVER (ORDER BY suma DESC) AS cd
    FROM sprzedaz
)
SELECT id
FROM ranking
WHERE cd <= 0.4
ORDER BY id;
```

**Wynik:** klienci **2, 4, 5, 7**.

**Ranking:**

| ID | SUMA | RANK | CUME_DIST | W 40%? |
|---:|---:|---:|---:|---|
| 4 | 11250 | 1 | 0.1 | ✔ |
| 5 | 4100 | 2 | 0.2 | ✔ |
| 2 | 3600 | 3 | 0.3 | ✔ |
| 7 | 3500 | 4 | 0.4 | ✔ (granica: `<=`) |
| 6 | 205 | 5 | 0.5 | ✘ |
| 3 | 100 | 6 | 0.6 | ✘ |
| 1, 8, 9, 10 | 0 | 7 | 1.0 | ✘ |

**Wersja bez ułamków** (`COUNT(*) OVER (ORDER BY …)` z domyślną ramą `RANGE` liczy wiersze z sumą **większą lub równą**, czyli to samo co `CUME_DIST · n`; porównanie przez mnożenie unika problemów z zaokrągleniem):
```sql
WITH sprzedaz AS (
    SELECT k.id, COALESCE(SUM(t.kwota), 0) AS suma
    FROM klient k
    LEFT JOIN transakcja t ON t.sprzedajacy = k.id
    GROUP BY k.id
)
SELECT id
FROM (
    SELECT id,
           COUNT(*) OVER (ORDER BY suma DESC) AS nie_gorszych,
           COUNT(*) OVER ()                   AS n
    FROM sprzedaz
)
WHERE 5 * nie_gorszych <= 2 * n
ORDER BY id;
```

**Wersja bez funkcji okienkowych** (podzapytanie skorelowane, ten sam wzorzec co suma prefiksowa złączeniem w lekcji 3):
```sql
WITH sprzedaz AS (
    SELECT k.id, COALESCE(SUM(t.kwota), 0) AS suma
    FROM klient k
    LEFT JOIN transakcja t ON t.sprzedajacy = k.id
    GROUP BY k.id
)
SELECT s.id
FROM sprzedaz s
WHERE 5 * (SELECT COUNT(*) FROM sprzedaz x WHERE x.suma >= s.suma)
      <= 2 * (SELECT COUNT(*) FROM sprzedaz)
ORDER BY s.id;
```
Obie dają **2, 4, 5, 7**.

**Wyjaśnienie i wnioski:**
- **40% czego?** Przyjąłem: 40% **wszystkich klientów** (10, więc 4 miejsca). Jeśli liczyć tylko tych, którzy coś sprzedali (`JOIN` zamiast `LEFT JOIN`, 6 osób), to 40% z 6 to 2,4 miejsca i wynik to tylko **4, 5** (`CUME_DIST` dla 2 wynosi wtedy 0,5). Obie interpretacje są do obrony, ale trzeba ją **jawnie zapisać w komentarzu**. Tu nie da się powiedzieć, którą przyjął prowadzący, bo brak rozwiązania wzorcowego.
- **Remisy na granicy.** Sprawdziłem wariant, w którym klient 6 dostaje dodatkową sprzedaż 3295, więc ma 3500 tak jak klient 7 (oboje na miejscach 4–5):
  - `CUME_DIST` daje im obojgu **0,5**, więc **oboje odpadają**. Wynik: 2, 4, 5 (3 osoby, mniej niż 40%).
  - `RANK() <= 0.4 * n` daje im obojgu rangę **4**, więc **oboje wchodzą**. Wynik: 2, 4, 5, 6, 7 (5 osób, więcej niż 40%).
  - `ROW_NUMBER() <= 0.4 * n` bierze dokładnie 4 osoby, ale **którą z dwóch, jest losowe**. Wynik niedeterministyczny.
  Żadna wersja nie jest „jedynie słuszna”. „Mieszczą się w 40%” najlepiej oddaje `CUME_DIST` (cała grupa remisu musi się zmieścić). Ważne, żeby świadomie wybrać i to opisać.
- **`NTILE(5)` i branie kubełków 1–2** działa tylko wtedy, gdy liczba klientów dzieli się przez 5, i rozcina remisy dowolnie. Tu daje ten sam wynik (4, 5, 2, 7), ale ogólnie jest najsłabszym wyborem.
- **`PERCENT_RANK`** liczy `(rank − 1) / (n − 1)`, czyli inną miarę (dla klienta 7 wynosi 0,33, a dla klienta 6 0,44). Warunek `PERCENT_RANK <= 0.4` dałby tu ten sam wynik, ale przy innych liczbach może dać o jedną osobę więcej.
- **Filtr na wyniku funkcji okienkowej jest poziom wyżej** (CTE `ranking` albo podzapytanie), bo w `WHERE` nie wolno używać funkcji okienkowych (`ORA-30483`).
- **Klienci bez sprzedaży** muszą być w rankingu (`LEFT JOIN` + `COALESCE`), jeśli liczymy procent od wszystkich klientów. Inaczej zmienia się mianownik.

---

## Najważniejsze wnioski z kolokwium

1. **Sprawdź dane przed pisaniem zapytań.** Cztery osoby bez sprzedaży, jedna bez zakupów i pary bez powtórzeń decydują o tym, które błędy dane wykryją, a które przejdą niezauważone.
2. **„Dla każdego klienta” oznacza `LEFT JOIN` od tabeli `Klient` + `COALESCE`** (zadania 1, 3, 8). Zwykły `JOIN` po cichu gubi wiersze, a bez `COALESCE` NULL ląduje na górze sortowania malejącego w Oracle.
3. **Grupuj po kluczu (`id`), a nie po imieniu i nazwisku.** Imiona i nazwiska się powtarzają.
4. **Pilnuj ról w tabeli z dwiema kolumnami tej samej encji.** „Kupił / wydał” to `kupujacy`, „sprzedał” to `sprzedajacy`, a „zawarł transakcję” to **obie** role (zadania 4, 5, 7).
5. **`UNION ALL` do liczenia, `UNION` do zbioru.** Zadanie 4 potrzebuje duplikatów (liczba transakcji), zadanie 5 nie (lista osób), a w zadaniu 7 `UNION` usuwa powtórzone pary.
6. **„Od ilu osób” to `COUNT(DISTINCT …)`, „ile transakcji” to `COUNT(*)`.** Klucz `(kupujacy, sprzedajacy, data)` pozwala na wiele transakcji tej samej pary.
7. **Pusty wynik na przykładowych danych niczego nie dowodzi.** Zadania 2 i 4 warto sprawdzić, dopisując kilka wierszy (np. w transakcji z `ROLLBACK`).
8. **Myśl o transakcji z samym sobą.** Schemat jej nie zabrania. Psuje liczenie udziału (zadanie 4) i liczenie partnerów (zadanie 7), jeśli się jej nie odfiltruje.
9. **„Z każdym” to dzielenie relacyjne:** `COUNT(różnych partnerów) = liczba wszystkich − 1` albo podwójne `NOT EXISTS`. Tylko druga wersja poprawnie obsługuje pusty przypadek.
10. **Rankingi procentowe wymagają decyzji o remisach i mianowniku.** `CUME_DIST` (remis wchodzi w całości albo wcale), `RANK` (remis na granicy wchodzi), `ROW_NUMBER` (losowo). Decyzję zapisz w komentarzu.
11. **Porównania procentów zapisuj przez mnożenie** (`5 * k <= 2 * n` zamiast `k / n <= 0.4`).
12. **Przy niejednoznacznej treści** (zadania 4, 6, 8) napisz jedną interpretację w zapytaniu, a drugą w komentarzu. Zasady kolokwium mówią, że zapytania mają działać dla dowolnych danych, a nie tylko dla przykładowych.
