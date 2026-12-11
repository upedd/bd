---
title: "Grupowanie i funkcje okienkowe"
nav_order: 4
---

# SQL (Oracle): grupowanie (GROUP BY, HAVING) i funkcje okienkowe (OVER, PARTITION BY)

Notatki do lekcji o „trudnej sztuce grupowania wierszy”. Zawierają rozwiązania zadań 1 i 2.

> **Założenie:** baza jest świeżo zbudowana skryptem `demobld.sql`, bez zmian z poprzednich lekcji. Wyniki podaję dla tych danych.

---

## 0. Dane posortowane tak, jak będą grupowane

Dla wygody pracownicy są tu ułożeni według działu i stanowiska. Większość zadań grupuje właśnie po tych kolumnach.

| DEPTNO | JOB       | ENAME  | EMPNO | MGR  | SAL  | COMM |
|-------:|-----------|--------|------:|-----:|-----:|-----:|
| 10 | CLERK     | MILLER | 7934 | 7782 | 1300 |      |
| 10 | MANAGER   | CLARK  | 7782 | 7839 | 2450 |      |
| 10 | PRESIDENT | KING   | 7839 |      | 5000 |      |
| 20 | ANALYST   | SCOTT  | 7788 | 7566 | 3000 |      |
| 20 | ANALYST   | FORD   | 7902 | 7566 | 3000 |      |
| 20 | CLERK     | SMITH  | 7369 | 7902 | 800  |      |
| 20 | CLERK     | ADAMS  | 7876 | 7788 | 1100 |      |
| 20 | MANAGER   | JONES  | 7566 | 7839 | 2975 |      |
| 30 | CLERK     | JAMES  | 7900 | 7698 | 950  |      |
| 30 | MANAGER   | BLAKE  | 7698 | 7839 | 2850 |      |
| 30 | SALESMAN  | ALLEN  | 7499 | 7698 | 1600 | 300  |
| 30 | SALESMAN  | WARD   | 7521 | 7698 | 1250 | 500  |
| 30 | SALESMAN  | MARTIN | 7654 | 7698 | 1250 | 1400 |
| 30 | SALESMAN  | TURNER | 7844 | 7698 | 1500 | 0    |

Przydatne sumy: działy liczą 3, 5 i 6 osób, a suma wszystkich pensji to **29 025**. Departament 40 (BOSTON) jest pusty.

---

## 1. GROUP BY: grupowanie wierszy

`GROUP BY` dzieli wybrane wiersze na grupy o takich samych wartościach podanych kolumn. **Każda grupa daje jeden wiersz wyniku.**

```sql
SELECT deptno, COUNT(*) ile FROM emp GROUP BY deptno ORDER BY deptno;
```

| DEPTNO | ILE |
|-------:|----:|
| 10 | 3 |
| 20 | 5 |
| 30 | 6 |

Grupować można po kilku kolumnach. Wtedy grupę tworzy każda **kombinacja** wartości:

```sql
SELECT deptno, job, AVG(sal) zarobki
FROM emp
WHERE mgr IS NOT NULL
GROUP BY deptno, job
ORDER BY job;
```

| DEPTNO | JOB | ZAROBKI |
|-------:|-----|--------:|
| 20 | ANALYST  | 3000 |
| 10 | CLERK    | 1300 |
| 20 | CLERK    | 950  |
| 30 | CLERK    | 950  |
| 10 | MANAGER  | 2450 |
| 20 | MANAGER  | 2975 |
| 30 | MANAGER  | 2850 |
| 30 | SALESMAN | 1400 |

**Wnioski z przykładów:**
- PRESIDENT nie występuje, bo `WHERE mgr IS NOT NULL` usunęło KINGA **przed** grupowaniem.
- Grupa (20, CLERK) ma średnią 950, czyli (800 + 1100) / 2.
- `ORDER BY job` nie ustala kolejności wierszy z tym samym stanowiskiem (np. trzech CLERK-ów). Jeśli kolejność ma znaczenie, trzeba dopisać `ORDER BY job, deptno`.

### Złota zasada grupowania

**Każda kolumna w `SELECT`, która nie jest wewnątrz funkcji agregującej, musi występować w `GROUP BY`.**

```sql
SELECT deptno, ename, COUNT(*) FROM emp GROUP BY deptno;
-- ORA-00979: not a GROUP BY expression
```
Grupa (dział 10) ma trzy różne `ename`, więc baza nie wie, które wypisać. To ten sam przykład co w lekcji z imionami przy grupowaniu po nazwisku.

Odwrotnie działa: **kolumna z `GROUP BY` nie musi być w `SELECT`**.
```sql
SELECT COUNT(*) FROM emp GROUP BY deptno;   -- OK: 3, 5, 6 (bez informacji, który to dział)
```

Bez `GROUP BY` funkcja agregująca zamienia **cały wynik w jedną grupę**, więc nie można jej mieszać z „zwykłymi” kolumnami:
```sql
SELECT ename, MAX(sal) FROM emp;
-- ORA-00937: not a single-group group function
```

### NULL w GROUP BY

**Wszystkie wartości NULL trafiają do jednej wspólnej grupy.** Na przykład `GROUP BY mgr` tworzy osobną grupę „bez szefa” z KINGIEM. Jest to wyjątek od zasady, że NULL nie jest równy NULL-owi (tak samo jak w `DISTINCT` i w operacjach zbiorowych).

