---
title: "2012/13: Naukowcy"
parent: Kolokwia
nav_order: 12
---

# SQL (Oracle): kolokwium „Naukowcy” (2012/13), rozwiązania i wnioski

Rozwiązania 8 zadań z klasówki o naukowcach i ich doktorantach, z wynikami, wyjaśnieniem i pułapkami. Wyniki zostały sprawdzone przez wykonanie zapytań na danych z pliku `naukowcy2012.sql` (w PostgreSQL, zapytania tu podane są w składni Oracle). Przypadki brzegowe sprawdzono, dopisując na chwilę testowe wiersze (pokazane przy zadaniach 2 i 8).

Całe kolokwium dotyczy **jednej tabeli połączonej z samą sobą** (naukowiec – promotor). Prawie każde zadanie to self-join + grupowanie, a różnią się szczegółami: czy naukowiec bez doktorantów ma być w wyniku, co liczy `COUNT`, gdzie stoi warunek (`WHERE` czy `HAVING`).

| Zadanie | Główna technika |
|---|---|
| 1 | self-join `LEFT JOIN` + `AVG` (brak doktorantów → NULL) |
| 2 | „dla wszystkich” przez `NOT EXISTS` (prawda pusta) |
| 3 | `LEFT JOIN` + `SUM` + `NVL`, sortowanie z NULL-ami |
| 4 | `HAVING` z kolumną grupy, `COUNT(d.id)` vs `COUNT(*)` |
| 5 | filtr w `WHERE` vs warunek w `HAVING` (`MIN`), niejednoznaczna treść |
| 6 | `HAVING COUNT(*) >= 4 AND MAX(...) >= 4` („choć jeden”) |
| 7 | ranking: `ROW_NUMBER() OVER (ORDER BY … DESC, id)` albo self-join z liczeniem |
| 8 | liczenie warunkowe `COUNT(CASE …)` w grupie |

---

## 0. Dane i ich pułapki

### Schemat

- `naukowiec(id PK, imie, nazwisko, promotor → naukowiec, publikacje)`
- `imie`, `nazwisko`, `publikacje` są `NOT NULL`. **`promotor` może być NULL** (Kuratowski nie ma promotora).
- „Doktorant naukowca X” to wiersz `d` z `d.promotor = X.id`. Każde zadanie wymaga więc **złączenia tabeli z samą sobą** (`naukowiec n` jako promotor, `naukowiec d` jako doktorant).

> `set lin 120` to polecenie **SQL*Plus** (szerokość wydruku), a nie SQL. W innym narzędziu można je pominąć.

### Drzewo promotorów i to, co z niego wynika

```
1 Kuratowski (23)
├── 2 Mostowski (4)
│   ├── 4 Adamowicz (19)
│   ├── 5 Apt (32)
│   ├── 6 Guzicki (18)
│   │   └── 9 Zakrzewski (16)
│   ├── 7 Onyszkiewicz (0)
│   └── 8 Rasiowa (25)
│       ├── 10 Tiuryn (20)
│       └── 11 Niwinski (12)
└── 3 Ulam (20)
```

| ID | NAZWISKO | PUBLIKACJE | DOKTORANCI | PUBLIKACJE DOKTORANTÓW |
|---:|---|---:|---:|---|
| 1 | Kuratowski | 23 | 2 | 4, 20 (suma 24) |
| 2 | Mostowski | **4** | **5** | 19, 32, 18, **0**, 25 (suma 94) |
| 6 | Guzicki | 18 | 1 | 16 |
| 8 | Rasiowa | 25 | 2 | 20, 12 (suma 32) |
| 3, 4, 5, 7, 9, 10, 11 | (pozostali) | | **0** | – |

### Na co uważać

