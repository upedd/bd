---
title: "Złączenia, podzapytania, zbiory"
nav_order: 3
---

# SQL (Oracle): złączenia tabel, podzapytania, operacje na zbiorach

Notatki do lekcji o łączeniu tabel („jak łączyć tabele i jak można ich nie łączyć, a i tak dostać co się chce”). Zawierają rozwiązania zadań 1 i 2.

> **Założenie:** baza jest świeżo zbudowana skryptem `demobld.sql`, bez zmian z poprzednich lekcji. Wyniki podaję dla tych danych.

---

## 0. Przypomnienie danych

**`EMP`**: 14 pracowników.

| EMPNO | ENAME  | JOB       | MGR  | HIREDATE  | SAL  | COMM | DEPTNO |
|------:|--------|-----------|-----:|-----------|-----:|-----:|-------:|
| 7369  | SMITH  | CLERK     | 7902 | 17-DEC-80 | 800  |      | 20 |
| 7499  | ALLEN  | SALESMAN  | 7698 | 20-FEB-81 | 1600 | 300  | 30 |
| 7521  | WARD   | SALESMAN  | 7698 | 22-FEB-81 | 1250 | 500  | 30 |
| 7566  | JONES  | MANAGER   | 7839 | 02-APR-81 | 2975 |      | 20 |
| 7654  | MARTIN | SALESMAN  | 7698 | 28-SEP-81 | 1250 | 1400 | 30 |
| 7698  | BLAKE  | MANAGER   | 7839 | 01-MAY-81 | 2850 |      | 30 |
| 7782  | CLARK  | MANAGER   | 7839 | 09-JUN-81 | 2450 |      | 10 |
| 7788  | SCOTT  | ANALYST   | 7566 | 09-DEC-82 | 3000 |      | 20 |
| 7839  | KING   | PRESIDENT |      | 17-NOV-81 | 5000 |      | 10 |
| 7844  | TURNER | SALESMAN  | 7698 | 08-SEP-81 | 1500 | 0    | 30 |
| 7876  | ADAMS  | CLERK     | 7788 | 12-JAN-83 | 1100 |      | 20 |
| 7900  | JAMES  | CLERK     | 7698 | 03-DEC-81 | 950  |      | 30 |
| 7902  | FORD   | ANALYST   | 7566 | 03-DEC-81 | 3000 |      | 20 |
| 7934  | MILLER | CLERK     | 7782 | 23-JAN-82 | 1300 |      | 10 |

**`DEPT`**: 10 ACCOUNTING NEW YORK, 20 RESEARCH DALLAS, 30 SALES CHICAGO, 40 OPERATIONS BOSTON.

Dla zadań ważne są dwie rzeczy:
- **KING nie ma szefa** (`MGR` = NULL).
- **W departamencie 40 nikt nie pracuje.**

---

## 1. Zapytania na wielu tabelach (stary zapis: przecinek w `FROM`)

```sql
SELECT ename, dname, loc
FROM emp, dept
WHERE emp.deptno = dept.deptno;
```

### Jak to działa (model logiczny)

1. **`FROM`** tworzy **iloczyn kartezjański** wszystkich wymienionych tabel, czyli każdy wiersz `emp` z każdym wierszem `dept`: 14 × 4 = **56 wierszy**.
2. **`WHERE`** zostawia tylko wiersze spełniające warunek. Warunek `emp.deptno = dept.deptno` zostawia te pary, w których departament się zgadza, czyli **14 wierszy**.
3. **`SELECT`** wylicza kolumny wyniku.

> To jest **model logiczny**, który pomaga zrozumieć wynik. W praktyce optymalizator nie buduje całego iloczynu kartezjańskiego, tylko wybiera szybszą metodę (nested loops, hash join itd.). Wynik jest jednak zawsze taki, *jakby* go zbudował.

**Wnioski:**
- **Zapomniany warunek złączenia** daje iloczyn kartezjański: 56 wierszy zamiast 14, a każdy pracownik pojawia się w każdym mieście. Przy dużych tabelach (np. 10⁶ × 10⁶) zapytanie praktycznie się nie skończy.
- Przy N tabelach potrzeba zwykle **N − 1 warunków złączenia**.
- **Kolumny o tej samej nazwie w obu tabelach** (tu `deptno`) trzeba poprzedzić nazwą tabeli: `emp.deptno`. Samo `deptno` daje błąd `ORA-00918: column ambiguously defined`. Kolumny występujące tylko w jednej tabeli (`ename`, `loc`) można pisać bez prefiksu, ale prefiks i tak poprawia czytelność.