---

## 2. Funkcje agregujące

| Funkcja | Działanie | NULL-e |
|---|---|---|
| `COUNT(*)` | liczba **wierszy** | liczone |
| `COUNT(kol)` | liczba **wartości różnych od NULL** w kolumnie | pomijane |
| `COUNT(DISTINCT kol)` | liczba **różnych** wartości | pomijane |
| `MIN(kol)`, `MAX(kol)` | najmniejsza / największa wartość (działa też na napisach i datach) | pomijane |
| `SUM(kol)`, `AVG(kol)` | suma / średnia | pomijane |

### Konsekwencje pomijania NULL-i (ważne!)

```sql
SELECT COUNT(*), COUNT(comm), AVG(comm), AVG(NVL(comm, 0)) FROM emp;
```

| COUNT(*) | COUNT(COMM) | AVG(COMM) | AVG(NVL(COMM,0)) |
|---:|---:|---:|---:|
| 14 | 4 | 550 | 157.14 |

- `AVG(comm)` = (300 + 500 + 1400 + 0) / **4** = 550, czyli średnia **tylko wśród osób, które mają wpisaną prowizję**.
- `AVG(NVL(comm, 0))` = 2200 / **14** ≈ 157.14, czyli średnia po wszystkich pracownikach, gdy brak prowizji liczymy jako 0.
- Która wersja jest poprawna, zależy od pytania. Trzeba świadomie wybrać, co oznacza NULL.
- TURNER ma `comm = 0`, a nie NULL, więc **jest liczony** w `COUNT(comm)`.

### Pusty zbiór wierszy

- `COUNT` zwraca **0**, a `SUM`, `AVG`, `MIN` i `MAX` zwracają **NULL**.
- Agregat **bez `GROUP BY`** zawsze zwraca **jeden wiersz**, nawet gdy `WHERE` niczego nie znalazło: `SELECT COUNT(*) FROM emp WHERE deptno = 40` daje jeden wiersz z liczbą 0.
- Agregat **z `GROUP BY`** dla pustego zbioru zwraca **zero wierszy**, bo nie ma żadnej grupy. Dlatego dział 40 nigdy nie pojawi się w `SELECT deptno, COUNT(*) FROM emp GROUP BY deptno`. Żeby go zobaczyć, trzeba wyjść od tabeli `dept` (`dept LEFT JOIN emp` + `COUNT(e.empno)`).

---

## 3. HAVING: warunki na grupy

`WHERE` filtruje **wiersze przed** grupowaniem, a `HAVING` filtruje **grupy po** grupowaniu. W `WHERE` **nie wolno** używać funkcji agregujących (`ORA-00934: group function is not allowed here`), bo grupy jeszcze nie istnieją.

```sql
SELECT COUNT(*), job, MIN(sal), MAX(sal)
FROM emp
GROUP BY job
HAVING COUNT(*) > 3
ORDER BY job;
```

| COUNT(*) | JOB | MIN(SAL) | MAX(SAL) |
|---:|---|---:|---:|
| 4 | CLERK    | 800  | 1300 |
| 4 | SALESMAN | 1250 | 1600 |

MANAGER-ów jest 3, a warunek `> 3` jest ostry, więc tej grupy nie ma w wyniku.

### Kolejność wykonywania zapytania

```
FROM / JOIN  →  WHERE  →  GROUP BY  →  HAVING  →  SELECT  →  DISTINCT  →  ORDER BY
 (wiersze)    (filtr     (tworzenie   (filtr       (wyliczenie           (sortowanie)
              wierszy)    grup)        grup)        kolumn, aliasy,
                                                    funkcje okienkowe)
```

Konsekwencje:
- Warunek dotyczący **pojedynczych wierszy** stawiamy w `WHERE`. Działa szybciej, bo mniej wierszy trafia do grupowania. W `HAVING` stawiamy tylko warunki na **cechy grupy** (`COUNT`, `SUM`, …).
- **Alias z `SELECT` nie działa w `WHERE`, `GROUP BY` ani `HAVING`.** Trzeba powtórzyć wyrażenie, np. `HAVING COUNT(*) > 3`, a nie `HAVING ile > 3`. W `ORDER BY` alias działa. (Oracle 23ai dopuszcza już aliasy w `GROUP BY`, ale w starszych wersjach to błąd.)
- **Funkcje okienkowe** liczą się na etapie `SELECT`, czyli **po** `WHERE` i `HAVING`. Nie można ich użyć w tych klauzulach (patrz zadanie 2.1).

---

## 4. Zadanie 1: rozwiązania

### 1.1. Dla każdego stanowiska: liczba pracowników i średnia płaca

```sql
SELECT job, COUNT(*) AS ile, ROUND(AVG(sal), 2) AS srednia
FROM emp
GROUP BY job
ORDER BY job;
```

| JOB | ILE | SREDNIA |
|-----|---:|---:|
| ANALYST   | 2 | 3000    |
| CLERK     | 4 | 1037.5  |
| MANAGER   | 3 | 2758.33 |
| PRESIDENT | 1 | 5000    |
| SALESMAN  | 4 | 1400    |

