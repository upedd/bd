---
title: "Zapytania rekurencyjne"
nav_order: 5
---

# SQL (Oracle): zapytania rekurencyjne (CONNECT BY i rekurencyjne WITH)

Notatki do lekcji o rekurencji „w Oracle'u i gdzie indziej”. Zawierają rozwiązania zadań 1 i 2.

> **Założenie:** baza jest świeżo zbudowana skryptem `demobld.sql`, bez zmian z poprzednich lekcji. Wyniki podaję dla tych danych.

---

## 0. Hierarchia pracowników

Kolumna `MGR` wskazuje na `EMPNO` przełożonego, więc tabela `EMP` zapisuje **drzewo**. Zwykłe złączenie (self-join) sięga tylko o jeden poziom: pracownik i jego bezpośredni szef. Do „wszystkich, niekoniecznie bezpośrednich podwładnych” potrzebna jest rekurencja.

```
KING 7839 (dz. 10, 5000)
├── JONES 7566 (dz. 20, 2975)
│   ├── SCOTT 7788 (dz. 20, 3000)
│   │   └── ADAMS 7876 (dz. 20, 1100)
│   └── FORD 7902 (dz. 20, 3000)
│       └── SMITH 7369 (dz. 20, 800)
├── BLAKE 7698 (dz. 30, 2850)
│   ├── ALLEN 7499 (SALESMAN, 1600)
│   ├── WARD 7521 (SALESMAN, 1250)
│   ├── MARTIN 7654 (SALESMAN, 1250)
│   ├── TURNER 7844 (SALESMAN, 1500)
│   └── JAMES 7900 (CLERK, 950)
└── CLARK 7782 (dz. 10, 2450)
    └── MILLER 7934 (dz. 10, 1300)
```

Drzewo ma 4 poziomy. Liście to SMITH, ADAMS, ALLEN, WARD, MARTIN, TURNER, JAMES i MILLER.

---

## 1. CONNECT BY: zapytania hierarchiczne (składnia Oracle)

```sql
SELECT empno, ename, PRIOR ename AS mgr_ename, LEVEL
FROM emp
START WITH mgr IS NULL
CONNECT BY PRIOR empno = mgr;
```

| Element | Znaczenie |
|---|---|
| `START WITH warunek` | od których wierszy zaczynają się drzewa (korzenie) |
| `CONNECT BY warunek` | jak połączyć wiersz-**ojca** z wierszem-**synem** |
| `PRIOR kolumna` | kolumna wiersza **ojca**; kolumna bez `PRIOR` należy do **syna** |
| `LEVEL` | głębokość wiersza w drzewie (korzeń ma 1) |
| `NOCYCLE` | (`CONNECT BY NOCYCLE …`) nie przerywaj zapytania, gdy dane zawierają cykl |

`PRIOR empno = mgr` czytamy: „syn to wiersz, którego `mgr` jest równy `empno` ojca”, czyli schodzimy w dół, od szefa do podwładnych.

Wynik (14 wierszy, fragment):

| EMPNO | ENAME | MGR_ENAME | LEVEL |
|---:|---|---|---:|
| 7839 | KING  | *(NULL)* | 1 |
| 7566 | JONES | KING  | 2 |
| 7788 | SCOTT | JONES | 3 |
| 7876 | ADAMS | SCOTT | 4 |
| 7902 | FORD  | JONES | 3 |
| 7369 | SMITH | FORD  | 4 |
| 7698 | BLAKE | KING  | 2 |
| … | … | … | … |

### Kolejność wierszy

- Oracle zwraca wiersze w porządku **w głąb (DFS, pre-order)**: ojciec, potem całe jego poddrzewo, potem następne rodzeństwo. Dzięki temu wynik da się wypisać jako drzewo.
- Kolejność **rodzeństwa** (np. JONES, BLAKE, CLARK) jest nieokreślona. Ustala ją `ORDER SIBLINGS BY kolumna`.
- **Zwykłe `ORDER BY` niszczy strukturę drzewa**, bo sortuje wszystkie wiersze naraz. W zapytaniach hierarchicznych do sortowania używamy `ORDER SIBLINGS BY`.

### Pseudokolumny i funkcje hierarchiczne

| Nazwa | Co zwraca | Przykład dla ADAMS-a (od KINGA) |
|---|---|---|
| `LEVEL` | głębokość | 4 |
| `PRIOR kol` | wartość z wiersza ojca | `PRIOR ename` = SCOTT |
| `CONNECT_BY_ROOT kol` | wartość z **korzenia** gałęzi | `CONNECT_BY_ROOT ename` = KING |
| `SYS_CONNECT_BY_PATH(kol, 'sep')` | cała ścieżka od korzenia | `/KING/JONES/SCOTT/ADAMS` |
| `CONNECT_BY_ISLEAF` | 1, gdy wiersz jest liściem | 1 |
| `CONNECT_BY_ISCYCLE` | 1, gdy syn tworzy cykl (tylko z `NOCYCLE`) | 0 |