- **7 z 11 naukowców nie ma doktorantów.** Zwykły `JOIN` ich gubi. Trzeba przy każdym zadaniu zdecydować, czy mają być w wyniku („dla każdego naukowca” → tak, czyli `LEFT JOIN`).
- **Onyszkiewicz ma 0 publikacji i 0 doktorantów.** To jedyny wiersz, który psuje `COUNT(*)` zamiast `COUNT(d.id)` w zadaniu 4.
- **Mostowski ma 4 publikacje**, czyli dokładnie na granicy „co najmniej 4” (ważne w zadaniach 5–6), i jedynego doktoranta z zerem publikacji (Onyszkiewicz), co decyduje o zadaniach 2, 5 i 8.
- **Remisy w liczbie doktorantów:** Kuratowski i Rasiowa mają po 2, a siedmiu naukowców ma 0. W zadaniu 7 treść każe rozstrzygać remisy po `id`.
- **Remisy w zadaniu 3:** siedmiu naukowców ma sumę 0. Bez dodatkowego klucza sortowania ich kolejność jest przypadkowa.
- **Dane są tylko przykładem.** Zapytania mają działać dla dowolnych danych zgodnych ze schematem, np. dla naukowca z NULL-em w `promotor` i zerem publikacji (pułapka `NOT IN`, zadanie 2).

---

## Zadanie 1. Średnia liczba publikacji doktorantów

> Dla każdego naukowca (id, nazwisko) wypisz średnią liczbę publikacji jego doktorantów; posortuj po id.

**Pomysł:** self-join od strony promotora z `LEFT JOIN`, żeby zachować naukowców bez doktorantów, i `AVG` w grupie.

```sql
SELECT n.id, n.nazwisko, AVG(d.publikacje) AS srednia
FROM naukowiec n
LEFT JOIN naukowiec d ON d.promotor = n.id
GROUP BY n.id, n.nazwisko
ORDER BY n.id;
```

**Wynik (11 wierszy):**

| ID | NAZWISKO | SREDNIA |
|---:|---|---:|
| 1 | Kuratowski | 12 |
| 2 | Mostowski | 18.8 |
| 3 | Ulam | (NULL) |
| 4 | Adamowicz | (NULL) |
| 5 | Apt | (NULL) |
| 6 | Guzicki | 16 |
| 7 | Onyszkiewicz | (NULL) |
| 8 | Rasiowa | 16 |
| 9 | Zakrzewski | (NULL) |
| 10 | Tiuryn | (NULL) |
| 11 | Niwinski | (NULL) |

**Wyjaśnienie i wnioski:**
- **„Dla każdego naukowca” wymaga `LEFT JOIN`.** Przy zwykłym `JOIN` wynik ma tylko **4 wiersze** (1, 2, 6, 8).
- **NULL, a nie 0, jest tu poprawną odpowiedzią.** Średnia z pustego zbioru nie istnieje. Naukowiec bez doktorantów nie ma „średnio 0 publikacji doktorantów”.
- **Typowy błąd: `AVG(NVL(d.publikacje, 0))`.** Dla naukowców bez doktorantów daje 0 zamiast NULL. Dla pozostałych nic nie zmienia (kolumna jest `NOT NULL`), więc błąd widać tylko w „pustych” wierszach. Jeśli ktoś woli pokazać 0, powinien to napisać jako świadomą decyzję: `NVL(AVG(d.publikacje), 0)`, czyli `NVL` **na zewnątrz** agregatu.
- **Typowy błąd: `SUM(d.publikacje) / COUNT(*)`.** Dla naukowca bez doktorantów `COUNT(*) = 1` (wiersz z NULL-ami z `LEFT JOIN`), więc wynik to NULL / 1. Tu przypadkiem dobrze, ale `COUNT(*)` liczy wiersze, a nie doktorantów (zob. zadanie 4).
- Oracle wypisuje średnią w pełnej precyzji (`18.8`). PostgreSQL pokaże `18.8000000000000000`. W razie potrzeby `ROUND(AVG(...), 2)`.

**Wersja alternatywna:** podzapytanie skalarne. Daje identyczny wynik i od razu pokazuje, że brak doktorantów to NULL.
```sql
SELECT n.id, n.nazwisko,
       (SELECT AVG(d.publikacje) FROM naukowiec d WHERE d.promotor = n.id) AS srednia
FROM naukowiec n
ORDER BY n.id;
```

---

## Zadanie 2. Wszyscy doktoranci mają choć jedną publikację

> Wypisz naukowców (id, nazwisko), których wszyscy doktoranci mają choć jedną publikację; posortuj po id.