**Wnioski:**
- `AVG` zwraca pełną precyzję, np. 2758.333333…, więc do wyświetlania warto użyć `ROUND(…, 2)`. Funkcje skalarne można nakładać na wynik agregatu.
- Kontrola poprawności: suma kolumny ILE to 14, czyli liczba wszystkich pracowników. Każdy wiersz trafia do dokładnie jednej grupy.

### 1.2. Ile osób w każdym dziale (z pracownikami) ma prowizję

```sql
SELECT deptno,
       COUNT(comm)                         AS ma_wpisana_prowizje,
       COUNT(CASE WHEN comm > 0 THEN 1 END) AS ma_niezerowa_prowizje
FROM emp
GROUP BY deptno
ORDER BY deptno;
```

| DEPTNO | MA_WPISANA_PROWIZJE | MA_NIEZEROWA_PROWIZJE |
|-------:|---:|---:|
| 10 | 0 | 0 |
| 20 | 0 | 0 |
| 30 | 4 | 3 |

**Wnioski:**
- `COUNT(comm)` liczy wartości **różne od NULL**, więc TURNER z `comm = 0` jest wliczony. Czy prowizja 0 to prowizja? Ta niejednoznaczność ma znaczenie, dlatego podaję obie kolumny.
- `COUNT(CASE WHEN warunek THEN 1 END)` to standardowy sposób na **liczenie warunkowe**. `CASE` bez `ELSE` zwraca NULL dla niepasujących wierszy, a `COUNT` je pomija. Równoważnie: `SUM(CASE WHEN comm > 0 THEN 1 ELSE 0 END)`.
- **Pułapka: filtr w `WHERE`.**
  ```sql
  SELECT deptno, COUNT(*) FROM emp WHERE comm IS NOT NULL GROUP BY deptno;
  ```
  zwraca **tylko dział 30**. Działy 10 i 20 nie mają żadnego wiersza po `WHERE`, więc nie powstaje dla nich grupa i znikają zamiast pokazać 0. Liczenie warunkowe wewnątrz agregatu zachowuje wszystkie grupy.
- „Działy z pracownikami” wychodzą naturalnie: `GROUP BY` na `emp` nie wytworzy grupy dla pustego działu 40.

### 1.3. Maksymalna pensja na stanowiskach z co najmniej 3 pracownikami zarabiającymi ≥ 1000

```sql
SELECT job, MAX(sal) AS max_pensja
FROM emp
WHERE sal >= 1000
GROUP BY job
HAVING COUNT(*) >= 3;
```

| JOB | MAX_PENSJA |
|-----|---:|
| MANAGER  | 2975 |
| SALESMAN | 1600 |

Jeśli chodzi o **jedną** liczbę (maksimum na wszystkich takich stanowiskach łącznie), wynik to **2975**:
```sql
SELECT MAX(sal) FROM emp
WHERE job IN (SELECT job FROM emp WHERE sal >= 1000 GROUP BY job HAVING COUNT(*) >= 3);
```

**Wnioski:**
- **Podział warunków:** „zarabiający ≥ 1000” dotyczy **pojedynczych wierszy**, więc stoi w `WHERE`. „Co najmniej 3” dotyczy **grupy**, więc stoi w `HAVING`.
- **CLERK odpada**, choć jest ich 4. Tylko ADAMS (1100) i MILLER (1300) zarabiają ≥ 1000, a SMITH (800) i JAMES (950) zostali odfiltrowani przed grupowaniem. Bez `WHERE` (tylko `HAVING COUNT(*) >= 3`) CLERK byłby w wyniku z maksimum 1300.
- Filtr `sal >= 1000` **nie zmienia** maksimum grupy. Jeśli grupa w ogóle zostaje, jej maksimum i tak jest ≥ 1000. Zmienia tylko to, które grupy przejdą przez `HAVING`.
- Inna interpretacja, „stanowiska, na których **wszyscy** (co najmniej 3) zarabiają ≥ 1000”: `GROUP BY job HAVING COUNT(*) >= 3 AND MIN(sal) >= 1000`. Na tych danych daje to przypadkiem ten sam wynik.

### 1.4. Miejsca, gdzie rozpiętość pensji w tym samym dziale i na tym samym stanowisku przekracza 300

```sql
SELECT loc
FROM dept
WHERE deptno IN (
    SELECT deptno
    FROM emp
    GROUP BY deptno, job
    HAVING MAX(sal) - MIN(sal) > 300
);
```

Wynik: **CHICAGO**.

Wersja ze złączeniem:
```sql
SELECT DISTINCT d.loc
FROM emp e JOIN dept d ON e.deptno = d.deptno
GROUP BY d.loc, e.deptno, e.job
HAVING MAX(e.sal) - MIN(e.sal) > 300;
```

Rozpiętości w grupach wieloosobowych:

| DEPTNO | JOB | MIN | MAX | ROZPIĘTOŚĆ |
|---:|---|---:|---:|---:|
| 20 | ANALYST  | 3000 | 3000 | 0 |
| 20 | CLERK    | 800  | 1100 | **300** (nie > 300) |
| 30 | SALESMAN | 1250 | 1600 | **350** ✔ |

Pozostałe grupy są jednoosobowe, więc mają rozpiętość 0.