```sql
SELECT ename, CONNECT_BY_ROOT ename AS menago
FROM emp
START WITH job = 'MANAGER'
CONNECT BY PRIOR empno = mgr;
```

Każdy kierownik (JONES, BLAKE, CLARK) jest korzeniem własnego drzewa. Wynik ma 13 wierszy: 5 w drzewie JONES-a, 6 w drzewie BLAKE-a i 2 w drzewie CLARK-a. **Korzeń też jest w wyniku**, np. JONES ze swoim `menago` = JONES.

### Kolejność wykonywania zapytania hierarchicznego

```
FROM / złączenia  →  START WITH + CONNECT BY (budowa drzewa)  →  WHERE  →  GROUP BY  →  HAVING  →  SELECT  →  ORDER BY
```

Składniowo `WHERE` stoi przed `START WITH`, ale **jest wykonywany po zbudowaniu drzewa**. Dlatego w `WHERE` można używać `LEVEL`, `PRIOR` i `CONNECT_BY_ROOT`.

### WHERE czy CONNECT BY? (najważniejsza różnica)

- Warunek w **`WHERE`** usuwa z wyniku **pojedyncze wiersze**. Ich potomkowie **zostają**, bo drzewo zbudowano wcześniej.
- Warunek dopisany do **`CONNECT BY`** **przycina gałąź**. Jeśli wiersz nie spełnia warunku, nie zostaje dołączony, więc jego potomkowie też nie są odwiedzani.

Przykład jest w zadaniu 1.2.

### Cykle

W `EMP` nie ma cykli, ale gdyby np. KING dostał szefa SMITH-a (`UPDATE emp SET mgr = 7369 WHERE ename = 'KING'`), to:
- `CONNECT BY PRIOR empno = mgr` bez `NOCYCLE` zgłosi błąd **`ORA-01436: CONNECT BY loop in user data`**,
- z `CONNECT BY NOCYCLE` zapytanie się wykona, a `CONNECT_BY_ISCYCLE = 1` wskaże wiersz, na którym cykl przerwano,
- **`START WITH mgr IS NULL` nie znajdzie żadnego korzenia** (nikt nie ma pustego `mgr`), więc wynik będzie pusty. W grafie z cyklem pojęcie „szefa wszystkich szefów” przestaje mieć sens.

### Sztuczka: generowanie wierszy

```sql
SELECT SUM(LEVEL) FROM dual CONNECT BY LEVEL <= 100;   -- 5050
```

`CONNECT BY` bez `PRIOR` łączy jedyny wiersz `DUAL` „sam ze sobą” tak długo, jak warunek jest prawdziwy. Daje to liczby 1–100. To popularny sposób na generowanie ciągów liczb lub dat w Oracle.

---

## 2. Zadanie 1: rozwiązania przez CONNECT BY

### 1.1. Wszyscy podwładni KINGA bez niego

```sql
SELECT ename, LEVEL
FROM emp
WHERE LEVEL > 1
START WITH ename = 'KING'
CONNECT BY PRIOR empno = mgr;
```

Wersja alternatywna: zacząć od bezpośrednich podwładnych.
```sql
SELECT ename
FROM emp
START WITH mgr = (SELECT empno FROM emp WHERE ename = 'KING')
CONNECT BY PRIOR empno = mgr;
```

Wynik: **13 pracowników**, czyli wszyscy oprócz KINGA: JONES, SCOTT, ADAMS, FORD, SMITH, BLAKE, ALLEN, WARD, MARTIN, TURNER, JAMES, CLARK, MILLER.

**Wnioski:**
- `WHERE LEVEL > 1` usuwa korzeń. Działa, bo `WHERE` jest sprawdzany **po** zbudowaniu drzewa.
- `WHERE ename <> 'KING'` dałoby tu ten sam wynik, ale `LEVEL > 1` jest ogólniejsze. Działa dla dowolnego korzenia i nie usunie przypadkowo innej osoby o tym samym nazwisku w poddrzewie.
- Wynik obejmuje wszystkich poza KINGIEM, bo KING jest jedynym korzeniem drzewa. Dla innego szefa, np. JONES-a, dostalibyśmy tylko jego poddrzewo: SCOTT, ADAMS, FORD, SMITH.

### 1.2. Podwładni KINGA bez BLAKE-a i jego podwładnych

```sql
SELECT ename, LEVEL
FROM emp
WHERE LEVEL > 1
START WITH ename = 'KING'
CONNECT BY PRIOR empno = mgr AND ename <> 'BLAKE';
```

Wynik: **JONES, SCOTT, ADAMS, FORD, SMITH, CLARK, MILLER** (7 osób).

**Wnioski:**
- Warunek `ename <> 'BLAKE'` w `CONNECT BY` dotyczy **syna** (brak `PRIOR`). BLAKE nie zostaje dołączony do KINGA, więc jego poddrzewo (ALLEN, WARD, MARTIN, TURNER, JAMES) **w ogóle nie jest odwiedzane**.
- Ten sam warunek w `WHERE`:
  ```sql
  ... WHERE LEVEL > 1 AND ename <> 'BLAKE' START WITH ... CONNECT BY PRIOR empno = mgr;
  ```
  daje **12 osób**. Znika tylko BLAKE, a jego pięciu podwładnych zostaje, bo drzewo zbudowano przed filtrowaniem.