### Aliasy tabel

```sql
SELECT e.ename, d.dname, d.loc
FROM emp e, dept d
WHERE e.deptno = d.deptno;
```

- **W Oracle alias tabeli zapisuje się bez `AS`.** `FROM emp AS e` to błąd `ORA-00933`. `AS` jest dozwolone tylko przy aliasach kolumn.
- Gdy nadamy alias, **pełna nazwa tabeli przestaje działać** w tym zapytaniu: `emp.deptno` przy `FROM emp e` daje błąd.

### Złączenie tabeli z samą sobą (self-join)

```sql
SELECT A.ename, A.sal, B.ename, B.sal
FROM emp A, emp B
WHERE A.mgr = B.empno;
```

Ta sama tabela występuje dwa razy pod różnymi aliasami. `A` to „pracownik”, a `B` to „jego szef”. Przydaje się, gdy porównujemy wiersze tej samej tabeli.

**Wynik: 13 wierszy zamiast 14.** Brakuje KINGA, bo jego `mgr` to NULL, a `NULL = B.empno` nigdy nie jest prawdą. Żaden wiersz iloczynu kartezjańskiego z KINGIEM jako `A` nie przechodzi przez `WHERE`. Rozwiązaniem jest złączenie zewnętrzne (`LEFT JOIN`).

---

## 2. Rodzaje złączeń (składnia `JOIN … ON`)

```sql
SELECT ... FROM tabela_1 [rodzaj] JOIN tabela_2 ON warunek WHERE ...;
```

| Złączenie | Co zostaje w wyniku |
|---|---|
| `[INNER] JOIN` | tylko pary pasujące do warunku (jak przecinek + `WHERE`) |
| `LEFT [OUTER] JOIN` | wszystkie wiersze z **lewej** tabeli; jeśli nie mają pary, kolumny z prawej dostają NULL |
| `RIGHT [OUTER] JOIN` | wszystkie wiersze z **prawej** tabeli; jeśli nie mają pary, kolumny z lewej dostają NULL |
| `FULL [OUTER] JOIN` | wszystkie wiersze z obu tabel; brakujące strony dostają NULL |
| `CROSS JOIN` | iloczyn kartezjański bez warunku (to samo co przecinek bez `WHERE`) |

> **Doprecyzowanie do materiałów:** `LEFT JOIN` **zachowuje wszystkie wiersze lewej tabeli**. Odrzucane są tylko te wiersze **prawej** tabeli, które nie pasują do niczego po lewej. Łatwo zapamiętać: „LEFT” oznacza, że lewa strona jest nienaruszalna.

Poprawione zapytanie o szefów:
```sql
SELECT A.ename, A.sal, B.ename, B.sal
FROM emp A LEFT JOIN emp B ON A.mgr = B.empno;
```
Teraz jest **14 wierszy**, a KING ma NULL w kolumnach szefa.

- `A LEFT JOIN B` to to samo co `B RIGHT JOIN A`. W praktyce prawie zawsze pisze się `LEFT JOIN`, bo tak łatwiej czytać.
- **Stary zapis złączenia zewnętrznego w Oracle** to `(+)` po stronie, która może być pusta: `WHERE A.mgr = B.empno(+)` oznacza `A LEFT JOIN B`. Można go spotkać w starszym kodzie, ale w nowym lepiej używać `LEFT JOIN`.

### `ON` czy `WHERE`? (najważniejsza pułapka złączeń zewnętrznych)

Przy `INNER JOIN` nie ma znaczenia, czy warunek stoi w `ON`, czy w `WHERE`. **Przy `LEFT JOIN` ma ogromne znaczenie:**

- Warunek w **`ON`** decyduje, **który wiersz prawej tabeli pasuje**. Wiersze lewej tabeli i tak zostają, najwyżej z NULL-ami.
- Warunek w **`WHERE`** jest sprawdzany **po** złączeniu i **odrzuca całe wiersze wyniku**. Warunek na kolumnie prawej tabeli (np. `B.sal > 3000`) odrzuci też wiersze z NULL-ami, więc `LEFT JOIN` po cichu zamieni się w zwykły `JOIN`.

Przykład jest w zadaniu 1.5.

### NATURAL JOIN

```sql
SELECT * FROM emp NATURAL JOIN dept;
```