**Wnioski:**
- „Rozpiętość” to `MAX(sal) - MIN(sal)`. W `HAVING` można używać dowolnych wyrażeń z agregatów.
- Grupujemy po `deptno, job`, ale w podzapytaniu wybieramy tylko `deptno`. Jest to dozwolone, bo kolumny z `GROUP BY` nie muszą być w `SELECT`.
- DALLAS **odpada na granicy**: rozpiętość CLERK-ów to dokładnie 300, a warunek to „przekracza” (`>`). Przy `>=` wynik byłby CHICAGO i DALLAS.
- W wersji ze złączeniem `DISTINCT` jest potrzebne, bo jedno miasto może spełniać warunek w kilku grupach (dział × stanowisko). Wersja z `IN` tego nie wymaga.

### 1.5. Średnie zarobki w dziale „szefa wszystkich szefów”

```sql
SELECT ROUND(AVG(sal), 2) AS srednia
FROM emp
WHERE deptno = (SELECT deptno FROM emp WHERE mgr IS NULL);
```

Wynik: **2916.67**. KING pracuje w dziale 10, a (2450 + 5000 + 1300) / 3 = 8750 / 3.

**Wnioski:**
- Agregat bez `GROUP BY` traktuje wszystkie wybrane wiersze (dział 10) jako jedną grupę i zwraca jeden wiersz.
- `=` z podzapytaniem zakłada, że jest **dokładnie jedna** osoba bez szefa. Przy dwóch wystąpiłby błąd `ORA-01427`. Bezpieczniej użyć `IN`, które policzy średnią ze wszystkich działów takich osób łącznie.

### 1.6. Pracownik, który ma podwładnych w różnych działach

```sql
SELECT mgr
FROM emp
WHERE mgr IS NOT NULL
GROUP BY mgr
HAVING COUNT(DISTINCT deptno) > 1;
```

Wynik: **7839** (KING). Jego podwładni to JONES (20), BLAKE (30) i CLARK (10), czyli 3 różne działy.

| MGR | Podwładni | Różnych działów |
|---:|---|---:|
| 7566 (JONES) | SCOTT, FORD | 1 |
| 7698 (BLAKE) | ALLEN, WARD, MARTIN, TURNER, JAMES | 1 |
| 7782 (CLARK) | MILLER | 1 |
| 7788 (SCOTT) | ADAMS | 1 |
| 7839 (KING)  | JONES, BLAKE, CLARK | **3** |
| 7902 (FORD)  | SMITH | 1 |

**Wnioski:**
- Grupujemy po **szefie** (`mgr`), czyli każdy szef tworzy grupę ze swoimi podwładnymi, i liczymy różne działy przez `COUNT(DISTINCT deptno)`. `COUNT(deptno)` policzyłby podwładnych, a nie działy.
- `WHERE mgr IS NOT NULL` usuwa „grupę NULL” (pracowników bez szefa, czyli KINGA jako podwładnego). Bez tego filtra w wyniku mogłaby się pojawić pusta wartość, gdyby kilka osób bez szefa pracowało w różnych działach.
- Inna interpretacja, „podwładni w innym dziale niż sam szef”, wymaga złączenia z szefem, ale na tych danych też daje KINGA.

### 1.7. Pracownicy bez zmiennika, posortowani po pensji malejąco

Zmiennik to inna osoba na tym samym stanowisku w tym samym dziale. Szukamy grup (dział, stanowisko) liczących **dokładnie 1 osobę**.

**Sposób 1: `IN` z krotką**
```sql
SELECT ename, sal
FROM emp
WHERE (deptno, job) IN (
    SELECT deptno, job FROM emp GROUP BY deptno, job HAVING COUNT(*) = 1
)
ORDER BY sal DESC;
```

**Sposób 2: złączenie z pogrupowanym podzapytaniem**
```sql
SELECT e.ename, e.sal
FROM emp e
JOIN (SELECT deptno, job FROM emp GROUP BY deptno, job HAVING COUNT(*) = 1) g
  ON e.deptno = g.deptno AND e.job = g.job
ORDER BY e.sal DESC;
```

**Sposób 3: sztuczka bez złączenia.** W grupie jednoosobowej `MAX` zwraca po prostu wartość tej jednej osoby:
```sql
SELECT MAX(ename) AS ename, MAX(sal) AS sal
FROM emp
GROUP BY deptno, job
HAVING COUNT(*) = 1
ORDER BY MAX(sal) DESC;
```

**Sposób 4: `NOT EXISTS`**
```sql
SELECT a.ename, a.sal
FROM emp a
WHERE NOT EXISTS (SELECT 1 FROM emp b
                  WHERE b.deptno = a.deptno AND b.job = a.job AND b.empno <> a.empno)
ORDER BY a.sal DESC;
```

Wynik:

| ENAME | SAL |
|-------|---:|
| KING   | 5000 |
| JONES  | 2975 |
| BLAKE  | 2850 |
| CLARK  | 2450 |
| MILLER | 1300 |
| JAMES  | 950  |

Odpadają osoby, które mają zmiennika: SCOTT i FORD (20, ANALYST), SMITH i ADAMS (20, CLERK) oraz czterech SALESMAN-ów z działu 30.

