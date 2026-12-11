---
title: "2015/16: Wybory"
parent: Kolokwia
nav_order: 9
---

# SQL (Oracle): kolokwium „Wybory” (2015/16), rozwiązania i wnioski

Rozwiązania 7 zadań z kolokwium o wynikach wyborów (kandydaci, lokale wyborcze, głosy), z wynikami, wyjaśnieniem i pułapkami. Wyniki zostały sprawdzone przez wykonanie zapytań na podanych danych. Przypadki brzegowe (których w danych nie ma) sprawdzono na danych zmienionych w transakcji wycofanej `ROLLBACK`-iem.

Kolokwium dotyczy głównie grupowania i złączeń zewnętrznych, a na końcu funkcji okienkowych:

| Zadanie | Główna technika |
|---|---|
| 1 | `COUNT(DISTINCT …)` + `GROUP BY` |
| 2 | `LEFT JOIN` + `NVL(SUM(…), 0)`, sortowanie po agregacie |
| 3 | `GROUP BY` + `HAVING COUNT(DISTINCT komitet) > 1` albo self-join |
| 4 | „brakujące pary”: iloczyn lokal × kandydat + `NOT EXISTS` / `MINUS` |
| 5 | agregacja dwupoziomowa (suma w lokalu, potem `MIN`/`MAX` w okręgu) |
| 6 | `SUM … OVER (PARTITION BY okreg)`, dzielenie z `NULLIF` |
| 7 | `RANK() OVER (PARTITION BY … ORDER BY … DESC)` albo self-join z `COUNT` |

---

## 0. Dane i ich pułapki

### Schemat

- `kandydat(id PK, imie, nazwisko, komitet, okreg)`: wszystkie kolumny `NOT NULL`
- `lokal(id PK, okreg)`
- `wynik(gdzie, na_kogo → kandydat, ile)`: **bez klucza głównego**

Czego brakuje w definicji:
- **`wynik.gdzie` nie jest kluczem obcym** do `lokal`. Wynik może wskazywać na nieistniejący lokal.
- **`wynik.na_kogo` może być NULL** (ma `REFERENCES`, ale nie ma `NOT NULL`).
- **Brak klucza `(gdzie, na_kogo)`**, więc ten sam kandydat może mieć w jednym lokalu kilka wierszy.
- **Nic nie wymusza, że kandydat i lokal są w tym samym okręgu.** Okręg nie jest osobną tabelą, to tylko napis powtarzany w `kandydat` i `lokal`.

> `set lin 120` to polecenie **SQL*Plus** (szerokość wydruku), a nie SQL.

### Okręgi w danych

| OKRĘG | LOKALE | KANDYDACI (id) | GŁOSY RAZEM |
|---|---|---|---:|
| Polnoc | 1, 2 | 1, 2 (Lewica), 11, 12 (Centrum) | 801 |
| Poludnie | 3, 4 | 3 (Lewica), 6, **7** (Prawica), 13 (Centrum) | 1500 |
| Wschod | 5 | 8, 9, 10 (Prawica), 15 (Centrum) | 950 |
| Zachod | 6, 7, 8 | 4, 5 (Lewica), 14 (Centrum) | 1492 |

### Na co uważać

- **Celina Brunatna (id 7, Poludnie) nie ma żadnego wiersza w `wynik`.** Zwykły `JOIN wynik` ją gubi (zadania 2, 6, 7). To też jedyna przyczyna wyniku zadania 4.
- **Ta sama para (imię, nazwisko) w jednym okręgu:** Anna Rozowa (Polnoc: Lewica i Centrum) i Marian Porzadny (Poludnie: Prawica i Centrum). Zadanie 3.
- **Głosy równe 0** (Bankster w lokalu 1, Zagraniczny w lokalu 8) to co innego niż **brak wiersza**. Wiersz z zerem znaczy „lokal przekazał wynik”.
- **Remis:** we Wschodzie Czarny i Liberal mają po **200** głosów (zadanie 7).
- **Dwie drogi do okręgu głosu:** przez `lokal.okreg` (gdzie oddano głos) albo przez `kandydat.okreg` (na kogo). Na tych danych dają to samo, ale schemat tego nie gwarantuje.