Łączy tabele **po wszystkich kolumnach o takiej samej nazwie**, tu tylko po `DEPTNO`. Wynik to 14 wierszy, a `deptno` pojawia się w nim **raz**.

**Wnioski:**
- Kolumny użytej w `NATURAL JOIN` **nie można poprzedzić nazwą tabeli**: `emp.deptno` daje błąd `ORA-25155`. Piszemy samo `deptno`.
- **Główne niebezpieczeństwo:** warunek złączenia jest **niewidoczny i zależy od nazw kolumn**. Jeśli ktoś doda do `DEPT` kolumnę, która przypadkiem nazywa się jak kolumna w `EMP` (np. `job` albo `comm`), zapytanie **po cichu zmieni znaczenie** i zacznie zwracać mniej wierszy. To jedna z przyczyn „true story” z lekcji.
- **Self-join przez `NATURAL JOIN` nie zadziała:** `emp NATURAL JOIN emp` łączy po *wszystkich* kolumnach, czyli zwraca wiersze identyczne same ze sobą, a nie pracowników z szefami.
- **Bezpieczniejszy kompromis:** `JOIN … USING (deptno)` jawnie wskazuje kolumnę, a zapis pozostaje krótki.
  ```sql
  SELECT ename, dname, loc FROM emp JOIN dept USING (deptno);
  ```

---

## 3. Zadanie 1: rozwiązania przez złączenia

### 1.1. W jakim mieście pracują sprzedawcy (salesman)?

```sql
SELECT DISTINCT d.loc
FROM emp e JOIN dept d ON e.deptno = d.deptno
WHERE e.job = 'SALESMAN';
```

Wynik: **CHICAGO**.

**Wnioski:**
- Bez `DISTINCT` CHICAGO pojawi się **4 razy**, bo jest 4 sprzedawców. **Złączenie powiela wiersze**: każdy pasujący wiersz `emp` daje osobny wiersz wyniku.
- Warunek `job = 'SALESMAN'` dotyczy filtrowania, a nie złączenia, więc naturalnie stoi w `WHERE`.

### 1.2. Nazwisko przełożonego każdego pracownika

```sql
SELECT e.ename AS pracownik, s.ename AS szef
FROM emp e LEFT JOIN emp s ON e.mgr = s.empno;
```

Wynik (14 wierszy):

| PRACOWNIK | SZEF  |
|-----------|-------|
| SMITH  | FORD  |
| ALLEN  | BLAKE |
| WARD   | BLAKE |
| JONES  | KING  |
| MARTIN | BLAKE |
| BLAKE  | KING  |
| CLARK  | KING  |
| SCOTT  | JONES |
| KING   | *(NULL)* |
| TURNER | BLAKE |
| ADAMS  | SCOTT |
| JAMES  | BLAKE |
| FORD   | JONES |
| MILLER | CLARK |

**Wnioski:**
- To self-join z `LEFT JOIN`. Zwykły `JOIN` zgubiłby KINGA (13 wierszy).
- **Kierunek warunku jest istotny:** `e.mgr = s.empno` oznacza, że `s` jest szefem `e`. Odwrotny warunek `e.empno = s.mgr` dałby **podwładnych** `e`, a pracownik z kilkoma podwładnymi pojawiłby się kilka razy.
- Aliasy `e` (employee) i `s` (szef) czytają się lepiej niż `A` i `B`.

### 1.3. Miasto, w którym pracuje przełożony

```sql
SELECT e.ename AS pracownik, d.loc AS miasto_szefa
FROM emp e
LEFT JOIN emp  s ON e.mgr    = s.empno
LEFT JOIN dept d ON s.deptno = d.deptno;
```

Wynik:

| PRACOWNIK | MIASTO_SZEFA |
|-----------|--------------|
| SMITH  | DALLAS |
| ALLEN  | CHICAGO |
| WARD   | CHICAGO |
| JONES  | NEW YORK |
| MARTIN | CHICAGO |
| BLAKE  | NEW YORK |
| CLARK  | NEW YORK |
| SCOTT  | DALLAS |
| KING   | *(NULL)* |
| TURNER | CHICAGO |
| ADAMS  | DALLAS |
| JAMES  | CHICAGO |
| FORD   | DALLAS |
| MILLER | NEW YORK |