**Pomysł:** „wszyscy mają” = „**nie istnieje** doktorant bez publikacji”. To klasyczne zamienienie kwantyfikatora ogólnego na `NOT EXISTS` (lekcja o podzapytaniach).

```sql
SELECT n.id, n.nazwisko
FROM naukowiec n
WHERE NOT EXISTS (SELECT 1
                  FROM naukowiec d
                  WHERE d.promotor = n.id
                    AND d.publikacje = 0)
ORDER BY n.id;
```

**Wynik (10 wierszy):** wszyscy oprócz **Mostowskiego** (id 2), którego doktorant Onyszkiewicz ma 0 publikacji.

| ID | NAZWISKO |
|---:|---|
| 1 | Kuratowski |
| 3 | Ulam |
| 4 | Adamowicz |
| 5 | Apt |
| 6 | Guzicki |
| 7 | Onyszkiewicz |
| 8 | Rasiowa |
| 9 | Zakrzewski |
| 10 | Tiuryn |
| 11 | Niwinski |

**Wyjaśnienie i wnioski:**
- **Prawda pusta (vacuous truth).** Naukowiec bez doktorantów spełnia „wszyscy jego doktoranci mają publikację”, bo nie ma kontrprzykładu. Dlatego w wyniku jest 7 naukowców bez doktorantów. Tak samo rozumie to rozwiązanie wzorcowe.
- **Inna interpretacja:** jeśli „wszyscy doktoranci” zakłada, że jacyś istnieją, wynik to tylko **Kuratowski, Guzicki, Rasiowa** (3 wiersze):
  ```sql
  SELECT n.id, n.nazwisko
  FROM naukowiec n JOIN naukowiec d ON d.promotor = n.id
  GROUP BY n.id, n.nazwisko
  HAVING MIN(d.publikacje) > 0
  ORDER BY n.id;
  ```
  Na kolokwium warto napisać jednym zdaniem, którą interpretację się wybiera.
- **`publikacje = 0` jest bezpieczne, bo kolumna jest `NOT NULL`.** Gdyby mogła być NULL, warunek `d.publikacje = 0` nie złapałby doktoranta z nieznaną liczbą publikacji. Bezpieczniej byłoby wtedy pisać `NOT (d.publikacje >= 1)` w wersji „nie wiadomo = źle” albo `NVL(d.publikacje, 0) = 0`.
- **Pułapka `NOT IN`:**
  ```sql
  -- KRUCHE: działa tylko, dopóki żaden doktorant bez publikacji nie ma promotor = NULL
  SELECT id, nazwisko FROM naukowiec
  WHERE id NOT IN (SELECT promotor FROM naukowiec WHERE publikacje = 0);
  ```
  Na danych z pliku daje te same 10 wierszy. Po dopisaniu jednego naukowca `(14, 'Test', 'Sierota', NULL, 0)` (bez promotora, 0 publikacji) podzapytanie zwraca `{2, NULL}` i **wynik jest pusty** (sprawdzone: 0 wierszy). Wersja z `NOT EXISTS` zwraca wtedy 12 wierszy. Ten sam problem był w lekcji o podzapytaniach (departament 40).

---

## Zadanie 3. Sortowanie po łącznej liczbie publikacji doktorantów

> Posortuj [naukowców] według malejącej łącznej liczby publikacji ich doktorantów (wypisz id, nazwisko, łączną liczbę publikacji).

**Pomysł:** jak w zadaniu 1, tylko `SUM` zamiast `AVG`, a brak doktorantów zamieniamy na 0.

```sql
SELECT n.id, n.nazwisko, NVL(SUM(d.publikacje), 0) AS publ_doktorantow
FROM naukowiec n
LEFT JOIN naukowiec d ON d.promotor = n.id
GROUP BY n.id, n.nazwisko
ORDER BY publ_doktorantow DESC, n.id;
```

**Wynik (11 wierszy):**

| ID | NAZWISKO | PUBL_DOKTORANTOW |
|---:|---|---:|
| 2 | Mostowski | 94 |
| 8 | Rasiowa | 32 |
| 1 | Kuratowski | 24 |
| 6 | Guzicki | 16 |
| 3 | Ulam | 0 |
| 4 | Adamowicz | 0 |
| 5 | Apt | 0 |
| 7 | Onyszkiewicz | 0 |
| 9 | Zakrzewski | 0 |
| 10 | Tiuryn | 0 |
| 11 | Niwinski | 0 |