---

## Zadanie 1. W ilu okręgach komitet miał kandydatów

> Dla każdego komitetu wypisz, w ilu okręgach miał kandydatów.

**Pomysł:** grupujemy po komitecie i liczymy **różne** okręgi.

```sql
SELECT komitet, COUNT(DISTINCT okreg) AS okregi
FROM kandydat
GROUP BY komitet
ORDER BY komitet;
```

**Wynik:**

| KOMITET | OKREGI |
|---|---:|
| Centrum | 4 |
| Lewica | 3 |
| Prawica | 2 |

**Wyjaśnienie i wnioski:**
- **`DISTINCT` jest konieczny.** Lewica ma dwóch kandydatów w Polnocy i dwóch w Zachodzie. `COUNT(okreg)` (albo `COUNT(*)`) liczy kandydatów, a nie okręgi, i daje **5, 5, 5**, czyli błędny wynik dla każdego komitetu.
- Komitet bez kandydatów w ogóle nie istnieje w danych (nie ma tabeli komitetów), więc nie ma tu przypadku „0 okręgów”.

---

## Zadanie 2. Kandydaci według sumy głosów

> Posortuj kandydatów względem malejącej sumarycznej liczby uzyskanych głosów (wypisz dane kandydata i liczbę głosów).

**Pomysł:** `LEFT JOIN` z `wynik`, żeby nie zgubić kandydatów bez głosów, i `NVL(SUM(…), 0)`.

```sql
SELECT k.id, k.imie, k.nazwisko, k.komitet, k.okreg,
       NVL(SUM(w.ile), 0) AS glosy
FROM kandydat k
LEFT JOIN wynik w ON w.na_kogo = k.id
GROUP BY k.id, k.imie, k.nazwisko, k.komitet, k.okreg
ORDER BY glosy DESC;
```

**Wynik (15 wierszy):**

| ID | IMIE | NAZWISKO | KOMITET | OKREG | GLOSY |
|---:|---|---|---|---|---:|
| 5 | Katarzyna | Malorolna | Lewica | Zachod | 1000 |
| 3 | Janosik | Zboj | Lewica | Poludnie | 850 |
| 1 | Jan | Czerwony | Lewica | Polnoc | 450 |
| 4 | Damian | Prekariusz | Lewica | Zachod | 450 |
| 8 | Janusz | Polak | Prawica | Wschod | 450 |
| 13 | Marian | Porzadny | Centrum | Poludnie | 350 |
| 6 | Marian | Porzadny | Prawica | Poludnie | 300 |
| 9 | Zawisza | Czarny | Prawica | Wschod | 200 |
| 12 | Anna | Rozowa | Centrum | Polnoc | 200 |
| 15 | Antoni | Liberal | Centrum | Wschod | 200 |
| 2 | Anna | Rozowa | Lewica | Polnoc | 150 |
| 10 | Adam | Konserwa | Prawica | Wschod | 100 |
| 14 | Helmut | Zagraniczny | Centrum | Zachod | 42 |
| 11 | Cezary | Bankster | Centrum | Polnoc | 1 |
| 7 | Celina | Brunatna | Prawica | Poludnie | **0** |

(Kolejność w obrębie remisów 450 i 200 jest dowolna.)