**Wnioski:**
- Grupowanie zwraca **grupy**, a nie osoby. Żeby wrócić do danych pojedynczych wierszy, trzeba wynik grupowania **połączyć z tabelą** (sposoby 1 i 2). To ograniczenie rozwiązują funkcje okienkowe (zadanie 2.1).
- Sposób 3 działa **tylko** dlatego, że w grupie jest jeden wiersz. Przy `COUNT(*) = 2` `MAX(ename)` i `MAX(sal)` mogłyby pochodzić od **różnych osób**.
- W sposobie 4 `b.empno <> a.empno` wyklucza porównanie osoby z samą sobą. Bez tego warunku każdy „miałby zmiennika” (siebie) i wynik byłby pusty.

---

## 5. Funkcje okienkowe (analityczne)

`GROUP BY` **zwija** grupę do jednego wiersza i tracimy informację o poszczególnych rekordach. Funkcja okienkowa liczy wartość „w obrębie grupy”, ale **zachowuje wszystkie wiersze** i dopisuje wynik do każdego z nich.

### Przykład: każdy pracownik i średnia jego działu

**Klasycznie: `WITH` + `GROUP BY` + `JOIN`**
```sql
WITH dept_avg AS (
    SELECT e.deptno, AVG(e.sal) AS sal
    FROM emp e
    GROUP BY e.deptno
)
SELECT e.*, d.sal AS dept_avg
FROM emp e
JOIN dept_avg d ON e.deptno = d.deptno;
```

`WITH nazwa AS (zapytanie)` (CTE, *common table expression*) to nazwane podzapytanie, którego można potem używać jak tabeli. Działa tak samo jak podzapytanie w `FROM`, ale czyta się je od góry do dołu.

**Okienkowo: `OVER (PARTITION BY …)`**
```sql
SELECT e.*, AVG(e.sal) OVER (PARTITION BY e.deptno) AS dept_avg
FROM emp e;
```

Oba zapytania dają 14 wierszy. Średnie to 2916.67 dla działu 10, 2175 dla działu 20 i 1566.67 dla działu 30.

**Dlaczego wersja okienkowa jest lepsza:**
- Tabela jest czytana **raz** zamiast dwa razy, i nie ma złączenia.
- **Nie gubi wierszy**: pracownik z `deptno = NULL` zniknąłby w wersji z `JOIN` (`NULL = NULL` nie jest prawdą), a w wersji okienkowej zostaje, bo `PARTITION BY` traktuje NULL-e jako jedną partycję.

### Składnia

```sql
funkcja(argumenty) OVER (
    [PARTITION BY wyrażenie, ...]          -- na jakie okienka (grupy) podzielić wiersze
    [ORDER BY wyrażenie [ASC|DESC], ...]   -- kolejność wierszy wewnątrz okienka
    [ROWS BETWEEN początek AND koniec]     -- które wiersze okienka brać do obliczenia (ramka)
)
```

- Bez `PARTITION BY` całe zapytanie jest jednym okienkiem: `SUM(sal) OVER ()` daje 29 025 w każdym wierszu.
- Granice ramki `ROWS`:

| Zapis | Znaczenie |
|---|---|
| `UNBOUNDED PRECEDING` | od pierwszego wiersza okienka |
| `N PRECEDING` | N wierszy wcześniej |
| `CURRENT ROW` | bieżący wiersz |
| `N FOLLOWING` | N wierszy dalej |
| `UNBOUNDED FOLLOWING` | do ostatniego wiersza okienka |

### Jakie funkcje mogą być okienkowe

- **Agregujące:** `SUM`, `AVG`, `COUNT`, `MIN`, `MAX` z `OVER (…)`.
- **Rankingowe:** `ROW_NUMBER()` (1, 2, 3, 4), `RANK()` (1, 2, 2, 4, czyli remisy z luką), `DENSE_RANK()` (1, 2, 2, 3, czyli bez luki).
- **Przesunięcia:** `LAG(kol, n)` / `LEAD(kol, n)` zwracają wartość z wiersza n pozycji wcześniej / dalej, `FIRST_VALUE`, `LAST_VALUE`.

### Suma prefiksowa (narastająca)

**Złączeniem** (kwadratowe: każdy pracownik łączony ze wszystkimi „mniejszymi lub równymi”):
```sql
SELECT e.empno, e.ename, e.sal, SUM(e2.sal) AS cumulative_sal
FROM emp e
JOIN emp e2
  ON e.sal > e2.sal OR (e.sal = e2.sal AND e.empno >= e2.empno)
GROUP BY e.empno, e.ename, e.sal
ORDER BY cumulative_sal;
```

**Okienkowo** (jedno przejście po posortowanych wierszach):
```sql
SELECT e.empno, e.ename, e.sal,
       SUM(e.sal) OVER (ORDER BY e.sal, e.empno
                        ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW) AS cumulative_sum
FROM emp e
ORDER BY cumulative_sum;
```

Wynik:

| ENAME | SAL | CUMULATIVE_SUM |
|-------|---:|---:|
| SMITH  | 800  | 800    |
| JAMES  | 950  | 1750   |
| ADAMS  | 1100 | 2850   |
| WARD   | 1250 | 4100   |
| MARTIN | 1250 | 5350   |
| MILLER | 1300 | 6650   |
| TURNER | 1500 | 8150   |
| ALLEN  | 1600 | 9750   |
| CLARK  | 2450 | 12200  |
| BLAKE  | 2850 | 15050  |
| JONES  | 2975 | 18025  |
| SCOTT  | 3000 | 21025  |
| FORD   | 3000 | 24025  |
| KING   | 5000 | 29025  |