- Warunek w `CONNECT BY` **nie dotyczy korzenia**, bo korzenie wybiera `START WITH`. Gdybyśmy zaczęli od BLAKE-a, warunek by go nie usunął.

### 1.3. Pracownicy, którzy mają „pod sobą” SALESMAN-a

Najprościej **iść w górę** od sprzedawców, czyli przesunąć `PRIOR` na drugą stronę:

```sql
SELECT DISTINCT ename
FROM emp
WHERE LEVEL > 1
START WITH job = 'SALESMAN'
CONNECT BY PRIOR mgr = empno;
```

Wynik: **BLAKE, KING**.

Wersja „w dół” (każdy pracownik jest korzeniem; szukamy korzeni, pod którymi jest sprzedawca):
```sql
SELECT DISTINCT CONNECT_BY_ROOT ename AS szef
FROM emp
WHERE job = 'SALESMAN' AND LEVEL > 1
CONNECT BY PRIOR empno = mgr;
```

**Wnioski:**
- **Kierunek przechodzenia zależy od tego, po której stronie stoi `PRIOR`.**
  - `PRIOR empno = mgr`: syn ma `mgr` równe `empno` ojca, więc idziemy **w dół** (do podwładnych).
  - `PRIOR mgr = empno`: syn ma `empno` równe `mgr` ojca, więc idziemy **w górę** (do przełożonych).
- `DISTINCT` jest konieczne. Każdy z 4 sprzedawców ma tę samą ścieżkę w górę (BLAKE, KING), więc bez niego dostalibyśmy 8 wierszy.
- `LEVEL > 1` usuwa samych sprzedawców (korzenie). Inaczej w wyniku znaleźliby się ALLEN, WARD i inni, którzy nie mają sprzedawcy *pod sobą*.
- Wersja „w górę” jest wydajniejsza: zaczyna od 4 wierszy i przechodzi po jednej ścieżce. Wersja „w dół” buduje drzewo od każdego z 14 pracowników.
- Gdy brak `START WITH`, **każdy wiersz jest korzeniem** (zobacz też 1.4).

### 1.4. Suma zarobków każdego pracownika i jego podwładnych

Pomysł: niech **każdy pracownik będzie korzeniem** (brak `START WITH`). Wtedy jego drzewo zawiera dokładnie jego samego i wszystkich podwładnych. Sumujemy pensje w każdym drzewie.

```sql
SELECT root_ename AS ename, SUM(sal) AS suma
FROM (
    SELECT CONNECT_BY_ROOT empno AS root_empno,
           CONNECT_BY_ROOT ename AS root_ename,
           sal
    FROM emp
    CONNECT BY PRIOR empno = mgr
)
GROUP BY root_empno, root_ename
ORDER BY suma DESC;
```

Wersja z podzapytaniem skorelowanym:
```sql
SELECT e.ename,
       (SELECT SUM(s.sal) FROM emp s
        START WITH s.empno = e.empno
        CONNECT BY PRIOR s.empno = s.mgr) AS suma
FROM emp e;
```

Wynik:

| ENAME | SUMA |
|---|---:|
| KING   | 29025 |
| JONES  | 10875 |
| BLAKE  | 9400  |
| SCOTT  | 4100  |
| FORD   | 3800  |
| CLARK  | 3750  |
| ALLEN  | 1600  |
| MILLER | 1300  |
| TURNER | 1500  |
| WARD   | 1250  |
| MARTIN | 1250  |
| ADAMS  | 1100  |
| JAMES  | 950   |
| SMITH  | 800   |

(Wiersze o równej sumie mogą się ułożyć w innej kolejności.)

Przykłady: FORD = 3000 + 800 (SMITH), SCOTT = 3000 + 1100 (ADAMS), JONES = 2975 + 4100 + 3800.

**Wnioski:**
- **Kontrola poprawności:** KING ma 29 025, czyli sumę wszystkich pensji. JONES ma 10 875, czyli sumę działu 20, a BLAKE 9 400, czyli sumę działu 30. Wynika to stąd, że ich poddrzewa pokrywają się z działami. Liście mają po prostu własną pensję.
- Bez `START WITH` każdy pracownik pojawia się w wyniku podzapytania **raz dla każdego swojego przodka i raz jako korzeń**. Na przykład ADAMS pojawia się 4 razy: w drzewach KINGA, JONES-a, SCOTT-a i własnym. Podzapytanie zwraca 1 + 3·2 + 8·3 + 2·4 = **39 wierszy**. Przy dużych hierarchiach to sporo pracy.
- Grupujemy po `root_empno`, a nie tylko po nazwisku, bo nazwiska mogą się powtarzać.
- Pseudokolumny (`CONNECT_BY_ROOT`, `LEVEL`) najbezpieczniej najpierw nazwać w podzapytaniu, a dopiero potem grupować po nich w zapytaniu zewnętrznym.