**Wyjaśnienie i wnioski:**
- **`LEFT JOIN` + `NVL`:** przy zwykłym `JOIN` wynik ma **14** wierszy, bo znika Brunatna. Sam `LEFT JOIN` bez `NVL` dałby jej `NULL`, a w Oracle **`NULL` przy `ORDER BY … DESC` trafia na początek** listy. Brunatna byłaby wtedy „pierwsza”.
- **Grupowanie po `k.id`**, a nie po imieniu i nazwisku. Dwie Anny Rozowe to różne osoby (id 2 i 12). Grupowanie po `(imie, nazwisko)` zsumowałoby im głosy (350).
- Pozostałe kolumny (`imie`, `nazwisko`, …) muszą być w `GROUP BY`, żeby można je było wypisać (zasada grupowania z lekcji 3). Alternatywa: zsumować w podzapytaniu po `na_kogo` i dołączyć do `kandydat` przez `LEFT JOIN`.
- **Kontrola:** suma kolumny `GLOSY` to **4743**, tyle co `SUM(ile)` z całej tabeli `wynik`.

---

## Zadanie 3. Te same imię i nazwisko w okręgu, różne komitety

> Wypisz wszystkie pary (imię, nazwisko), które powtarzają się w ramach jednego okręgu wyborczego wśród kandydatów różnych komitetów.

**Pomysł:** grupa = (okręg, imię, nazwisko). Para „powtarza się wśród różnych komitetów”, gdy w grupie są **co najmniej dwa różne komitety**.

```sql
SELECT DISTINCT imie, nazwisko
FROM kandydat
GROUP BY okreg, imie, nazwisko
HAVING COUNT(DISTINCT komitet) > 1;
```

**Wynik:**

| IMIE | NAZWISKO |
|---|---|
| Anna | Rozowa |
| Marian | Porzadny |

(Po dopisaniu `okreg` do `SELECT`: Anna Rozowa w Polnocy, Marian Porzadny w Poludniu.)

**Wersja alternatywna: self-join.**
```sql
SELECT DISTINCT a.imie, a.nazwisko
FROM kandydat a
JOIN kandydat b ON  a.okreg    = b.okreg
                AND a.imie     = b.imie
                AND a.nazwisko = b.nazwisko
                AND a.komitet <> b.komitet;
```
Wynik ten sam. Warunek `a.komitet <> b.komitet` od razu wyklucza parę wiersza z samym sobą (bo `a = b` ma ten sam komitet).

**Wyjaśnienie i wnioski:**
- **`DISTINCT` w `SELECT`:** ta sama para może się powtarzać w kilku okręgach. Grupujemy po okręgu, a wypisujemy bez niego, więc bez `DISTINCT` para pojawiłaby się kilka razy.
- **Uwaga do rozwiązania wzorcowego:** wzorcowe ma `HAVING count(id) > 1`, czyli **nie sprawdza, że komitety są różne**. Po dodaniu kandydata 16 = Jan Czerwony, Lewica, Polnoc (drugi Jan Czerwony **w tym samym komitecie**) wzorcowe zwraca 3 pary (także Jana Czerwonego), a poprawne nadal 2. Na oryginalnych danych oba dają to samo, bo oba duplikaty są z różnych komitetów.
- **Typowy błąd: `GROUP BY imie, nazwisko` bez okręgu.** Wtedy liczą się też tacy sami kandydaci z **różnych** okręgów, a treść mówi o powtórzeniu w ramach jednego okręgu.
- **Typowy błąd w self-joinie: `a.id <> b.id` zamiast `a.komitet <> b.komitet`.** Ma tę samą wadę co rozwiązanie wzorcowe.

---

## Zadanie 4. Okręgi z brakującymi wynikami

> Wypisz okręgi, w których nie wszystkie lokale przekazały wyniki wszystkich kandydatów.

**Pomysł:** w każdym okręgu **każdy lokal** powinien mieć wynik **każdego kandydata** tego okręgu. Budujemy wszystkie oczekiwane pary (lokal, kandydat) przez złączenie po okręgu i szukamy par, których nie ma w `wynik`.

```sql
SELECT DISTINCT l.okreg
FROM lokal l
JOIN kandydat k ON k.okreg = l.okreg
WHERE NOT EXISTS (SELECT 1
                  FROM wynik w
                  WHERE w.gdzie = l.id AND w.na_kogo = k.id)
ORDER BY l.okreg;
```