Ostatnia wartość to suma wszystkich pensji, co jest dobrą kontrolą poprawności.

**Wnioski:**
- **Po co `e.empno` w sortowaniu i w warunku złączenia?** WARD i MARTIN (po 1250) oraz SCOTT i FORD (po 3000) mają równe pensje. Bez rozstrzygnięcia remisów kolejność między nimi jest nieokreślona. `empno` to unikalny **tie-breaker**, który daje deterministyczny wynik. W wersji ze złączeniem pełni tę samą funkcję warunek `e.sal = e2.sal AND e.empno >= e2.empno`.
- **Pułapka z domyślną ramką:** gdy w `OVER` jest `ORDER BY`, a nie ma `ROWS`, Oracle przyjmuje domyślnie `RANGE BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW`. **`RANGE` traktuje wiersze z równą wartością sortowania jako jeden „bieżący wiersz”.** Na przykład
  ```sql
  SUM(sal) OVER (ORDER BY sal)
  ```
  da **5350 zarówno dla WARDA, jak i dla MARTINA**, a 24025 dla SCOTTA i dla FORDA. `ROWS` liczy fizyczne wiersze jeden po drugim, a `RANGE` liczy według wartości.
- **Złożoność:** złączenie tworzy 1 + 2 + … + 14 = 105 par wierszy, czyli przy n wierszach rośnie jak n². Wersja okienkowa to sortowanie i jedno przejście (n log n).
- `ORDER BY` **w `OVER`** ustala kolejność do obliczeń, a `ORDER BY` **na końcu zapytania** ustala kolejność wyświetlania. To dwie niezależne rzeczy.

### Suma prefiksowa w obrębie działu (`PARTITION BY` + `ORDER BY`)

```sql
SELECT e.deptno, e.empno, e.ename, e.sal,
       SUM(e.sal) OVER (PARTITION BY e.deptno
                        ORDER BY e.sal, e.empno
                        ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW) AS cumulative_sum
FROM emp e
ORDER BY e.deptno, cumulative_sum;
```

| DEPTNO | ENAME | SAL | CUMULATIVE_SUM |
|---:|---|---:|---:|
| 10 | MILLER | 1300 | 1300  |
| 10 | CLARK  | 2450 | 3750  |
| 10 | KING   | 5000 | 8750  |
| 20 | SMITH  | 800  | 800   |
| 20 | ADAMS  | 1100 | 1900  |
| 20 | JONES  | 2975 | 4875  |
| 20 | SCOTT  | 3000 | 7875  |
| 20 | FORD   | 3000 | 10875 |
| 30 | JAMES  | 950  | 950   |
| 30 | WARD   | 1250 | 2200  |
| 30 | MARTIN | 1250 | 3450  |
| 30 | TURNER | 1500 | 4950  |
| 30 | ALLEN  | 1600 | 6550  |
| 30 | BLAKE  | 2850 | 9400  |

Suma **zaczyna się od nowa** w każdym dziale. Ostatni wiersz każdego działu to suma pensji działu.

---

## 6. Zadanie 2: rozwiązania z funkcjami okienkowymi

### 2.1. Pracownicy bez zmiennika (zadanie 1.7) z `PARTITION BY`

```sql
SELECT ename, sal
FROM (
    SELECT ename, sal,
           COUNT(*) OVER (PARTITION BY deptno, job) AS ile_na_stanowisku
    FROM emp
)
WHERE ile_na_stanowisku = 1
ORDER BY sal DESC;
```

Wynik taki sam jak w 1.7: **KING 5000, JONES 2975, BLAKE 2850, CLARK 2450, MILLER 1300, JAMES 950**.

**Wnioski:**
- `COUNT(*) OVER (PARTITION BY deptno, job)` dopisuje **do każdego pracownika** liczbę osób w jego grupie. Mamy jednocześnie dane osoby i cechę grupy, bez `JOIN`.
- **Funkcji okienkowej nie można użyć w `WHERE`.** Zapis
  ```sql
  SELECT ename, sal FROM emp WHERE COUNT(*) OVER (PARTITION BY deptno, job) = 1;
  ```
  daje błąd `ORA-30483: window functions are not allowed here`. Funkcje okienkowe liczą się na etapie `SELECT`, czyli **po** `WHERE`. Dlatego potrzebne jest podzapytanie w `FROM` (albo `WITH`), a filtr stawiamy na zewnątrz. To samo dotyczy `HAVING`.
- Tabela jest czytana raz. W wersjach z 1.7 tabela `emp` jest czytana dwa razy.

### 2.2. Średnia w dziale oraz średnia „gdyby go zwolnić”

Średnia bez danego pracownika to **(suma działu − jego pensja) / (liczba osób − 1)**.

```sql
SELECT ename, deptno, sal,
       ROUND(AVG(sal) OVER (PARTITION BY deptno), 2) AS srednia_dzialu,
       ROUND(
         (SUM(sal) OVER (PARTITION BY deptno) - COALESCE(sal, 0))
         / NULLIF(COUNT(sal) OVER (PARTITION BY deptno)
                  - CASE WHEN sal IS NOT NULL THEN 1 ELSE 0 END, 0)
       , 2) AS srednia_bez_niego
FROM emp
ORDER BY deptno, sal;
```