**Wyjaśnienie i wnioski:**
- **Tu 0 jest sensowne** (w przeciwieństwie do średniej z zadania 1): łączna liczba publikacji pustego zbioru to 0.
- **Najważniejsza pułapka: NULL-e przy sortowaniu malejącym.** W Oracle (i w PostgreSQL) NULL jest traktowany jak wartość **największa**, więc przy `DESC` domyślnie trafia **na początek** (`NULLS FIRST`). Bez `NVL` wynik zaczyna się od 7 naukowców bez doktorantów, a Mostowski z 94 jest dopiero ósmy (sprawdzone). Poprawki: `NVL(SUM(...), 0)` albo `ORDER BY ... DESC NULLS LAST`.
- **`NVL(SUM(x), 0)`, a nie `SUM(NVL(x, 0))`?** Obie wersje dają tu ten sam wynik. Rozwiązanie wzorcowe używa `SUM(NVL(d.publikacje, 0))`: dla naukowca bez doktorantów sumuje jeden wiersz z zerem. `NVL` na zewnątrz jest bardziej ogólny, bo działa też wtedy, gdy grupa jest pusta z innego powodu.
- **Remisy:** 7 wierszy z zerem. Treść nie mówi, jak je ułożyć, więc warto dodać `n.id` jako drugi klucz sortowania, żeby wynik był deterministyczny. Rozwiązanie wzorcowe tego nie robi (nie jest to błąd, ale kolejność zerowych wierszy jest wtedy przypadkowa).
- **Kontrola poprawności:** suma kolumny to 94 + 32 + 24 + 16 = **166**, czyli suma publikacji wszystkich, którzy mają promotora (wszyscy oprócz Kuratowskiego: 189 − 23 = 166). Każdy doktorant jest liczony dokładnie raz.

---

## Zadanie 4. Więcej doktorantów niż publikacji

> Wypisz naukowców (id, nazwisko), którzy mają więcej doktorantów niż publikacji.

**Pomysł:** policz doktorantów w grupie i porównaj w `HAVING` z własną liczbą publikacji naukowca. `n.publikacje` musi być w `GROUP BY`, żeby wolno było go użyć w `HAVING`.

```sql
SELECT n.id, n.nazwisko
FROM naukowiec n
LEFT JOIN naukowiec d ON d.promotor = n.id
GROUP BY n.id, n.nazwisko, n.publikacje
HAVING COUNT(d.id) > n.publikacje
ORDER BY n.id;
```

**Wynik:**

| ID | NAZWISKO |
|---:|---|
| 2 | Mostowski |

Mostowski ma 5 doktorantów i 4 publikacje.

**Wyjaśnienie i wnioski:**
- **`COUNT(d.id)`, a nie `COUNT(*)`!** Po `LEFT JOIN` naukowiec bez doktorantów ma jeden wiersz z NULL-ami po stronie `d`. `COUNT(*)` liczy go jako 1, a `COUNT(d.id)` jako 0.
  ```sql
  -- ŹLE: COUNT(*) liczy wiersze, a nie doktorantów
  ... HAVING COUNT(*) > n.publikacje
  ```
  Wynik: **Mostowski i Onyszkiewicz**. Onyszkiewicz ma 0 doktorantów i 0 publikacji, ale `COUNT(*) = 1 > 0`. To dokładnie ten jeden wiersz w danych, który ujawnia błąd.
- **Czy `LEFT JOIN` jest tu potrzebny?** Nie. Naukowiec bez doktorantów ma 0 doktorantów, a 0 > publikacje jest niemożliwe przy publikacjach ≥ 0. Zwykły `JOIN` z `COUNT(*)` jest więc tu **poprawny**. Błąd pojawia się dopiero przy połączeniu `LEFT JOIN` + `COUNT(*)`.
- **Złota zasada grupowania:** w `SELECT` i `HAVING` wolno używać tylko kolumn z `GROUP BY` i agregatów. Dlatego `n.publikacje` jest w `GROUP BY` (jest funkcyjnie zależne od `n.id`, ale Oracle tego nie wywnioskuje sam).