**Wynik:**

| OKREG |
|---|
| Poludnie |

Brakujące pary to (lokal 3, Brunatna) i (lokal 4, Brunatna). Wszystkie pozostałe 27 par (z 29 oczekiwanych) ma wiersz w `wynik`, także z zerem głosów.

**Wersja alternatywna: różnica zbiorów (`MINUS`).**
```sql
SELECT DISTINCT okreg FROM (
    SELECT l.id, k.id AS kid, l.okreg
    FROM lokal l JOIN kandydat k ON k.okreg = l.okreg
  MINUS
    SELECT l.id, w.na_kogo, l.okreg
    FROM wynik w JOIN lokal l ON l.id = w.gdzie
);
```
(W Postgresie `EXCEPT` zamiast `MINUS`.)

**Wersja alternatywna: liczenie.**
```sql
SELECT l.okreg
FROM lokal l
JOIN kandydat k ON k.okreg = l.okreg
LEFT JOIN (SELECT DISTINCT gdzie, na_kogo FROM wynik) w
       ON w.gdzie = l.id AND w.na_kogo = k.id
GROUP BY l.okreg
HAVING COUNT(w.na_kogo) < COUNT(*);
```
`DISTINCT` w podzapytaniu jest potrzebny, bo `wynik` nie ma klucza: dwa wiersze dla tej samej pary podbiłyby licznik i mogłyby „zatkać” brak innej pary.

**Wyjaśnienie i wnioski:**
- **„Nie wszystkie X mają Y” to szukanie brakującej pary** w iloczynie oczekiwanych par. To ten sam wzorzec co „departament, w którym nikt nie pracuje” z lekcji 2, tylko o jeden wymiar więcej.
- **Wynik z zerem głosów to przekazany wynik.** Nie wolno pisać warunku typu `ile = 0` ani `ile > 0`.
- **Uwaga do rozwiązania wzorcowego: `NOT IN` i NULL.** Wzorcowe ma `WHERE kandydat.id NOT IN (SELECT na_kogo FROM wynik WHERE gdzie = lokal.id)`. Kolumna `na_kogo` **dopuszcza NULL**. Jeśli w lokalu jest choć jeden wiersz z `na_kogo = NULL`, to `x NOT IN (…, NULL)` daje UNKNOWN dla każdego kandydata i lokal nigdy nie zostanie uznany za niekompletny. Po dodaniu wierszy `(3, NULL, 5)` i `(4, NULL, 5)` wzorcowe zwraca **pusty wynik**, a `NOT EXISTS` nadal zwraca Poludnie. Poprawka: `NOT EXISTS` albo `… WHERE gdzie = lokal.id AND na_kogo IS NOT NULL`.
- **Przypadki brzegowe:**
  - Okręg z kandydatami, ale bez lokali (albo z lokalami bez kandydatów) nie ma żadnej oczekiwanej pary, więc nie trafia do wyniku. To zgodne z treścią: „nie wszystkie lokale” nie jest wtedy prawdą.
  - Lokal, który nie przekazał **niczego**, też jest wykryty, bo wszystkie jego pary są brakujące.

---

## Zadanie 5. Minimalna i maksymalna liczba głosów w lokalu

> Dla każdego okręgu wypisz minimalną i maksymalną łączną liczbę głosów oddanych w lokalach tego okręgu.

**Pomysł:** agregacja **na dwóch poziomach**. Najpierw suma głosów w **każdym lokalu**, potem `MIN` i `MAX` tych sum w okręgu.

```sql
SELECT okreg, MIN(razem) AS min_glosow, MAX(razem) AS max_glosow
FROM (SELECT l.id, l.okreg, NVL(SUM(w.ile), 0) AS razem
      FROM lokal l
      LEFT JOIN wynik w ON w.gdzie = l.id
      GROUP BY l.id, l.okreg)
GROUP BY okreg
ORDER BY okreg;
```