**Wnioski:**
- **Departament bierzemy od szefa (`s.deptno`), a nie od pracownika (`e.deptno`).** To najczęstszy błąd w tym zadaniu. Widać to np. przy JONES-ie: sam pracuje w DALLAS (dział 20), a jego szef KING w NEW YORK.
- **Oba złączenia muszą być `LEFT`.** Pierwszy `LEFT JOIN` daje KINGOWI wiersz z `s.*` = NULL. Gdyby drugie złączenie było zwykłym `JOIN`, warunek `NULL = d.deptno` odrzuciłby KINGA. **Raz rozpoczęty łańcuch złączeń zewnętrznych trzeba ciągnąć dalej `LEFT`-ami.**
- Złączenia wykonują się od lewej do prawej: najpierw `e` z `s`, potem wynik z `d`.

### 1.4. W którym departamencie nikt nie pracuje?

```sql
SELECT d.deptno, d.dname, d.loc
FROM dept d LEFT JOIN emp e ON d.deptno = e.deptno
WHERE e.empno IS NULL;
```

Wynik: **40 OPERATIONS BOSTON**.

**Wnioski:**
- To klasyczny wzorzec **anti-join**: `LEFT JOIN` + `WHERE <kolumna z prawej> IS NULL` zwraca wiersze lewej tabeli, które **nie mają pary**.
- Kolejność tabel ma znaczenie: lewą tabelą musi być `dept`, bo szukamy departamentów.
- W `IS NULL` sprawdzamy kolumnę prawej tabeli, która **nigdy nie jest NULL w prawdziwych danych** (`empno` ma `NOT NULL`). Sprawdzenie np. `e.comm IS NULL` dałoby błędny wynik, bo wielu pracowników ma pustą prowizję.
- Tutaj warunek `IS NULL` **musi** być w `WHERE`. W `ON` nie zadziałałby, bo `ON` nie odrzuca wierszy lewej tabeli.

### 1.5. Imię szefa, jeśli zarabia więcej niż 3000

```sql
SELECT e.ename AS pracownik, s.ename AS szef
FROM emp e LEFT JOIN emp s
     ON e.mgr = s.empno AND s.sal > 3000;
```

Wynik: **JONES, BLAKE, CLARK mają szefa KING**, a pozostałych 11 pracowników ma NULL (razem 14 wierszy).

Szefem zarabiającym ponad 3000 jest tylko KING (5000). FORD i SCOTT zarabiają **dokładnie** 3000, a to nie jest „więcej niż 3000”.

**Wnioski (to jest główna lekcja tego zadania):**
- Warunek `s.sal > 3000` **musi być w `ON`**. Mówi on wtedy „dopasuj szefa tylko, jeśli zarabia > 3000”, a pracownicy bez takiego szefa zostają z NULL-em.
- Ta sama treść w `WHERE`:
  ```sql
  SELECT e.ename, s.ename
  FROM emp e LEFT JOIN emp s ON e.mgr = s.empno
  WHERE s.sal > 3000;     -- ŹLE
  ```
  zwraca **tylko 3 wiersze**. `WHERE` odrzuca wszystkie wiersze, w których `s.sal` jest ≤ 3000 lub NULL, więc `LEFT JOIN` zachowuje się jak zwykły `JOIN`.

### 1.6. Który pracownik pracuje w firmie najdłużej?

Szukamy najwcześniejszej daty zatrudnienia. Rozwiązanie **samymi złączeniami** (anti-join na sobie samej):

```sql
SELECT a.ename, a.hiredate
FROM emp a LEFT JOIN emp b ON b.hiredate < a.hiredate
WHERE b.empno IS NULL;
```

Wynik: **SMITH (17-DEC-80)**.

Zapytanie oznacza: „pracownicy, dla których nie istnieje nikt zatrudniony wcześniej”. Złączenie nie musi więc używać równości. **Warunek w `ON` może być dowolny**, np. `<`.

Rozwiązania alternatywne (prostsze, ale bez złączeń):
```sql
-- podzapytanie z funkcją agregującą MIN
SELECT ename, hiredate FROM emp WHERE hiredate = (SELECT MIN(hiredate) FROM emp);

-- Oracle 12c+: sortowanie i pierwszy wiersz (z remisami)
SELECT ename, hiredate FROM emp ORDER BY hiredate FETCH FIRST 1 ROWS WITH TIES;
```