**Wersja alternatywna:** podzapytanie skalarne w `WHERE`, bez grupowania.
```sql
SELECT n.id, n.nazwisko
FROM naukowiec n
WHERE (SELECT COUNT(*) FROM naukowiec d WHERE d.promotor = n.id) > n.publikacje
ORDER BY n.id;
```
Tu `COUNT(*)` jest poprawny, bo liczy wiersze podzapytania, czyli faktycznych doktorantów (dla pustego zbioru 0). Wynik: Mostowski.

---

## Zadanie 5. Co najmniej 4 doktorantów, każdy z co najmniej 4 publikacjami

> Wypisz naukowców (id, nazwisko), którzy mają co najmniej 4 doktorantów, z których każdy ma co najmniej 4 publikacje.

**Treść jest niejednoznaczna.** Można ją czytać na dwa sposoby:
- **(A)** „ma co najmniej 4 doktorantów **takich, że** każdy ma ≥ 4 publikacje” (czyli co najmniej 4 „dobrych” doktorantów; inni mogą istnieć),
- **(B)** „ma co najmniej 4 doktorantów **i** każdy jego doktorant ma ≥ 4 publikacje”.

Na tych danych interpretacje dają **różne wyniki**, bo Mostowski ma 5 doktorantów, z których 4 mają ≥ 4 publikacje, a Onyszkiewicz ma 0.

**Interpretacja (A), zgodna z rozwiązaniem wzorcowym:** odfiltruj doktorantów w `WHERE`, policz resztę.

```sql
SELECT n.id, n.nazwisko
FROM naukowiec n
JOIN naukowiec d ON d.promotor = n.id
WHERE d.publikacje >= 4
GROUP BY n.id, n.nazwisko
HAVING COUNT(*) >= 4
ORDER BY n.id;
```

**Wynik (A):**

| ID | NAZWISKO |
|---:|---|
| 2 | Mostowski |

**Interpretacja (B):** wszystkich doktorantów zostaw w grupie, a „każdy” sprawdź przez minimum.

```sql
SELECT n.id, n.nazwisko
FROM naukowiec n
JOIN naukowiec d ON d.promotor = n.id
GROUP BY n.id, n.nazwisko
HAVING COUNT(*) >= 4
   AND MIN(d.publikacje) >= 4
ORDER BY n.id;
```

**Wynik (B): pusty** (0 wierszy). Mostowski odpada przez Onyszkiewicza (`MIN = 0`), a nikt inny nie ma 4 doktorantów.

**Zestawienie dla naukowców z doktorantami:**

| ID | Doktoranci | w tym ≥ 4 publ. | MIN publ. | MAX publ. |
|---:|---:|---:|---:|---:|
| 1 | 2 | 2 | 4 | 20 |
| 2 | **5** | **4** | **0** | 32 |
| 6 | 1 | 1 | 16 | 16 |
| 8 | 2 | 2 | 12 | 20 |

**Wyjaśnienie i wnioski:**
- **Gdzie stoi warunek, decyduje o znaczeniu.** Warunek w `WHERE` **usuwa doktorantów przed liczeniem** („licz tylko dobrych”). Warunek w `HAVING` (`MIN`) **ocenia całą grupę** („czy wszyscy są dobrzy”).
- **Uwaga do rozwiązania wzorcowego:** realizuje ono interpretację (A). Zestawienie z zadaniem 6 („co najmniej 4 doktorantów i choć jeden ma ≥ 4”) sugeruje, że autor mógł myśleć o parze „każdy / choć jeden” z wariantu (B). Na kolokwium warto napisać, którą interpretację się wybiera. Wersja (B) różni się od zadania 6 tylko `MIN` zamiast `MAX`.
- **Granica „co najmniej”:** `>=`. Kuratowski ma doktoranta (Mostowskiego) z **dokładnie 4** publikacjami. Przy `> 4` miałby tylko 1 „dobrego” doktoranta (bez wpływu na wynik, ale łatwo o pomyłkę).
- Zwykły `JOIN` wystarcza w obu wersjach: naukowiec bez doktorantów i tak nie ma ich co najmniej 4.