**Wynik:**

| OKREG | MIN_GLOSOW | MAX_GLOSOW |
|---|---:|---:|
| Polnoc | 301 | 500 |
| Poludnie | 700 | 800 |
| Wschod | 950 | 950 |
| Zachod | 350 | 702 |

Sumy w lokalach: 1 → 500, 2 → 301, 3 → 800, 4 → 700, 5 → 950, 6 → 702, 7 → 440, 8 → 350. Wschod ma jeden lokal, więc min = max.

**Wyjaśnienie i wnioski:**
- **„Łączna liczba głosów w lokalu” to suma po wszystkich kandydatach w tym lokalu.** Typowy błąd to `MIN(ile)`/`MAX(ile)` bez podzapytania: zwraca najmniejszy i największy **pojedynczy wynik kandydata** (np. Polnoc: 0 i 300) zamiast sum lokali.
- **Funkcji agregujących nie da się zagnieździć bez podzapytania** w standardowym SQL (`MIN(SUM(ile))` z dwoma poziomami grupowania). W Oracle `MIN(SUM(ile))` jest dozwolone, ale tylko jako jedna wartość dla całego zapytania, nie per okręg. Dlatego podzapytanie.
- **Lokal bez wyników: 0 czy pominąć?** Rozwiązanie wzorcowe ma `LEFT JOIN`, ale bez `NVL`, więc lokal bez wyników ma sumę NULL, a `MIN` i `MAX` ignorują NULL-e. Po dodaniu pustego lokalu 9 we Wschodzie wzorcowe zwraca dla Wschodu nadal 950–950, a wersja z `NVL` zwraca **0–950**. Obie interpretacje da się obronić („nikt nie głosował” vs „wyniku nie ma”). Warto ją zapisać w komentarzu. **Uwaga do rozwiązania wzorcowego:** samo `LEFT JOIN` bez `NVL` niczego nie zmienia w porównaniu ze zwykłym `JOIN` (poza okręgiem, w którym **żaden** lokal nie ma wyników: dostaje wtedy wiersz z NULL-ami).
- Grupujemy po `l.id`, a nie po `l.okreg`, na wewnętrznym poziomie. To lokal jest jednostką, dla której liczymy sumę.

---

## Zadanie 6. Procent głosów w okręgu

> Posortuj kandydatów względem procentu głosów uzyskanych w ramach ich okręgu (wypisz dane kandydata i procent głosów).

**Pomysł:** suma głosów kandydata (jak w zadaniu 2), a obok suma głosów **w jego okręgu** liczona funkcją okienkową `SUM … OVER (PARTITION BY okreg)`. Bez dodatkowych złączeń.

```sql
SELECT id, imie, nazwisko, komitet, okreg, glosy,
       ROUND(100 * glosy / NULLIF(SUM(glosy) OVER (PARTITION BY okreg), 0), 2) AS procent
FROM (SELECT k.id, k.imie, k.nazwisko, k.komitet, k.okreg,
             NVL(SUM(w.ile), 0) AS glosy
      FROM kandydat k
      LEFT JOIN wynik w ON w.na_kogo = k.id
      GROUP BY k.id, k.imie, k.nazwisko, k.komitet, k.okreg)
ORDER BY procent DESC NULLS LAST;
```

**Wynik (15 wierszy):**