### 1.5. Drzewo z wcięciami

```sql
SELECT LPAD(' ', 2 * (LEVEL - 1)) || ename AS drzewo
FROM emp
START WITH ename = 'KING'
CONNECT BY PRIOR empno = mgr
ORDER SIBLINGS BY empno;
```

Wersja z samym `LPAD`, która dopełnia nazwisko spacjami z lewej do długości „nazwisko + wcięcie”:
```sql
SELECT LPAD(ename, LENGTH(ename) + 2 * (LEVEL - 1), ' ') AS drzewo
FROM emp
START WITH ename = 'KING'
CONNECT BY PRIOR empno = mgr
ORDER SIBLINGS BY empno;
```

Wynik:
```
KING
  JONES
    SCOTT
      ADAMS
    FORD
      SMITH
  BLAKE
    ALLEN
    WARD
    MARTIN
    TURNER
    JAMES
  CLARK
    MILLER
```

**Wnioski:**
- Wcięcie to `2 * (LEVEL - 1)` spacji, czyli 0 dla korzenia, 2 dla poziomu 2 itd.
- `LPAD(napis, długość, znak)` dopełnia napis z lewej do podanej długości. **Uwaga:** `LPAD(' ', 0)` zwraca w Oracle **NULL** (napis o długości 0 to NULL), ale `NULL || 'KING'` daje `'KING'`, więc pierwsza wersja działa poprawnie.
- **Kolejność jak w treści zadania** (JONES przed BLAKE-iem, SCOTT przed FORD-em) daje `ORDER SIBLINGS BY empno`. `ORDER SIBLINGS BY ename` dałoby kolejność alfabetyczną (BLAKE, CLARK, JONES). Zwykłe `ORDER BY` rozbiłoby drzewo.
- Niektóre narzędzia ucinają spacje na początku wiersza przy wyświetlaniu. Wtedy zamiast spacji można wstawić np. `'. '` albo użyć `SYS_CONNECT_BY_PATH(ename, '/')`, co da wynik w stylu `/KING/JONES/SCOTT`.

---

## 3. Rekurencyjne WITH (standard SQL)

### Składnia w Oracle

```sql
WITH nazwa (aliasy_kolumn) AS (
    zapytanie_inicjujące          -- tzw. anchor member
  UNION ALL
    zapytanie_poszerzające        -- tzw. recursive member; używa 'nazwa' dokładnie raz
)
zapytanie_korzystające_z_nazwa;
```

- W Oracle **nie pisze się słowa `RECURSIVE`**. To, że `WITH` jest rekurencyjne, wynika z odwołania do samego siebie. W PostgreSQL, MySQL 8 i SQLite pisze się `WITH RECURSIVE`, a w SQL Server samo `WITH`. Sam mechanizm jest standardem SQL i działa w większości baz, w przeciwieństwie do `CONNECT BY`, który jest specyficzny dla Oracle.
- W Oracle **lista aliasów kolumn** po nazwie jest w rekurencyjnym `WITH` **obowiązkowa**.
- Części łączy się **wyłącznie przez `UNION ALL`**. Zwykły `UNION` (z usuwaniem duplikatów) nie jest dozwolony.
- W zapytaniu poszerzającym nie wolno używać m.in. funkcji agregujących, `DISTINCT` ani `GROUP BY`. Odwołanie do `nazwa` może wystąpić tylko raz.

### Jak to jest wyliczane

1. Wynik zapytania inicjującego to **pierwsza porcja** wierszy.
2. Zapytanie poszerzające jest wykonywane, a jako `nazwa` widzi **tylko ostatnią porcję**. Wynik staje się nową porcją.
3. Krok 2 powtarza się, dopóki zapytanie poszerzające coś zwraca.
4. Wynikiem `WITH` jest **suma (`UNION ALL`) wszystkich porcji**.

Przykład: suma liczb od 1 do 100.
```sql
WITH t (liczba) AS (
    SELECT 1 FROM dual
  UNION ALL
    SELECT liczba + 1 FROM t WHERE liczba < 100
)
SELECT SUM(liczba) FROM t;     -- 5050
```
Kolejne porcje to {1}, {2}, {3}, …, {100}. Ze 100 zapytanie poszerzające nic nie zwraca (`100 < 100` jest fałszem), więc wyliczanie się kończy.

**Zagadka z lekcji: co się stanie, jeśli zapytanie inicjujące zwróci dwie kopie wiersza (1)?**
```sql
WITH t (liczba) AS (
    SELECT 1 FROM dual UNION ALL SELECT 1 FROM dual
  UNION ALL
    SELECT liczba + 1 FROM t WHERE liczba < 100
)
SELECT SUM(liczba) FROM t;     -- 10100
```
Każda porcja zawiera **dwie kopie**: {1, 1}, {2, 2}, …, {100, 100}. Każdy wiersz porcji osobno generuje następnika, a `UNION ALL` nie usuwa duplikatów (zwykłego `UNION` nie wolno tu użyć). Wynik to **2 × 5050 = 10100**. Ogólniej: **duplikaty w rekurencji się propagują**. Przy rozgałęzionych danych, gdzie do tego samego wiersza prowadzi kilka dróg, liczba duplikatów może rosnąć bardzo szybko.