**Wersja (B) przez `NOT EXISTS`:**
```sql
SELECT n.id, n.nazwisko
FROM naukowiec n
WHERE (SELECT COUNT(*) FROM naukowiec d WHERE d.promotor = n.id) >= 4
  AND NOT EXISTS (SELECT 1 FROM naukowiec d
                  WHERE d.promotor = n.id AND d.publikacje < 4)
ORDER BY n.id;
```

---

## Zadanie 6. Co najmniej 4 doktorantów, choć jeden z co najmniej 4 publikacjami

> Wypisz naukowców (id, nazwisko), którzy mają co najmniej 4 doktorantów i których choć jeden doktorant ma co najmniej 4 publikacje.

**Pomysł:** dwa warunki na grupę: liczność i **maksimum**. „Choć jeden ma ≥ 4” ⇔ `MAX(publikacje) >= 4`.

```sql
SELECT n.id, n.nazwisko
FROM naukowiec n
JOIN naukowiec d ON d.promotor = n.id
GROUP BY n.id, n.nazwisko
HAVING COUNT(*) >= 4
   AND MAX(d.publikacje) >= 4
ORDER BY n.id;
```

**Wynik:**

| ID | NAZWISKO |
|---:|---|
| 2 | Mostowski |

**Wyjaśnienie i wnioski:**
- **Typowy błąd: filtr w `WHERE`.**
  ```sql
  -- ŹLE: liczy tylko doktorantów z >= 4 publikacjami
  ... WHERE d.publikacje >= 4 GROUP BY ... HAVING COUNT(*) >= 4
  ```
  To jest zapytanie z zadania 5 (A), a nie 6. Naukowiec z 4 doktorantami, z których tylko jeden ma ≥ 4 publikacje, powinien być w wyniku zadania 6, a to zapytanie go odrzuci. Na tych danych oba dają Mostowskiego, więc błąd nie wychodzi.
- **Para „każdy / choć jeden” = `MIN` / `MAX`** (albo `NOT EXISTS` / `EXISTS`). Warto to zapamiętać jako wzorzec.
- **Rozwiązanie wzorcowe jest poprawne** (to samo zapytanie, zapisane starym złączeniem przecinkiem w `FROM`).

**Wersja alternatywna:** liczenie warunkowe zamiast `MAX`.
```sql
HAVING COUNT(*) >= 4
   AND COUNT(CASE WHEN d.publikacje >= 4 THEN 1 END) >= 1
```

---

## Zadanie 7. Ranking według liczby doktorantów

> Dla każdego naukowca (id, nazwisko) podaj jego miejsce w rankingu według liczby doktorantów (przy równej liczbie doktorantów, posortuj po id); posortuj po id.

**Pomysł:** najpierw liczba doktorantów każdego naukowca (`LEFT JOIN` + `COUNT(d.id)`), potem numeracja funkcją okienkową z **dwoma** kluczami: liczba doktorantów malejąco, a przy remisie `id` rosnąco.

```sql
SELECT id, nazwisko, liczba_dokt,
       ROW_NUMBER() OVER (ORDER BY liczba_dokt DESC, id) AS miejsce
FROM (
    SELECT n.id, n.nazwisko, COUNT(d.id) AS liczba_dokt
    FROM naukowiec n
    LEFT JOIN naukowiec d ON d.promotor = n.id
    GROUP BY n.id, n.nazwisko
)
ORDER BY id;
```

**Wynik (11 wierszy):**

| ID | NAZWISKO | LICZBA_DOKT | MIEJSCE |
|---:|---|---:|---:|
| 1 | Kuratowski | 2 | 2 |
| 2 | Mostowski | 5 | 1 |
| 3 | Ulam | 0 | 5 |
| 4 | Adamowicz | 0 | 6 |
| 5 | Apt | 0 | 7 |
| 6 | Guzicki | 1 | 4 |
| 7 | Onyszkiewicz | 0 | 8 |
| 8 | Rasiowa | 2 | 3 |
| 9 | Zakrzewski | 0 | 9 |
| 10 | Tiuryn | 0 | 10 |
| 11 | Niwinski | 0 | 11 |

(Kolumna `LICZBA_DOKT` dodana dla wyjaśnienia.)