| ID | IMIE | NAZWISKO | KOMITET | OKREG | GLOSY | PROCENT |
|---:|---|---|---|---|---:|---:|
| 5 | Katarzyna | Malorolna | Lewica | Zachod | 1000 | 67.02 |
| 3 | Janosik | Zboj | Lewica | Poludnie | 850 | 56.67 |
| 1 | Jan | Czerwony | Lewica | Polnoc | 450 | 56.18 |
| 8 | Janusz | Polak | Prawica | Wschod | 450 | 47.37 |
| 4 | Damian | Prekariusz | Lewica | Zachod | 450 | 30.16 |
| 12 | Anna | Rozowa | Centrum | Polnoc | 200 | 24.97 |
| 13 | Marian | Porzadny | Centrum | Poludnie | 350 | 23.33 |
| 9 | Zawisza | Czarny | Prawica | Wschod | 200 | 21.05 |
| 15 | Antoni | Liberal | Centrum | Wschod | 200 | 21.05 |
| 6 | Marian | Porzadny | Prawica | Poludnie | 300 | 20.00 |
| 2 | Anna | Rozowa | Lewica | Polnoc | 150 | 18.73 |
| 10 | Adam | Konserwa | Prawica | Wschod | 100 | 10.53 |
| 14 | Helmut | Zagraniczny | Centrum | Zachod | 42 | 2.82 |
| 11 | Cezary | Bankster | Centrum | Polnoc | 1 | 0.12 |
| 7 | Celina | Brunatna | Prawica | Poludnie | 0 | 0.00 |

**Kontrola poprawności:** procenty w każdym okręgu sumują się do 100 (np. Polnoc: 56.18 + 24.97 + 18.73 + 0.12 = 100.00). Kolejność różni się od zadania 2: Polak (450 głosów) jest dopiero czwarty, za Czerwonym (też 450), bo Wschod ma więcej głosów (950) niż Polnoc (801).

**Wersja alternatywna (bez funkcji okienkowych):** sumy okręgów w osobnym podzapytaniu.
```sql
SELECT k.id, k.imie, k.nazwisko, k.komitet, k.okreg,
       ROUND(100 * NVL(kw.glosy, 0) / NULLIF(o.glosy, 0), 2) AS procent
FROM kandydat k
LEFT JOIN (SELECT na_kogo, SUM(ile) AS glosy FROM wynik GROUP BY na_kogo) kw
       ON kw.na_kogo = k.id
LEFT JOIN (SELECT k2.okreg, SUM(w.ile) AS glosy
           FROM wynik w JOIN kandydat k2 ON k2.id = w.na_kogo
           GROUP BY k2.okreg) o
       ON o.okreg = k.okreg
ORDER BY procent DESC NULLS LAST;
```

**Wyjaśnienie i wnioski:**
- **Najpierw agregacja per kandydat, potem okno.** `SUM(glosy) OVER (PARTITION BY okreg)` działa na wierszach już zgrupowanych po kandydacie, więc sumuje głosy całego okręgu. W jednym `SELECT` można też napisać `SUM(SUM(w.ile)) OVER (PARTITION BY k.okreg)` (okno nad agregatem), ale podzapytanie jest czytelniejsze.
- **Uwaga do rozwiązania wzorcowego:**
  - Łączy `kandydat` z sumami kandydatów **złączeniem wewnętrznym**, więc **gubi Brunatną** (14 wierszy zamiast 15). Kandydat z 0 głosami ma 0%, a nie „nie istnieje”.
  - Dzieli bez zabezpieczenia: w okręgu, w którym wszyscy mają 0 głosów, dostajemy **błąd dzielenia przez zero** (`ORA-01476`; sprawdzone na dodanym okręgu z jednym wynikiem 0). `NULLIF(mianownik, 0)` zamienia go w NULL i procent wychodzi NULL.
  - Sortuje po ułamku bez `100 *`, co jest poprawne (ta sama kolejność), ale czytelniej sortować po aliasie `procent`.