### Przykład: podwładni KINGA razem z nim

```sql
WITH sub (empno, ename) AS (
    SELECT empno, ename FROM emp WHERE ename = 'KING'
  UNION ALL
    SELECT emp.empno, emp.ename FROM emp, sub WHERE emp.mgr = sub.empno
)
SELECT * FROM sub;
```

Porcje to: {KING}, potem {JONES, BLAKE, CLARK}, potem {SCOTT, FORD, ALLEN, WARD, MARTIN, TURNER, JAMES, MILLER}, potem {ADAMS, SMITH}, potem pusto. Łącznie **14 wierszy**. Każda porcja to kolejny poziom drzewa. Odpowiada to `START WITH ename = 'KING' CONNECT BY PRIOR empno = mgr`.

**Kolejność wyniku nie jest gwarantowana.** Zwykle wychodzi „poziomami” (wszerz), a nie w głąb jak w `CONNECT BY`. Do sterowania kolejnością Oracle ma klauzulę `SEARCH` (zadanie 2.2, punkt 1.5).

### Nieskończona rekurencja

```sql
WITH t (liczba) AS (SELECT 1 FROM dual UNION ALL SELECT liczba + 1 FROM t)
SELECT SUM(liczba) FROM t;                 -- Oracle zgłasza błąd
```
```sql
WITH t (liczba) AS (SELECT 1 FROM dual UNION ALL SELECT liczba + 1 FROM t WHERE liczba > 0)
SELECT SUM(liczba) FROM t;                 -- Oracle wykonuje „bez końca”
```

**Wniosek:** wykrywanie nieskończonej rekurencji w Oracle jest **heurystyczne**. Warunek `liczba > 0` wygląda jak warunek stopu, ale nigdy nie staje się fałszywy. Za zakończenie rekurencji **odpowiada piszący zapytanie**: warunek w zapytaniu poszerzającym musi w końcu przestać być spełniany.

### Domknięcie przechodnie grafu

Domknięcie przechodnie to wszystkie pary (u, v), dla których istnieje ścieżka z u do v.

```sql
CREATE TABLE e (src NUMBER, tgt NUMBER);
INSERT INTO e VALUES (1, 2);
INSERT INTO e VALUES (2, 3);

WITH path (src, tgt) AS (
    SELECT src, tgt FROM e
  UNION ALL
    SELECT path.src, e.tgt FROM path, e WHERE path.tgt = e.src
)
SELECT * FROM path;
```

Wynik: **(1,2), (2,3), (1,3)**. Pierwsza porcja to krawędzie. Druga porcja dokłada (1,3), czyli ścieżkę (1,2) przedłużoną krawędzią (2,3). Trzecia porcja jest pusta.

Po dodaniu `(3, 2)` graf ma cykl 2 → 3 → 2. Rekurencja przedłużałaby ścieżki w nieskończoność: (1,2) → (1,3) → (1,2) → … Oracle to wykrywa i zgłasza **`ORA-32044: cycle detected while executing recursive WITH query`**.

Poprawne domknięcie dla krawędzi (1,2), (2,3), (3,2) to **(1,2), (1,3), (2,2), (2,3), (3,2), (3,3)**, czyli 6 par.

**Ręczny warunek stopu (licznik kroków):**
```sql
WITH path (src, tgt, step) AS (
    SELECT src, tgt, 1 FROM e
  UNION ALL
    SELECT path.src, e.tgt, step + 1 FROM path, e WHERE path.tgt = e.src AND step < 5
)
SELECT DISTINCT src, tgt FROM path;
```
Wynik jest poprawny dla tego grafu, ale stała 5 jest w ogólności błędna. Dla grafu z dłuższymi ścieżkami część par zostałaby pominięta.

### Klauzula CYCLE

```sql
WITH path (src, tgt) AS (
    SELECT src, tgt FROM e
  UNION ALL
    SELECT path.src, e.tgt FROM path, e WHERE path.tgt = e.src
) CYCLE src, tgt SET cycle_found TO 1 DEFAULT 0
SELECT * FROM path;
```

- `CYCLE kolumny` wskazuje, po których kolumnach rozpoznawać powtórzenie.
- Dla każdego nowego wiersza Oracle sprawdza, czy ma on takie same wartości tych kolumn jak **któryś z jego przodków**, czyli wierszy, z których został wyprowadzony.
- Jeśli tak, wiersz dostaje `cycle_found = 1`, **zostaje zwrócony, ale nie jest dalej rozwijany**. W przeciwnym razie dostaje 0.
- Dzięki temu obliczenie zawsze się kończy.
- W dokumentacji Oracle wartości po `TO` i `DEFAULT` są **jednoznakowymi napisami** (np. `TO 'Y' DEFAULT 'N'`). Jeśli wersja z liczbami 1/0 zgłosi błąd, trzeba użyć napisów.