**Wnioski:**
- **Remisy:** może być kilku pracowników z tą samą najwcześniejszą datą. Rozwiązania z anti-joinem, `MIN` i `WITH TIES` zwracają ich wszystkich. `FETCH FIRST 1 ROWS ONLY` zwróciłby tylko jednego, losowo wybranego. Remis widać w danych np. przy JAMES i FORD (obaj 03-DEC-81).
- **Pułapka z `ROWNUM`:**
  ```sql
  SELECT ename FROM emp WHERE ROWNUM = 1 ORDER BY hiredate;   -- ŹLE
  ```
  `ROWNUM` jest nadawany **przed** sortowaniem, więc zapytanie bierze jakikolwiek pierwszy wiersz i dopiero go sortuje. Poprawnie trzeba najpierw posortować w podzapytaniu: `SELECT * FROM (SELECT … ORDER BY hiredate) WHERE ROWNUM = 1`.

---

## 4. Podzapytania

Podzapytanie (`SELECT` w `SELECT`) może stać prawie wszędzie tam, gdzie stała, jeśli zwraca jedną wartość. Może też stać w `FROM` jako tabela albo w warunkach `IN` / `ANY` / `ALL` / `EXISTS`.

### Podzapytanie skalarne (jedna komórka)

```sql
SELECT * FROM emp WHERE sal > (SELECT sal FROM emp WHERE ename = 'TURNER');
-- sal > 1500: ALLEN, JONES, BLAKE, CLARK, SCOTT, KING, FORD (7 wierszy)
```

- Podzapytanie musi zwrócić **najwyżej jeden wiersz**. Gdy zwróci więcej, dostajemy błąd `ORA-01427: single-row subquery returns more than one row`. Gdyby było dwóch TURNER-ów, zapytanie przestałoby działać.
- Gdy podzapytanie zwróci **zero wierszy**, jego wartość to **NULL**. Wtedy `sal > NULL` nie jest prawdą i wynik jest pusty, ale nie ma błędu.

### Podzapytanie w `FROM` (inline view)

```sql
SELECT * FROM (SELECT * FROM emp WHERE job = 'CLERK') clerks WHERE sal > 2000;
-- wynik pusty: najlepiej opłacany urzędnik (MILLER) zarabia 1300
```

- Wynik podzapytania jest traktowany jak tymczasowa tabela. Alias (`clerks`) jest opcjonalny w Oracle, ale przydaje się do odwołań. Zapisuje się go **bez `AS`**.
- Inline view przydaje się do etapowania: najpierw policz lub przefiltruj, potem filtruj wynik. Typowe zastosowania to `ROWNUM` po sortowaniu (patrz 1.6) albo filtrowanie po kolumnie wyliczonej, której alias inaczej nie działa w `WHERE`.

### `IN`, `ANY`, `ALL`, `EXISTS`

```sql
SELECT * FROM emp WHERE deptno NOT IN (SELECT deptno FROM dept WHERE loc = 'CHICAGO');
-- wszyscy spoza działu 30: 8 osób

SELECT * FROM emp WHERE comm > ANY (SELECT sal FROM emp);
-- comm większa od jakiejkolwiek pensji, czyli od najmniejszej (800): MARTIN (1400)
```

| Konstrukcja | Znaczenie | Odpowiednik |
|---|---|---|
| `x IN (podzapytanie)` | x jest równy któremuś elementowi | `x = ANY (…)` |
| `x > ANY (…)` | x większy od **co najmniej jednego** | `x > MIN(…)` |
| `x > ALL (…)` | x większy od **wszystkich** | `x > MAX(…)` |
| `x NOT IN (…)` | x różny od wszystkich | `x <> ALL (…)` |
| `EXISTS (…)` | podzapytanie zwraca **jakikolwiek** wiersz | – |

`IN` działa też na krotkach (parach wartości):
```sql
SELECT * FROM emp WHERE (job, deptno) IN (SELECT job, deptno FROM emp WHERE ename = 'ALLEN');
-- sprzedawcy z działu 30
```

**Pułapki z NULL i pustymi wynikami:**
- **`NOT IN` z NULL-em w podzapytaniu zwraca zawsze pusty wynik.** `x NOT IN (1, 2, NULL)` oznacza `x<>1 AND x<>2 AND x<>NULL`, a ostatni człon jest UNKNOWN. To samo dotyczy `<> ALL` i `> ALL`, gdy w liście jest NULL.
- **`NOT EXISTS` jest odporny na NULL-e**, dlatego w praktyce jest bezpieczniejszy od `NOT IN`.
- **Pusty wynik podzapytania:** `x > ALL (pusty)` jest **zawsze prawdziwe**, bo „większy od wszystkich zera elementów” to prawda, a `x > ANY (pusty)` jest zawsze fałszywe.
- **Złączenie a `IN`:** złączenie powiela wiersze (1.1 bez `DISTINCT` dał 4× CHICAGO), a `IN` / `EXISTS` **tylko sprawdzają obecność**, więc nie powielają.