- **Dzielenie:** w Oracle `NUMBER / NUMBER` jest dzieleniem dokładnym. W bazach z typem całkowitym (np. Postgres z `INTEGER`) `100 * 1 / 801` dałoby 0. Mnożenie przez 100 **przed** dzieleniem trochę pomaga, ale nie rozwiązuje problemu.
- **`NULLS LAST`:** w Oracle przy `DESC` NULL-e są domyślnie **na początku**. Bez `NULLS LAST` kandydaci z okręgów bez głosów byliby na górze listy.
- **Okręg głosu:** tu liczymy go z `kandydat.okreg`, a wzorcowe z `lokal.okreg`. Przy spójnych danych to to samo. Gdyby wynik wskazywał lokal z innego okręgu niż kandydat (schemat na to pozwala), procenty w okręgu przestałyby się sumować do 100 w jednej z wersji.

---

## Zadanie 7. Pozycja w rankingu okręgu z remisami

> Dla każdego kandydata podaj jego pozycję rankingową w ramach jego okręgu, uwzględniając remisy. Na przykład, jeśli Abacki dostał 10 głosów, a Babacki, Cabacki i Dabacki po 8, to Abacki ma pozycję 1, a pozostali 2. Posortować po okręgach, pozycji rankingowej i nazwisku.

**Pomysł:** `RANK()` w partycji okręgu, malejąco po liczbie głosów.

```sql
SELECT id, imie, nazwisko, komitet, okreg, glosy,
       RANK() OVER (PARTITION BY okreg ORDER BY glosy DESC) AS pozycja
FROM (SELECT k.id, k.imie, k.nazwisko, k.komitet, k.okreg,
             NVL(SUM(w.ile), 0) AS glosy
      FROM kandydat k
      LEFT JOIN wynik w ON w.na_kogo = k.id
      GROUP BY k.id, k.imie, k.nazwisko, k.komitet, k.okreg)
ORDER BY okreg, pozycja, nazwisko;
```

**Wynik (15 wierszy):**

| OKREG | POZYCJA | NAZWISKO | IMIE | KOMITET | GLOSY |
|---|---:|---|---|---|---:|
| Polnoc | 1 | Czerwony | Jan | Lewica | 450 |
| Polnoc | 2 | Rozowa | Anna | Centrum | 200 |
| Polnoc | 3 | Rozowa | Anna | Lewica | 150 |
| Polnoc | 4 | Bankster | Cezary | Centrum | 1 |
| Poludnie | 1 | Zboj | Janosik | Lewica | 850 |
| Poludnie | 2 | Porzadny | Marian | Centrum | 350 |
| Poludnie | 3 | Porzadny | Marian | Prawica | 300 |
| Poludnie | 4 | Brunatna | Celina | Prawica | 0 |
| Wschod | 1 | Polak | Janusz | Prawica | 450 |
| Wschod | **2** | Czarny | Zawisza | Prawica | 200 |
| Wschod | **2** | Liberal | Antoni | Centrum | 200 |
| Wschod | **4** | Konserwa | Adam | Prawica | 100 |
| Zachod | 1 | Malorolna | Katarzyna | Lewica | 1000 |
| Zachod | 2 | Prekariusz | Damian | Lewica | 450 |
| Zachod | 3 | Zagraniczny | Helmut | Centrum | 42 |

**Wersja bez funkcji okienkowych (jak w rozwiązaniu wzorcowym):** pozycja = 1 + liczba kandydatów z tego okręgu, którzy mają **ściśle więcej** głosów.
```sql
WITH kw AS (
    SELECT k.id, k.imie, k.nazwisko, k.komitet, k.okreg, NVL(SUM(w.ile), 0) AS glosy
    FROM kandydat k LEFT JOIN wynik w ON w.na_kogo = k.id
    GROUP BY k.id, k.imie, k.nazwisko, k.komitet, k.okreg
)
SELECT g.id, g.imie, g.nazwisko, g.komitet, g.okreg,
       (SELECT COUNT(*) FROM kw l
        WHERE l.okreg = g.okreg AND l.glosy > g.glosy) + 1 AS pozycja
FROM kw g
ORDER BY g.okreg, pozycja, g.nazwisko;
```
Rozwiązanie wzorcowe robi to samo self-joinem z warunkiem `gorszy.ile < lepszy.ile OR gorszy.id = lepszy.id` (para „z samym sobą” daje to `+ 1`). Daje identyczny wynik jak `RANK()` (sprawdzone).