Wynik:

| ENAME | DEPTNO | SAL | SREDNIA_DZIALU | SREDNIA_BEZ_NIEGO |
|-------|---:|---:|---:|---:|
| MILLER | 10 | 1300 | 2916.67 | 3725    |
| CLARK  | 10 | 2450 | 2916.67 | 3150    |
| KING   | 10 | 5000 | 2916.67 | 1875    |
| SMITH  | 20 | 800  | 2175    | 2518.75 |
| ADAMS  | 20 | 1100 | 2175    | 2443.75 |
| JONES  | 20 | 2975 | 2175    | 1975    |
| SCOTT  | 20 | 3000 | 2175    | 1968.75 |
| FORD   | 20 | 3000 | 2175    | 1968.75 |
| JAMES  | 30 | 950  | 1566.67 | 1690    |
| WARD   | 30 | 1250 | 1566.67 | 1630    |
| MARTIN | 30 | 1250 | 1566.67 | 1630    |
| TURNER | 30 | 1500 | 1566.67 | 1580    |
| ALLEN  | 30 | 1600 | 1566.67 | 1560    |
| BLAKE  | 30 | 2850 | 1566.67 | 1310    |

Przykład dla KINGA: (8750 − 5000) / (3 − 1) = 1875.

**Po co `COALESCE`, `NULLIF` i `COUNT(sal)` zamiast prostego wzoru?** Prosta wersja wystarcza na tych danych:
```sql
(SUM(sal) OVER (PARTITION BY deptno) - sal) / (COUNT(*) OVER (PARTITION BY deptno) - 1)
```
Psuje się jednak w dwóch przypadkach brzegowych:
1. **Jedyny pracownik działu:** dzielenie przez 0 daje błąd **`ORA-01476: divisor is equal to zero`**, który przerywa całe zapytanie. `NULLIF(x, 0)` zamienia 0 na NULL, więc wynik to NULL. Jest to sensowne, bo średnia z pustego zbioru nie istnieje (tak samo zachowuje się `AVG`).
2. **Pracownik z `sal = NULL`:** `suma - NULL` daje NULL, więc całe wyrażenie byłoby NULL. Do tego `COUNT(*)` liczyłby go w mianowniku, choć `AVG` go pomija. `COALESCE(sal, 0)` traktuje jego „brak pensji” jako odjęcie 0, a `COUNT(sal)` z warunkiem `CASE` liczy tylko osoby z pensją. Wynik jest wtedy zgodny z tym, co dałoby `AVG` na zbiorze bez niego.

**Wnioski:**
- Funkcje okienkowe można łączyć w wyrażeniach arytmetycznych jak zwykłe kolumny.
- `COALESCE(a, b, …)` zwraca pierwszy argument różny od NULL. To uogólnienie `NVL` na wiele argumentów i funkcja standardowa SQL. `NULLIF(a, b)` zwraca NULL, gdy a = b.
- Odpowiedź merytoryczna: zwolnienie najlepiej zarabiającego (KING, BLAKE) **obniża** średnią działu, a zwolnienie najsłabiej zarabiającego **podnosi** ją. Pracownik o pensji równej średniej nie zmieniłby jej.

Alternatywy:
```sql
-- podzapytanie skorelowane: czytelne, ale liczone osobno dla każdego wiersza
SELECT a.ename, a.sal,
       (SELECT AVG(b.sal) FROM emp b WHERE b.deptno = a.deptno AND b.empno <> a.empno) AS srednia_bez_niego
FROM emp a;

-- Oracle 21c+: ramka z wykluczeniem bieżącego wiersza (NULL-e i działy jednoosobowe obsłużone automatycznie)
SELECT ename, sal,
       AVG(sal) OVER (PARTITION BY deptno ORDER BY empno
                      ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING
                      EXCLUDE CURRENT ROW) AS srednia_bez_niego
FROM emp;
```

### 2.3. Poprzednik i następnik na liście posortowanej według pensji

**Sposób 1: ramka `ROWS` (tym, co było na lekcji)**
```sql
SELECT ename, sal,
       MAX(ename) OVER (ORDER BY sal, empno ROWS BETWEEN 1 PRECEDING AND 1 PRECEDING) AS poprzednik,
       MAX(ename) OVER (ORDER BY sal, empno ROWS BETWEEN 1 FOLLOWING AND 1 FOLLOWING) AS nastepnik
FROM emp
ORDER BY sal, empno;
```

Ramka `1 PRECEDING AND 1 PRECEDING` zawiera **dokładnie jeden** wiersz, czyli poprzedni. `MAX` z jednej wartości to ta wartość. Dla pierwszego wiersza ramka jest pusta, więc `MAX` zwraca NULL, czyli to, czego wymaga zadanie.

**Sposób 2: `LAG` / `LEAD` (funkcje stworzone do tego celu)**
```sql
SELECT ename, sal,
       LAG(ename)  OVER (ORDER BY sal, empno) AS poprzednik,
       LEAD(ename) OVER (ORDER BY sal, empno) AS nastepnik
FROM emp
ORDER BY sal, empno;
```