### Podzapytania skorelowane (odwołujące się do zapytania zewnętrznego)

```sql
SELECT ename,
       (SELECT loc FROM dept WHERE deptno = emp.deptno) loc
FROM emp;
```

- Podzapytanie jest (logicznie) wykonywane **dla każdego wiersza** zapytania zewnętrznego, z jego wartością `emp.deptno`.
- **Rozwiązywanie nazw:** nazwa kolumny jest szukana najpierw w tabelach **najbliższego** (wewnętrznego) zapytania, a dopiero potem w zewnętrznych. Dlatego w przykładzie `deptno` oznacza `dept.deptno` (tabela wewnętrzna), a `emp.deptno` odwołuje się do zewnętrznego `emp`. Tak należy rozumieć zdanie, że wartości z podzapytania przykrywają te spoza niego.
- **Pułapka:** w self-joinie przez podzapytanie (obie tabele to `emp`) zapis `WHERE empno = mgr` odwołuje się **w obu miejscach do tabeli wewnętrznej**. Zewnętrzny wiersz nie jest wtedy w ogóle użyty. **Zawsze używaj aliasów** (`s.empno = e.mgr`).
- Podzapytania skorelowane mogą być wolne przy dużych tabelach, a wiele zagnieżdżeń utrudnia czytanie. Optymalizator często sam przepisuje je na złączenia, ale nie zawsze.

---

## 5. Zadanie 2: te same pytania bez złączeń w `FROM`

Używamy podzapytań: w `WHERE` (`IN`, `EXISTS`, `=`) i w `SELECT` (podzapytania skalarne).

### 2.1. W jakim mieście pracują sprzedawcy?

```sql
SELECT loc
FROM dept
WHERE deptno IN (SELECT deptno FROM emp WHERE job = 'SALESMAN');
```

Wynik: **CHICAGO**.

**Wniosek:** tutaj **nie trzeba `DISTINCT`**. Każdy wiersz `dept` jest sprawdzany raz („czy jego numer jest na liście?”), więc wiersze się nie powielają, w przeciwieństwie do złączenia z 1.1.

### 2.2. Nazwisko przełożonego

```sql
SELECT e.ename AS pracownik,
       (SELECT s.ename FROM emp s WHERE s.empno = e.mgr) AS szef
FROM emp e;
```

Wynik taki sam jak w 1.2 (14 wierszy, KING ma NULL).

**Wnioski:**
- Podzapytanie skalarne w `SELECT` **samo zachowuje się jak `LEFT JOIN`**. Gdy nie znajdzie wiersza (KING), zwraca NULL, a wiersz pracownika zostaje.
- Działa to, dopóki `empno` jest unikalne. Tabela **nie ma klucza głównego**, więc gdyby ktoś wstawił dwóch pracowników z tym samym `empno`, zapytanie dla ich podwładnych skończyłoby się błędem `ORA-01427`. Złączenie w takiej sytuacji nie zgłosi błędu, tylko po cichu zdubluje wiersze.

### 2.3. Miasto, w którym pracuje przełożony

```sql
SELECT e.ename AS pracownik,
       (SELECT d.loc
          FROM dept d
         WHERE d.deptno = (SELECT s.deptno FROM emp s WHERE s.empno = e.mgr)
       ) AS miasto_szefa
FROM emp e;
```

Wynik taki sam jak w 1.3.

**Wnioski:**
- Dwa poziomy zagnieżdżenia: najwnętrzniejsze podzapytanie znajduje dział szefa, a środkowe znajduje miasto tego działu.
- Odwołanie `e.mgr` sięga **dwa poziomy w górę**. Oracle na to pozwala w `WHERE` zagnieżdżonego podzapytania.
- Dla KINGA najwnętrzniejsze podzapytanie zwraca NULL, potem `d.deptno = NULL` nie pasuje do niczego, więc wynikiem jest NULL. Nie trzeba niczego specjalnie obsługiwać.
- To dobrze pokazuje zdanie z lekcji o małej czytelności podzapytań. Wersja z dwoma `LEFT JOIN` (1.3) jest wyraźnie czytelniejsza.

### 2.4. W którym departamencie nikt nie pracuje?