**Wyjaśnienie i wnioski:**
- **`RANK` czy `DENSE_RANK`?** Przykład z treści (1, 2, 2, 2) pasuje do obu. Różnią się **po remisie**: we Wschodzie Konserwa ma u `RANK` pozycję **4**, a u `DENSE_RANK` pozycję **3**. Klasyczna pozycja w rankingu („ilu jest przede mną + 1”) to `RANK`, i tak liczy też rozwiązanie wzorcowe. Warto zaznaczyć wybór w komentarzu.
- **`ROW_NUMBER` jest tu błędem:** nadałby Czarnemu i Liberalowi pozycje 2 i 3 w dowolnej kolejności, czyli nie uwzględniłby remisu.
- **Brunatna (0 głosów) musi być w rankingu** (ostatnia w Poludniu), stąd znowu `LEFT JOIN` + `NVL`. Bez `NVL` jej `NULL` przy `ORDER BY glosy DESC` byłby w Oracle traktowany jako największy i dostałaby pozycję **1**.
- **Dwie Anny Rozowe mają różne pozycje** (2 i 3), bo to różni kandydaci (grupowanie po `id`).
- Sortowanie po aliasie `pozycja` jest dozwolone w `ORDER BY`, ale filtrowanie po nim w `WHERE` już nie (wymaga zapytania zewnętrznego).

---

## Najważniejsze wnioski z kolokwium

1. **Sprawdź, kogo brakuje w danych.** Kandydatka bez żadnego wyniku (Brunatna) decyduje o wyniku zadania 4 i znika z zadań 2, 6 i 7 przy zwykłym `JOIN`.
2. **„Wypisz kandydatów …” znaczy wszystkich kandydatów:** `LEFT JOIN` od `kandydat` + `NVL(SUM(…), 0)`. W Oracle NULL przy `DESC` ląduje na początku, więc brak `NVL` psuje też sortowanie i ranking.
3. **Grupuj po kluczu (`id`), a nie po nazwie.** Dwie Anny Rozowe to dwie osoby.
4. **`COUNT(DISTINCT …)` liczy różne wartości, `COUNT(…)` liczy wiersze** (zadanie 1: 4/3/2 zamiast 5/5/5; zadanie 3: różne komitety, a nie „więcej niż jeden kandydat”).
5. **Czytaj każde słowo treści:** „wśród kandydatów **różnych komitetów**” to warunek, który rozwiązanie wzorcowe pomija.
6. **„Nie wszystkie X mają Y” to szukanie brakującej pary** w iloczynie oczekiwanych par: `NOT EXISTS` albo `MINUS`.
7. **`NOT IN` z podzapytaniem po kolumnie dopuszczającej NULL to pułapka:** jeden NULL i warunek nigdy nie jest prawdziwy. Bezpieczniej `NOT EXISTS`.
8. **Agregat agregatu wymaga dwóch poziomów:** najpierw suma per lokal, potem `MIN`/`MAX` per okręg (zadanie 5).
9. **Udział w grupie to `x / SUM(x) OVER (PARTITION BY grupa)`**, z `NULLIF(…, 0)` przeciw dzieleniu przez zero i z kontrolą, że udziały sumują się do 100%.
10. **Ranking z remisami to `RANK()`** (albo „1 + liczba lepszych”). `DENSE_RANK` różni się po remisie, `ROW_NUMBER` remisów nie uwzględnia.
11. **Brak kluczy w `wynik`** (brak PK, `gdzie` bez FK, `na_kogo` może być NULL) to sygnał, żeby pisać zapytania odporne na duplikaty i NULL-e. Treść wprost mówi, że zapytania mają działać **dla dowolnych danych** zgodnych z definicją tabel.