**Wyjaśnienie i wnioski:**
- **`ROW_NUMBER`, a nie `RANK`.** Treść każe remisy rozstrzygać po `id`, więc miejsca mają być **różne** (1–11). `RANK() OVER (ORDER BY liczba_dokt DESC)` daje Kuratowskiemu i Rasiowej po **2**, a wszystkim bez doktorantów **5** (sprawdzone). Po dodaniu `id` do `ORDER BY` w oknie `RANK` dałby to samo co `ROW_NUMBER`, bo pary `(liczba, id)` są unikalne.
- **Sortowanie w oknie a sortowanie wyniku są niezależne.** Ranking liczy się po `liczba_dokt DESC, id`, a wynik wypisujemy po `id`. Zewnętrzne `ORDER BY id` jest konieczne.
- **`LEFT JOIN` + `COUNT(d.id)`:** naukowcy bez doktorantów też muszą dostać miejsce (5–11). `COUNT(*)` dałby im 1 doktoranta, czyli remis z Guzickim i błędne miejsca.
- **W Oracle podzapytanie w `FROM` nie wymaga aliasu** (w PostgreSQL wymaga, np. `) t`).

**Wersja bez funkcji okienkowych (rozwiązanie wzorcowe):** miejsce = liczba naukowców, którzy są **przed** danym naukowcem albo są nim samym.
```sql
WITH ile AS (
    SELECT n.id, n.nazwisko, COUNT(d.id) AS dokt
    FROM naukowiec n
    LEFT JOIN naukowiec d ON d.promotor = n.id
    GROUP BY n.id, n.nazwisko
)
SELECT a.id, a.nazwisko, COUNT(*) AS miejsce
FROM ile a
JOIN ile b ON b.dokt > a.dokt
           OR (b.dokt = a.dokt AND b.id <= a.id)
GROUP BY a.id, a.nazwisko
ORDER BY a.id;
```
Wynik identyczny (sprawdzone). Warunek `b.id <= a.id` (z równością) sprawia, że naukowiec liczy sam siebie, więc pierwszy ma miejsce 1, a nie 0. Rozwiązanie wzorcowe pisze to samo podzapytanie dwa razy. `WITH` usuwa powtórzenie. Funkcje rankingowe (`ROW_NUMBER`, `RANK`, `DENSE_RANK`) i ich zachowanie przy remisach omawia lekcja o grupowaniu i funkcjach okienkowych.

---

## Zadanie 8. Doktoranci z publikacjami u naukowców z co najmniej 2 doktorantami

> Dla każdego naukowca (id, nazwisko), który miał co najmniej 2 doktorantów, wypisz ilu ma doktorantów z co najmniej jedną publikacją; posortuj po id.

**Pomysł:** w jednej grupie dwa liczniki. `COUNT(*)` (wszyscy doktoranci) sprawdza warunek w `HAVING`, a liczenie warunkowe daje wynik.

```sql
SELECT n.id, n.nazwisko,
       COUNT(CASE WHEN d.publikacje >= 1 THEN 1 END) AS z_publikacjami
FROM naukowiec n
JOIN naukowiec d ON d.promotor = n.id
GROUP BY n.id, n.nazwisko
HAVING COUNT(*) >= 2
ORDER BY n.id;
```

**Wynik:**

| ID | NAZWISKO | Z_PUBLIKACJAMI |
|---:|---|---:|
| 1 | Kuratowski | 2 |
| 2 | Mostowski | 4 |
| 8 | Rasiowa | 2 |

Mostowski ma 5 doktorantów, ale Onyszkiewicz (0 publikacji) się nie liczy.

**Wyjaśnienie i wnioski:**
- **Typowy błąd: filtr „ma publikację” w `WHERE`.**
  ```sql
  -- ŹLE: WHERE usuwa doktorantów bez publikacji PRZED sprawdzeniem "co najmniej 2"
  SELECT n.id, n.nazwisko, COUNT(*)
  FROM naukowiec n JOIN naukowiec d ON d.promotor = n.id
  WHERE d.publikacje >= 1
  GROUP BY n.id, n.nazwisko
  HAVING COUNT(*) >= 2;
  ```
  Na danych z pliku daje **ten sam wynik**, więc błąd jest niewidoczny. Sprawdzone na danych testowych: po dopisaniu Ulamowi dwóch doktorantów, `(12, 'Test', 'Zerowy', 3, 0)` i `(13, 'Test', 'Piatka', 3, 5)`, poprawne zapytanie zwraca dodatkowo **Ulama z wynikiem 1**, a błędne go **gubi** (po filtrze zostaje mu 1 doktorant). Naukowiec z dwoma doktorantami bez publikacji powinien mieć wynik 0, a w błędnej wersji w ogóle go nie ma.