Wynik dla grafu z cyklem (9 wierszy):

| SRC | TGT | CYCLE_FOUND | Skąd |
|---:|---:|---:|---|
| 1 | 2 | 0 | krawędź |
| 2 | 3 | 0 | krawędź |
| 3 | 2 | 0 | krawędź |
| 1 | 3 | 0 | (1,2) + 2→3 |
| 2 | 2 | 0 | (2,3) + 3→2 |
| 3 | 3 | 0 | (3,2) + 2→3 |
| 1 | 2 | 1 | (1,3) + 3→2, powtórka przodka (1,2) |
| 2 | 3 | 1 | (2,2) + 2→3, powtórka przodka (2,3) |
| 3 | 2 | 1 | (3,3) + 3→2, powtórka przodka (3,2) |

---

## 4. Zadanie 2: rozwiązania

### 2.1. Poprawne domknięcie przechodnie dowolnie dużego grafu

**Sposób 1: klauzula `CYCLE` + usunięcie powtórek (zalecany)**
```sql
WITH path (src, tgt) AS (
    SELECT src, tgt FROM e
  UNION ALL
    SELECT path.src, e.tgt FROM path, e WHERE path.tgt = e.src
) CYCLE src, tgt SET cycle_found TO 1 DEFAULT 0
SELECT DISTINCT src, tgt
FROM path
WHERE cycle_found = 0;
```

Wynik dla krawędzi (1,2), (2,3), (3,2): **(1,2), (1,3), (2,2), (2,3), (3,2), (3,3)**.

**Dlaczego to jest poprawne:**
- **Zawsze się kończy:** wszystkie wiersze jednej gałęzi wyprowadzenia mają to samo `src`, a `tgt` może przyjąć najwyżej n różnych wartości (n to liczba wierzchołków). Najpóźniej po n krokach któraś para musi się powtórzyć i gałąź zostaje zatrzymana.
- **Niczego nie gubi:** dla każdej osiągalnej pary (u, v) istnieje **najkrótsza** ścieżka u → … → v, a w niej wierzchołki się nie powtarzają. Pary (u, w₁), (u, w₂), …, (u, v) wzdłuż tej ścieżki są więc różne. Żadna nie zostanie uznana za cykl przed dojściem do (u, v).
- **`DISTINCT` jest potrzebne**, bo do tej samej pary może prowadzić kilka różnych ścieżek. Każda tworzy osobny wiersz, bo `CYCLE` sprawdza tylko przodków w jednej gałęzi, a nie wszystkie wiersze. W zapytaniu poszerzającym `DISTINCT` jest niedozwolone, więc stosujemy je na końcu.
- `WHERE cycle_found = 0` jest tu opcjonalne. Wiersze z cyklem to pary już znalezione wcześniej, więc `DISTINCT` i tak by je scalił.

**Sposób 2: licznik kroków ograniczony liczbą wierzchołków (poprawka zapytania z `step < 5`)**
```sql
WITH n (ile) AS (
    SELECT COUNT(*) FROM (SELECT src AS v FROM e UNION SELECT tgt FROM e)
),
path (src, tgt, step) AS (
    SELECT src, tgt, 1 FROM e
  UNION ALL
    SELECT path.src, e.tgt, path.step + 1
    FROM path, e, n
    WHERE path.tgt = e.src
      AND path.step < n.ile
)
SELECT DISTINCT src, tgt FROM path;
```

**Dlaczego to jest poprawne:**
- Liczba wierzchołków to liczba różnych wartości w kolumnach `src` i `tgt`. `UNION` (bez `ALL`) usuwa duplikaty.
- `step` to długość ścieżki w krawędziach. Najkrótsza ścieżka między **różnymi** wierzchołkami ma najwyżej n − 1 krawędzi. Najkrótszy cykl wracający do wierzchołka, czyli para (v, v), ma najwyżej n krawędzi. Warunek `step < n` pozwala dojść do `step = n`, więc wystarcza dla obu przypadków.
- Pomocnicze nierekurencyjne `WITH n` dołączamy w zapytaniu poszerzającym jak zwykłą tabelę z jednym wierszem.
- Kolumna `step` sprawia, że wiersze w rekurencji się nie powtarzają, więc Oracle nie zgłasza błędu cyklu.

**Porównanie:** sposób 2 jest poprawny, ale **nieefektywny**. Rozwija wszystkie ścieżki o długości do n, także te krążące po cyklach, a w gęstym grafie liczba takich ścieżek rośnie **wykładniczo**. Sposób 1 przerywa każdą gałąź przy pierwszym powtórzeniu.

### 2.2. Zadanie 1 zrobione rekurencyjnym `WITH`

#### 1.1. Podwładni KINGA bez niego

```sql
WITH sub (empno, ename, poziom) AS (
    SELECT empno, ename, 1 FROM emp WHERE ename = 'KING'
  UNION ALL
    SELECT e.empno, e.ename, sub.poziom + 1
    FROM emp e JOIN sub ON e.mgr = sub.empno
)
SELECT ename, poziom FROM sub WHERE poziom > 1;
```