Wynik:

| ENAME | SAL | POPRZEDNIK | NASTEPNIK |
|-------|---:|---|---|
| SMITH  | 800  | *(NULL)* | JAMES |
| JAMES  | 950  | SMITH  | ADAMS  |
| ADAMS  | 1100 | JAMES  | WARD   |
| WARD   | 1250 | ADAMS  | MARTIN |
| MARTIN | 1250 | WARD   | MILLER |
| MILLER | 1300 | MARTIN | TURNER |
| TURNER | 1500 | MILLER | ALLEN  |
| ALLEN  | 1600 | TURNER | CLARK  |
| CLARK  | 2450 | ALLEN  | BLAKE  |
| BLAKE  | 2850 | CLARK  | JONES  |
| JONES  | 2975 | BLAKE  | SCOTT  |
| SCOTT  | 3000 | JONES  | FORD   |
| FORD   | 3000 | SCOTT  | KING   |
| KING   | 5000 | FORD   | *(NULL)* |

**Wnioski:**
- **Tie-breaker znowu jest konieczny:** bez `empno` w `ORDER BY` kolejność WARD/MARTIN i SCOTT/FORD byłaby nieokreślona, a wynik mógłby się różnić między wykonaniami.
- `LAG(kol, n, domyślna)` / `LEAD(kol, n, domyślna)` przyjmują też przesunięcie i wartość domyślną zamiast NULL, np. `LAG(ename, 1, '-')`.
- `LAG`/`LEAD` **nie przyjmują ramki `ROWS`**. Działają zawsze na pozycjach w posortowanym okienku.
- Zastosowania: porównanie z poprzednim wierszem (np. „o ile więcej zarabia od poprzedniej osoby”: `sal - LAG(sal) OVER (ORDER BY sal, empno)`), wykrywanie zmian i luk w sekwencjach.
- Z `PARTITION BY deptno` poprzednik i następnik liczyłyby się osobno w każdym dziale.

---

## 7. GROUP BY a funkcje okienkowe: porównanie

| | `GROUP BY` + agregat | agregat `OVER (PARTITION BY …)` |
|---|---|---|
| Liczba wierszy wyniku | jeden na grupę | tyle samo co na wejściu |
| Dostęp do kolumn pojedynczych wierszy | tylko kolumny z `GROUP BY` | wszystkie kolumny |
| Filtrowanie po wyniku | `HAVING` | tylko w zapytaniu zewnętrznym (podzapytanie / `WITH`) |
| Kolejność i ramki (suma narastająca, poprzednik) | brak | `ORDER BY` + `ROWS` w `OVER` |
| Typowe pytanie | „ile / ile średnio w każdej grupie?” | „jak ten wiersz ma się do swojej grupy?” |

---

## 8. Ściągawka: najważniejsze wnioski z lekcji

1. **Kolejność wykonywania:** `FROM` → `WHERE` → `GROUP BY` → `HAVING` → `SELECT` (w tym funkcje okienkowe) → `ORDER BY`.
2. **Każda kolumna w `SELECT` poza agregatem musi być w `GROUP BY`** (`ORA-00979`). Kolumna z `GROUP BY` nie musi być w `SELECT`.
3. **`WHERE` filtruje wiersze przed grupowaniem, a `HAVING` filtruje grupy po grupowaniu.** Agregaty tylko w `HAVING`, warunki na wiersze w `WHERE`.
4. **Grupa pusta po `WHERE` znika z wyniku** zamiast pokazać 0. Do liczenia warunkowego używaj `COUNT(CASE WHEN … THEN 1 END)`.
5. **Agregaty pomijają NULL-e** (poza `COUNT(*)`). `AVG(comm)` ≠ `AVG(NVL(comm, 0))`.
6. **`COUNT(*)` liczy wiersze, `COUNT(kol)` wartości bez NULL, a `COUNT(DISTINCT kol)` różne wartości.**
7. **Pusty zbiór:** `COUNT` daje 0, pozostałe agregaty NULL. Bez `GROUP BY` zawsze jest jeden wiersz, z `GROUP BY` może nie być żadnego.
8. **`GROUP BY` i `PARTITION BY` wrzucają NULL-e do jednej grupy.**
9. **Uważaj na granice warunków** (`>` vs `>=`): DALLAS odpadł przy rozpiętości dokładnie 300.
10. **Funkcja okienkowa zachowuje wiersze i dopisuje cechę grupy.** Zastępuje schemat „grupuj + złącz z powrotem”.
11. **Funkcji okienkowych nie wolno używać w `WHERE` ani `HAVING`** (`ORA-30483`). Filtruj w zapytaniu zewnętrznym.
12. **`ORDER BY` w `OVER` bez `ROWS` oznacza ramkę `RANGE`**, w której remisy liczą się razem. Dla sum narastających podawaj `ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW`.
13. **Sortując, dodawaj unikalny tie-breaker** (`empno`), bo bez niego wynik przy remisach jest niedeterministyczny.
14. **Dzielenie przez zero w Oracle to błąd** (`ORA-01476`), a nie NULL. Używaj `NULLIF(mianownik, 0)`.
15. **`COALESCE` zwraca pierwszy argument różny od NULL.** **`LAG`/`LEAD` dają wartość z poprzedniego / następnego wiersza.**