- **Liczenie warunkowe:** `CASE` bez `ELSE` daje NULL, a `COUNT` pomija NULL-e. Równoważnie: `SUM(CASE WHEN d.publikacje >= 1 THEN 1 ELSE 0 END)`.
- **„miał” vs „ma”:** treść miesza czasy, ale tabela nie przechowuje historii, więc oba słowa znaczą to samo: liczba wierszy z `promotor = n.id`.
- **Rozwiązanie wzorcowe** robi to samo w dwóch krokach: podzapytanie z naukowcami mającymi > 1 doktoranta, potem `LEFT JOIN` z doktorantami mającymi ≥ 1 publikację i `COUNT(dokt.id)`. Jest poprawne (na danych testowych też daje Ulama z 1), tylko dłuższe. `LEFT JOIN` jest tam kluczowy: przy zwykłym `JOIN` naukowiec z samymi „zerowymi” doktorantami by zniknął.

---

## Najważniejsze wnioski z kolokwium

1. **Self-join to podstawa całego kolokwium:** `naukowiec n JOIN naukowiec d ON d.promotor = n.id`. Trzeba pilnować, która kopia tabeli jest promotorem, a która doktorantem.
2. **„Dla każdego naukowca” = `LEFT JOIN`.** 7 z 11 naukowców nie ma doktorantów i zwykły `JOIN` ich gubi (zadania 1, 3, 7).
3. **Po `LEFT JOIN` licz `COUNT(d.id)`, a nie `COUNT(*)`.** `COUNT(*)` liczy wiersz z NULL-ami jako 1 (Onyszkiewicz w zadaniu 4, miejsca w zadaniu 7).
4. **Pusty zbiór: `AVG` → NULL (i tak powinno zostać), `SUM` → NULL (zwykle zamieniamy na 0).** `NVL` dawaj świadomie i najlepiej na zewnątrz agregatu.
5. **NULL przy `ORDER BY … DESC` jest na początku** w Oracle. Bez `NVL` albo `NULLS LAST` naukowcy bez doktorantów wygrywają ranking sum (zadanie 3).
6. **„Wszyscy” to `NOT EXISTS` (kontrprzykładu) albo `MIN` w `HAVING`, a „choć jeden” to `EXISTS` albo `MAX`.** Przy „wszyscy” trzeba zdecydować, co z pustym zbiorem (prawda pusta w zadaniu 2).
7. **`WHERE` filtruje wiersze przed grupowaniem, `HAVING` ocenia całą grupę.** Przeniesienie warunku z jednego do drugiego zmienia znaczenie (zadania 5, 6, 8). Na danych z pliku często daje to samo, więc błąd trzeba wykrywać myśleniem albo własnym przykładem.
8. **Unikaj `NOT IN` z podzapytaniem po kolumnie, która może być NULL** (`promotor`). Jeden NULL daje pusty wynik.
9. **Ranking z rozstrzyganiem remisów = `ROW_NUMBER() OVER (ORDER BY klucz DESC, id)`.** Bez funkcji okienkowych: miejsce = liczba „lepszych lub równych” (self-join + `COUNT`).
10. **Dodawaj klucz rozstrzygający remisy przy sortowaniu** (`…, id`), żeby wynik był deterministyczny.
11. **Niejednoznaczną treść (zadanie 5) nazwij i rozwiąż jawnie.** Napisz, którą interpretację wybierasz; najlepiej pokaż, czym różnią się zapytania.
12. **Kolumny `NOT NULL` upraszczają warunki** (`publikacje = 0`), ale zapytania mają działać „dla dowolnych danych zgodnych z definicją tabel”, więc warto sprawdzić, które kolumny mogą być NULL (`promotor`).