Wynik: te same **13 osób** co w 1.1.

**Wniosek:** odpowiednik `LEVEL` trzeba **policzyć samemu**: kolumna `poziom` zaczyna od 1 w zapytaniu inicjującym i rośnie o 1 w każdym kroku. W rekurencyjnym `WITH` nie ma pseudokolumn. Wszystko, czego potrzebujemy (poziom, korzeń, ścieżka), **niesiemy jako zwykłe kolumny**.

#### 1.2. Bez BLAKE-a i jego podwładnych

```sql
WITH sub (empno, ename, poziom) AS (
    SELECT empno, ename, 1 FROM emp WHERE ename = 'KING'
  UNION ALL
    SELECT e.empno, e.ename, sub.poziom + 1
    FROM emp e JOIN sub ON e.mgr = sub.empno
    WHERE e.ename <> 'BLAKE'
)
SELECT ename FROM sub WHERE poziom > 1;
```

Wynik: **JONES, SCOTT, ADAMS, FORD, SMITH, CLARK, MILLER**.

**Wniosek:** warunek **w zapytaniu poszerzającym** odpowiada warunkowi w `CONNECT BY`. BLAKE nie trafia do porcji, więc w następnym kroku nie ma od kogo szukać jego podwładnych i gałąź zostaje ucięta. Warunek w zapytaniu końcowym (`SELECT … FROM sub WHERE ename <> 'BLAKE'`) odpowiada `WHERE` w `CONNECT BY` i usunąłby tylko samego BLAKE-a.

#### 1.3. Kto ma pod sobą SALESMAN-a

```sql
WITH gora (empno, ename, mgr, poziom) AS (
    SELECT empno, ename, mgr, 1 FROM emp WHERE job = 'SALESMAN'
  UNION ALL
    SELECT e.empno, e.ename, e.mgr, gora.poziom + 1
    FROM emp e JOIN gora ON e.empno = gora.mgr
)
SELECT DISTINCT ename FROM gora WHERE poziom > 1;
```

Wynik: **BLAKE, KING**.

**Wniosek:** kierunek przechodzenia zależy od **warunku złączenia**. `e.mgr = sub.empno` oznacza „znajdź podwładnych bieżących wierszy” (w dół), a `e.empno = gora.mgr` oznacza „znajdź szefa bieżących wierszy” (w górę). Rekurencja kończy się na KINGU, bo jego `mgr` to NULL, a `NULL = e.empno` nie pasuje do nikogo.

#### 1.4. Suma zarobków pracownika i jego podwładnych

```sql
WITH sub (root_empno, root_ename, empno, sal) AS (
    SELECT empno, ename, empno, sal FROM emp            -- każdy pracownik jest korzeniem
  UNION ALL
    SELECT sub.root_empno, sub.root_ename, e.empno, e.sal
    FROM emp e JOIN sub ON e.mgr = sub.empno
)
SELECT root_ename AS ename, SUM(sal) AS suma
FROM sub
GROUP BY root_empno, root_ename
ORDER BY suma DESC;
```

Wynik: taki sam jak w 1.4 (KING 29 025, JONES 10 875, BLAKE 9 400, …).

**Wnioski:**
- Odpowiednik `CONNECT_BY_ROOT` to kolumna `root_*` ustawiona w zapytaniu inicjującym i **przepisywana bez zmian** w każdym kroku.
- Brak warunku w zapytaniu inicjującym odpowiada brakowi `START WITH`, czyli każdy wiersz jest korzeniem.
- `GROUP BY` jest dozwolone w zapytaniu **końcowym**. Zakaz agregacji dotyczy tylko zapytania poszerzającego.

#### 1.5. Drzewo z wcięciami

**Sposób 1: klauzula `SEARCH` (odpowiednik `ORDER SIBLINGS BY`)**
```sql
WITH sub (empno, ename, poziom) AS (
    SELECT empno, ename, 1 FROM emp WHERE ename = 'KING'
  UNION ALL
    SELECT e.empno, e.ename, sub.poziom + 1
    FROM emp e JOIN sub ON e.mgr = sub.empno
) SEARCH DEPTH FIRST BY empno SET kolejnosc
SELECT LPAD(' ', 2 * (poziom - 1)) || ename AS drzewo
FROM sub
ORDER BY kolejnosc;
```

**Sposób 2: ścieżka jako klucz sortowania (działa w każdej bazie)**
```sql
WITH sub (empno, ename, poziom, sciezka) AS (
    SELECT empno, ename, 1, CAST(LPAD(empno, 4, '0') AS VARCHAR2(4000))
    FROM emp WHERE ename = 'KING'
  UNION ALL
    SELECT e.empno, e.ename, sub.poziom + 1,
           sub.sciezka || '/' || LPAD(e.empno, 4, '0')
    FROM emp e JOIN sub ON e.mgr = sub.empno
)
SELECT LPAD(' ', 2 * (poziom - 1)) || ename AS drzewo
FROM sub
ORDER BY sciezka;
```