```sql
-- NOT EXISTS (zalecane)
SELECT * FROM dept d
WHERE NOT EXISTS (SELECT 1 FROM emp e WHERE e.deptno = d.deptno);

-- NOT IN (działa tu, ale jest kruche)
SELECT * FROM dept
WHERE deptno NOT IN (SELECT deptno FROM emp);

-- MINUS (operacja na zbiorach, patrz punkt 6)
SELECT deptno FROM dept
MINUS
SELECT deptno FROM emp;
```

Wynik: **40 OPERATIONS BOSTON** (w wersji z `MINUS` sam numer 40).

**Wnioski:**
- Wersja z `NOT IN` działa **tylko dlatego, że żaden pracownik nie ma `deptno` = NULL**. Wystarczy jeden taki wiersz, np. `INSERT INTO emp (empno, ename) VALUES (9999, 'NOWY')`, a zapytanie zwróci **pusty wynik**. Wersja z `NOT EXISTS` dalej zwróci 40.
- W `EXISTS` nie ma znaczenia, co wybieramy w `SELECT`. Liczy się tylko to, czy jest jakikolwiek wiersz. Konwencja to `SELECT 1` albo `SELECT *`.

### 2.5. Imię szefa, jeśli zarabia więcej niż 3000

```sql
SELECT e.ename AS pracownik,
       (SELECT s.ename FROM emp s WHERE s.empno = e.mgr AND s.sal > 3000) AS szef
FROM emp e;
```

Wynik taki sam jak w 1.5: JONES, BLAKE, CLARK mają szefa KING, a reszta NULL.

**Wniosek:** w podzapytaniu skalarnym nie ma pułapki `ON` vs `WHERE`. Dodatkowy warunek naturalnie oznacza „znajdź szefa, ale tylko takiego, który zarabia > 3000”, a w przeciwnym razie NULL.

### 2.6. Kto pracuje najdłużej?

```sql
-- funkcja MIN
SELECT ename, hiredate FROM emp
WHERE hiredate = (SELECT MIN(hiredate) FROM emp);

-- ALL
SELECT ename, hiredate FROM emp
WHERE hiredate <= ALL (SELECT hiredate FROM emp);

-- NOT EXISTS: nie istnieje nikt zatrudniony wcześniej
SELECT a.ename, a.hiredate FROM emp a
WHERE NOT EXISTS (SELECT 1 FROM emp b WHERE b.hiredate < a.hiredate);
```

Wynik: **SMITH (17-DEC-80)**.

**Wnioski:**
- W wersji z `ALL` znak musi być **`<=`**, a nie `<`. Lista zawiera też datę samego SMITH-a, a nikt nie jest wcześniejszy od samego siebie, więc `<` dałby pusty wynik.
- **Odporność na NULL:** gdyby jakiś pracownik miał pustą `hiredate` (np. HEISENBERG z poprzedniej lekcji, wstawiony bez daty), to:
  - `MIN` **pomija NULL-e**, więc wersja z `MIN` dalej działa,
  - `<= ALL` dostaje NULL na liście, więc wynik jest **pusty**,
  - `NOT EXISTS` dalej działa, ale zwróci **też** pracownika z NULL-em, bo dla niego `b.hiredate < NULL` nigdy nie jest prawdą. Trzeba dopisać `AND a.hiredate IS NOT NULL`.
- Wersja `NOT EXISTS` to dokładnie ta sama logika co anti-join z 1.6, tylko zapisana podzapytaniem.

### Złączenia czy podzapytania? Porównanie

| | Złączenie | Podzapytanie |
|---|---|---|
| Kolumny z obu tabel w wyniku | naturalnie | tylko przez podzapytanie skalarne w `SELECT` (jedna kolumna na podzapytanie) |
| Powielanie wierszy | tak (trzeba pilnować `DISTINCT`) | `IN`/`EXISTS` nie powielają |
| Brak dopasowania | `LEFT JOIN` | skalarne samo daje NULL |
| Więcej niż jedno dopasowanie | wiele wierszy | skalarne: błąd `ORA-01427` |
| „Nie istnieje” | `LEFT JOIN … IS NULL` | `NOT EXISTS` (czytelniej) |
| Czytelność przy wielu tabelach | lepsza | spada z każdym poziomem |

---

## 6. Operacje na wynikach zapytań (zbiorowe)