Wynik w obu przypadkach jest taki sam jak w 1.5 (KING, JONES, SCOTT, ADAMS, FORD, SMITH, BLAKE, …).

**Wnioski:**
- Rekurencyjne `WITH` naturalnie zwraca wiersze **poziomami** (wszerz). Do wypisania drzewa potrzebny jest porządek **w głąb**.
- `SEARCH DEPTH FIRST BY kol SET nazwa` dodaje kolumnę z numerem wiersza w porządku w głąb, a rodzeństwo sortuje po `kol`. `SEARCH BREADTH FIRST` daje porządek poziomami.
- **Ścieżka jako klucz sortowania:** napis „/7839/7566/7788” sortuje się dokładnie w porządku w głąb, bo potomek zaczyna się od ścieżki rodzica. Numery dopełniamy zerami do stałej długości (`LPAD(empno, 4, '0')`), bo przy porównaniu napisów `'10' < '9'`.
- **`CAST(… AS VARCHAR2(4000))` w zapytaniu inicjującym jest konieczny.** Typ i długość kolumny rekurencyjnej ustala zapytanie inicjujące. Bez `CAST` kolumna `sciezka` miałaby długość 4 znaków, więc dłuższa ścieżka w kolejnych krokach zgłosiłaby błąd zbyt długiej wartości.

---

## 5. CONNECT BY a rekurencyjne WITH: porównanie

| | `CONNECT BY` | rekurencyjne `WITH` |
|---|---|---|
| Przenośność | tylko Oracle | standard SQL (PostgreSQL, MySQL 8, SQLite, SQL Server, Oracle 11gR2+) |
| Zwięzłość dla drzew | bardzo zwięzły | więcej pisania |
| Poziom, korzeń, ścieżka | gotowe: `LEVEL`, `CONNECT_BY_ROOT`, `SYS_CONNECT_BY_PATH` | trzeba nieść jako kolumny |
| Kolejność | naturalnie w głąb; `ORDER SIBLINGS BY` | zwykle poziomami; `SEARCH DEPTH/BREADTH FIRST` |
| Cykle | `NOCYCLE` + `CONNECT_BY_ISCYCLE` | klauzula `CYCLE … SET … TO … DEFAULT …` |
| Przycinanie gałęzi | warunek w `CONNECT BY` | warunek w zapytaniu poszerzającym |
| Ogólność | relacja ojciec–syn w jednej tabeli | dowolne złączenia i wyliczenia w każdym kroku (np. sumy narastające wzdłuż ścieżki, grafy z wielu tabel) |

---

## 6. Ściągawka: najważniejsze wnioski z lekcji

1. **`START WITH` wybiera korzenie.** Bez `START WITH` każdy wiersz jest korzeniem.
2. **`PRIOR` oznacza ojca.** `PRIOR empno = mgr` prowadzi w dół, a `PRIOR mgr = empno` w górę.
3. **`WHERE` działa po zbudowaniu drzewa.** Usuwa pojedyncze wiersze, a potomkowie zostają. Warunek w `CONNECT BY` przycina całe gałęzie.
4. **`LEVEL > 1` usuwa korzeń z wyniku.**
5. **`CONNECT_BY_ROOT` + brak `START WITH` + `GROUP BY`** to sposób na agregaty po poddrzewach (np. suma pensji całego zespołu).
6. **Zwykłe `ORDER BY` niszczy drzewo.** Używaj `ORDER SIBLINGS BY`, a w `WITH` klauzuli `SEARCH DEPTH FIRST BY`.
7. **Cykle:** bez `NOCYCLE` dostajemy `ORA-01436`, a w `WITH` bez `CYCLE` dostajemy `ORA-32044`.
8. **Rekurencyjne `WITH`:** zapytanie inicjujące `UNION ALL` zapytanie poszerzające. Każdy krok widzi tylko poprzednią porcję, a wynik to suma wszystkich porcji.
9. **W Oracle:** bez słowa `RECURSIVE`, z obowiązkową listą kolumn i tylko z `UNION ALL`. W zapytaniu poszerzającym nie ma `DISTINCT`, agregatów ani `GROUP BY`.
10. **Duplikaty się propagują:** dwie kopie wiersza startowego dają podwojony wynik (zagadka: 10 100 zamiast 5050).
11. **Za zakończenie rekurencji odpowiadasz ty.** Wykrywanie nieskończonej pętli w Oracle jest tylko heurystyką.
12. **Poziom, korzeń i ścieżkę w `WITH` niesie się jako zwykłe kolumny.** Kolumnę tekstową rosnącą w rekurencji poszerz `CAST`-em w zapytaniu inicjującym.
13. **Domknięcie przechodnie:** `CYCLE` + `DISTINCT` daje wynik poprawny i wydajny. Licznik kroków ograniczony liczbą wierzchołków też jest poprawny, ale może rosnąć wykładniczo.
14. **`CONNECT BY LEVEL <= n` z `DUAL`** to szybki generator liczb 1..n w Oracle.