| Operator | Znaczenie |
|---|---|
| `UNION` | suma (bez powtórzeń) |
| `UNION ALL` | suma z powtórzeniami (szybsza, bo nie usuwa duplikatów) |
| `INTERSECT` | część wspólna |
| `MINUS` | różnica (w standardzie SQL: `EXCEPT`) |

```sql
(SELECT ename, job, deptno FROM emp WHERE job = 'CLERK')
INTERSECT
(SELECT ename, job, emp.deptno FROM emp, dept
  WHERE emp.deptno = dept.deptno AND loc = 'CHICAGO');
```

Wynik: **JAMES, CLERK, 30**, czyli urzędnik, który pracuje w Chicago. To samo prościej: `WHERE job = 'CLERK' AND deptno IN (SELECT deptno FROM dept WHERE loc = 'CHICAGO')`.

**Zasady i wnioski:**
- Oba zapytania muszą mieć **tę samą liczbę kolumn o zgodnych typach**. Liczy się **pozycja** kolumny, a nie nazwa: pierwsza z pierwszą, druga z drugą.
- **Nazwy kolumn wyniku** pochodzą z pierwszego zapytania.
- `ORDER BY` może wystąpić **tylko raz, na samym końcu** całego wyrażenia i dotyczy całego wyniku.
- Operatory zbiorowe **usuwają duplikaty** (poza `UNION ALL`).
- **ALL a wersja Oracle:** dopisanie `ALL` działa od zawsze tylko przy `UNION ALL`. `INTERSECT ALL`, `MINUS ALL` i słowo `EXCEPT` pojawiły się w Oracle dopiero w wersji **21c**. W starszych wersjach są błędem.
- **NULL w operacjach zbiorowych:** w przeciwieństwie do `=` operatory zbiorowe traktują dwa NULL-e jako **równe**. `MINUS` i `INTERSECT` są więc odporne na pułapkę NULL-i, z którą ma problem `NOT IN`.
- `UNION` przydaje się do łączenia wyników „z różnych źródeł” lub warunków, np. lista „pracownicy z działu 10 oraz wszyscy kierownicy”. Często wystarczy jednak `OR`.

---

## 7. Ściągawka: najważniejsze wnioski z lekcji

1. **`FROM a, b` bez warunku złączenia daje iloczyn kartezjański** (14 × 4 = 56). Przy N tabelach potrzeba N − 1 warunków złączenia.
2. **Kolumny o powtarzającej się nazwie poprzedzamy nazwą lub aliasem tabeli.** W Oracle alias tabeli zapisuje się **bez `AS`**.
3. **Zwykłe złączenie gubi wiersze bez pary** (np. KINGA bez szefa). Aby je zachować, używamy `LEFT JOIN`.
4. **Raz rozpoczęty łańcuch `LEFT JOIN` ciągnij dalej `LEFT`-ami**, bo inaczej zwykły `JOIN` odrzuci wiersze z NULL-ami.
5. **Przy `LEFT JOIN` warunki na prawą tabelę stawiaj w `ON`.** W `WHERE` zamieniają złączenie w zwykły `JOIN`.
6. **„Nie istnieje” zapisuj jako `LEFT JOIN … WHERE prawa.pk IS NULL` albo `NOT EXISTS`.** Unikaj `NOT IN`, bo jeden NULL w podzapytaniu daje pusty wynik.
7. **Warunek złączenia nie musi być równością** (np. `b.hiredate < a.hiredate`).
8. **Złączenie powiela wiersze, a `IN`/`EXISTS` nie.**
9. **Podzapytanie skalarne:** zero wierszy daje NULL, więcej niż jeden wiersz daje błąd `ORA-01427`.
10. **W podzapytaniu nazwy wiążą się najpierw z tabelą wewnętrzną.** Zawsze używaj aliasów.
11. **`> ANY` znaczy więcej niż minimum, a `> ALL` więcej niż maksimum.** `ALL` na pustym zbiorze jest zawsze prawdziwe.
12. **`NATURAL JOIN` łączy po wszystkich kolumnach o tej samej nazwie.** Jest wygodny, ale niejawny i kruchy. Bezpieczniejszy jest `JOIN … USING (kol)`.
13. **Przy szukaniu minimum lub maksimum pamiętaj o remisach.** `ROWNUM` jest nadawany przed `ORDER BY`.
14. **Operatory zbiorowe dopasowują kolumny po pozycji, usuwają duplikaty i traktują NULL-e jako równe.** `ORDER BY` stoi tylko na końcu. `INTERSECT ALL` i `MINUS ALL` działają dopiero od Oracle 21c.
