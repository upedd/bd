---
title: "Zapytania i modyfikacja danych"
nav_order: 2
---

# SQL (Oracle): zapytania, modyfikacja danych, tworzenie tabel, funkcje wbudowane

Notatki do lekcji o `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `CREATE TABLE` i funkcjach wbudowanych. Zawierają rozwiązania zadań 3–5.

> **Założenie:** baza jest świeżo zbudowana skryptem `demobld.sql` (tabele `EMP`, `DEPT`, `BONUS`, `SALGRADE`, `DUMMY`). Wyniki zadania 3 i 5 są podane dla tych danych. Zadanie 4 zmienia dane, więc przy wynikach zadania 5 opisuję też, co się zmieni po jego wykonaniu.

---

## 0. Dane, na których pracujemy

### Tabela `EMP` (pracownicy)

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

### Tabela `DEPT` (departamenty)

| DEPTNO | DNAME      | LOC      |
|-------:|------------|----------|
| 10     | ACCOUNTING | NEW YORK |
| 20     | RESEARCH   | DALLAS   |
| 30     | SALES      | CHICAGO  |
| 40     | OPERATIONS | BOSTON   |

### Struktura drzewa przełożonych (kolumna `MGR`)

```
KING (7839, PRESIDENT)
├── JONES (7566)
│   ├── SCOTT (7788)
│   │   └── ADAMS (7876)
│   └── FORD (7902)
│       └── SMITH (7369)
├── BLAKE (7698)
│   ├── ALLEN, WARD, MARTIN, TURNER, JAMES
└── CLARK (7782)
    └── MILLER (7934)
```

**Ważne cechy tej bazy** (wynikają ze skryptu i mają znaczenie w zadaniach):
- Jedynym ograniczeniem w `EMP` jest `EMPNO NOT NULL`. **Nie ma kluczy głównych, kluczy obcych, `UNIQUE` ani `CHECK`.** Baza przyjmie więc duplikaty numerów, nieistniejące departamenty i nieistniejących szefów.
- `JOB` to `VARCHAR2(9)`, `ENAME` to `VARCHAR2(10)`, `EMPNO` to `NUMBER(4)` (najwyżej 9999), `LOC` to `VARCHAR2(13)`.
- Daty wstawiono jako tekst, np. `'17-DEC-80'`. Działa to tylko dzięki `NLS_LANGUAGE = AMERICAN` i `NLS_TERRITORY = AMERICA` ustawionym na początku skryptu.
- Skrypt kończy się `COMMIT`, więc dane początkowe są zatwierdzone.

---

## 1. SELECT: wybieranie danych

### Składnia

```sql
SELECT kolumny FROM tabela WHERE warunki ORDER BY kolumny;
```

```sql
SELECT * FROM emp;
SELECT ename AS imie, sal AS pensja FROM emp WHERE job = 'MANAGER' ORDER BY pensja;
```

- `kolumna AS alias` zmienia nagłówek kolumny w wyniku. `AS` można pominąć: `ename imie`.
- `ORDER BY` sortuje domyślnie rosnąco (`ASC`), a `DESC` sortuje malejąco. Można podać kilka kolumn: `ORDER BY deptno, sal DESC`.
- **Bez `ORDER BY` kolejność wierszy jest nieokreślona.** Nie wolno zakładać, że będzie taka jak przy wstawianiu.
- `DISTINCT` usuwa powtarzające się wiersze wyniku: `SELECT DISTINCT deptno FROM emp;` zwraca 10, 20, 30.

### Kolejność wykonywania zapytania (ważne!)

Zapytanie jest pisane w kolejności `SELECT … FROM … WHERE … ORDER BY`, ale baza wykonuje je tak:

```
FROM  →  WHERE  →  SELECT (tu powstają aliasy)  →  DISTINCT  →  ORDER BY
```

Konsekwencje:
- Alias **działa w `ORDER BY`**: `ORDER BY pensja` jest poprawne.
- Alias **nie działa w `WHERE`**: `WHERE pensja > 1000` zwróci błąd `ORA-00904: invalid identifier`. Trzeba napisać `WHERE sal > 1000`.

### Funkcje i operatory

- Arytmetyczne: `+ - * /`, `ABS`, `ROUND`, `TRUNC`, `MOD`, `SIN`, `POWER`, …
- Napisowe: `CONCAT`, `||`, `LOWER`, `UPPER`, `INITCAP`, `SUBSTR`, `LENGTH`, …
- Można ich używać w `SELECT`, w `WHERE` i w `ORDER BY`.
- Porównania: `=`, `<>` (lub `!=`), `<`, `>`, `<=`, `>=`.
- Spójniki: `AND`, `OR`, `NOT`. **`AND` ma wyższy priorytet niż `OR`**, więc warto używać nawiasów.
- `IN (a, b, c)` sprawdza przynależność do listy.
- `BETWEEN a AND b` obejmuje **oba końce** przedziału (to `>= a AND <= b`).
- `LIKE` dopasowuje wzorce: `%` oznacza dowolny ciąg znaków (także pusty), a `_` dokładnie jeden znak.

```sql
SELECT * FROM emp WHERE job LIKE '%A_ER';
-- pasuje 'MANAGER' (…A-G-E-R), więc wynik to JONES, BLAKE, CLARK
```

### Słownik danych: jakie mam tabele?

```sql
SELECT table_name FROM user_tables;
```

`USER_TABLES` to widok systemowy z opisem tabel bieżącego użytkownika. Podobne widoki to `USER_TAB_COLUMNS` (kolumny) i `USER_CONSTRAINTS` (ograniczenia). Strukturę tabeli szybko pokazuje też polecenie `DESC emp`, ale to polecenie SQL*Plus, a nie SQL.

---

## 2. Zadanie 3: rozwiązania

### 3.1. Wszyscy urzędnicy (clerk)

```sql
SELECT * FROM emp WHERE job = 'CLERK';
```

Wynik: **SMITH, ADAMS, JAMES, MILLER** (4 wiersze).

**Wnioski:**
- Porównanie napisów w Oracle **rozróżnia wielkość liter**: `job = 'clerk'` zwróci 0 wierszy. Jeśli nie wiemy, jak zapisano dane, piszemy `WHERE UPPER(job) = 'CLERK'`.
- Literały tekstowe zapisuje się w **apostrofach** (`'CLERK'`). Cudzysłowy (`"CLERK"`) oznaczają nazwę kolumny lub tabeli.

### 3.2. Miasta, w których firma ma departamenty

```sql
SELECT DISTINCT loc FROM dept;
```

Wynik: **NEW YORK, DALLAS, CHICAGO, BOSTON**.

**Wnioski:**
- Bez `DISTINCT` miasto powtórzyłoby się, gdyby miało dwa departamenty. Tu powtórzeń nie ma, ale `DISTINCT` zabezpiecza na przyszłość.
- Departament 40 (BOSTON) **nie ma żadnych pracowników**. Jeśli „departament” rozumiemy jako „miejsce, gdzie ktoś pracuje”, BOSTON trzeba pominąć:
  ```sql
  SELECT DISTINCT loc FROM dept WHERE deptno IN (SELECT deptno FROM emp);
  -- NEW YORK, DALLAS, CHICAGO
  ```

### 3.3. Imię zaczyna się na T i pensja 1500–2000 albo analityk

```sql
SELECT ename, sal, job
FROM emp
WHERE (ename LIKE 'T%' AND sal BETWEEN 1500 AND 2000)
   OR job = 'ANALYST';
```

Wynik:

| ENAME  | SAL  | JOB      |
|--------|-----:|----------|
| SCOTT  | 3000 | ANALYST  |
| TURNER | 1500 | SALESMAN |
| FORD   | 3000 | ANALYST  |

**Wnioski:**
- TURNER zarabia dokładnie 1500 i jest w wyniku, bo **`BETWEEN` obejmuje końce przedziału**.
- Nawiasy są tu formalnie zbędne, bo `AND` wiąże silniej niż `OR`. Warto je jednak pisać, bo zapytanie jest czytelniejsze i trudniej o pomyłkę. Bez nawiasów i z odwrotną kolejnością warunków łatwo napisać coś innego, niż się chciało, np. `ename LIKE 'T%' AND sal BETWEEN 1500 AND 2000 OR job = 'ANALYST' AND …`.
- `'T%'` to imię zaczynające się na T, a `'%T%'` to imię zawierające T.

### 3.4. Pracownicy bez szefa

```sql
SELECT ename FROM emp WHERE mgr IS NULL;
```

Wynik: **KING**.

**Wnioski: NULL to pułapka!**
- `WHERE mgr = NULL` zwraca **0 wierszy**. `NULL` oznacza „wartość nieznaną”, więc każde porównanie z nim (`=`, `<>`, `<`, …) daje wynik `UNKNOWN`, a nie `TRUE`. SQL ma **logikę trójwartościową** (TRUE / FALSE / UNKNOWN), a `WHERE` przepuszcza tylko TRUE.
- Do sprawdzania NULL służą wyłącznie `IS NULL` i `IS NOT NULL`.
- Do zamiany NULL na wartość służą `NVL(wyrażenie, wartość_zastępcza)` i `NVL2(wyr, gdy_nie_null, gdy_null)`.

### 3.5. Numery pracowników mających podwładnych, malejąco

Pracownik ma podwładnych, gdy jego numer występuje w kolumnie `MGR` u kogoś innego.

**Sposób 1: wartości z kolumny `mgr`:**
```sql
SELECT DISTINCT mgr
FROM emp
WHERE mgr IS NOT NULL
ORDER BY mgr DESC;
```

**Sposób 2: podzapytanie (bardziej „po ludzku”):**
```sql
SELECT empno
FROM emp
WHERE empno IN (SELECT mgr FROM emp)
ORDER BY empno DESC;
```

Wynik: **7902, 7839, 7788, 7782, 7698, 7566** (FORD, KING, SCOTT, CLARK, BLAKE, JONES).

**Wnioski:**
- W sposobie 1 `WHERE mgr IS NOT NULL` jest konieczne, bo inaczej w wyniku pojawi się pusty wiersz (NULL od KINGA). Oracle przy sortowaniu traktuje NULL jak wartość **największą**: przy `ASC` NULL-e są na końcu, a przy `DESC` **na początku**. Można to zmienić klauzulą `NULLS FIRST` / `NULLS LAST`.
- `DISTINCT` jest potrzebne, bo np. 7698 (BLAKE) jest szefem pięciu osób.
- **Pułapka z `NOT IN`:** odwrotne pytanie („kto nie ma podwładnych”) zapisane jako
  ```sql
  SELECT empno FROM emp WHERE empno NOT IN (SELECT mgr FROM emp);
  ```
  zwraca **0 wierszy**! Lista z podzapytania zawiera NULL (od KINGA), a `x NOT IN (…, NULL)` daje zawsze UNKNOWN. Poprawnie:
  ```sql
  SELECT empno FROM emp WHERE empno NOT IN (SELECT mgr FROM emp WHERE mgr IS NOT NULL);
  ```

### 3.6. Kolumna `starszy`: 1 / 0 / -1

1 oznacza, że pracownik ma mniejszy `empno` niż jego szef, 0 że większy, a -1 że nie ma szefa.

```sql
SELECT e.*,
       CASE
         WHEN mgr IS NULL  THEN -1
         WHEN empno < mgr  THEN 1
         ELSE 0
       END AS starszy
FROM emp e;
```

Alternatywa w stylu Oracle (`NVL2`):
```sql
SELECT e.*,
       NVL2(mgr, CASE WHEN empno < mgr THEN 1 ELSE 0 END, -1) AS starszy
FROM emp e;
```

Wynik (fragment):

| ENAME  | EMPNO | MGR  | starszy |
|--------|------:|-----:|--------:|
| SMITH  | 7369  | 7902 | 1  |
| ALLEN  | 7499  | 7698 | 1  |
| WARD   | 7521  | 7698 | 1  |
| JONES  | 7566  | 7839 | 1  |
| MARTIN | 7654  | 7698 | 1  |
| BLAKE  | 7698  | 7839 | 1  |
| CLARK  | 7782  | 7839 | 1  |
| SCOTT  | 7788  | 7566 | 0  |
| KING   | 7839  |      | -1 |
| TURNER | 7844  | 7698 | 0  |
| ADAMS  | 7876  | 7788 | 0  |
| JAMES  | 7900  | 7698 | 0  |
| FORD   | 7902  | 7566 | 0  |
| MILLER | 7934  | 7782 | 0  |

**Wnioski:**
- `CASE WHEN … THEN … ELSE … END` to SQL-owy „if”. Warunki są sprawdzane **po kolei**, a wygrywa pierwszy prawdziwy.
- **Kolejność gałęzi ma znaczenie:** sprawdzenie `mgr IS NULL` musi być pierwsze. Gdyby pierwsza była gałąź `empno < mgr`, to dla KINGA warunek dałby UNKNOWN (nie TRUE) i KING trafiłby do `ELSE`, czyli dostałby 0 zamiast -1.
- W treści zadania `'-1'` jest w apostrofach, ale **wszystkie gałęzie `CASE` muszą zwracać ten sam typ**. Mieszanie liczb 1 i 0 z napisem `'-1'` daje błąd `ORA-00932: inconsistent datatypes`. Dlatego używamy liczby -1.
- `e.*` z aliasem tabeli pozwala dopisać kolumnę obok gwiazdki. Samo `SELECT *, CASE …` w Oracle jest błędem.

### 3.7. Sinus liczby 3.14

```sql
SELECT SIN(3.14) FROM dual;
```

Wynik: **≈ 0.0015926529**.

**Wnioski:**
- W Oracle `SELECT` **musi mieć `FROM`**. Do obliczeń niezwiązanych z żadną tabelą służy systemowa tabela **`DUAL`** (jeden wiersz, jedna kolumna). Skrypt tworzy też własną jednowierszową tabelę `DUMMY`, więc `SELECT SIN(3.14) FROM dummy;` też zadziała.
- Funkcje trygonometryczne przyjmują **radiany**. 3.14 to prawie π, dlatego wynik jest bliski zera (sin π = 0). Różnica π − 3.14 ≈ 0.00159, a dla małych x sin x ≈ x.

---

## 3. INSERT, UPDATE, DELETE: modyfikacja danych

### INSERT

```sql
INSERT INTO tabela VALUES (wartość, wartość, ...);                 -- wszystkie kolumny, w kolejności z definicji
INSERT INTO tabela (kol1, kol2, ...) VALUES (wartość1, wartość2, ...); -- tylko wybrane kolumny
```

- Kolumny pominięte w drugiej formie dostają wartość **domyślną** (`DEFAULT`), a jeśli jej nie ma, to `NULL`.
- **Dobra praktyka:** zawsze podawać listę kolumn. Wtedy zapytanie nie psuje się po `ALTER TABLE … ADD` ani po zmianie kolejności kolumn.

Wstawianie wyniku zapytania (liczba i typy kolumn muszą się zgadzać):
```sql
INSERT INTO emp (empno, ename, job, hiredate, sal, deptno)
    SELECT empno + 1000, CONCAT('MRS.', ename), 'PIZZA GUY', sysdate, 500, 10
    FROM emp WHERE job = 'SALESMAN';
```
- `SYSDATE` to bieżąca data **i godzina** serwera.
- `CONCAT` w Oracle przyjmuje **tylko 2 argumenty**. Przy większej liczbie wygodniejszy jest operator `||`: `'MRS.' || ename`.

### UPDATE

```sql
UPDATE tabela SET kol = wartość, kol = wartość, ... WHERE warunek;
```
```sql
UPDATE emp SET sal = sal/2;                                     -- wszyscy!
UPDATE emp SET job = 'CLERK', deptno = 30 WHERE ename = 'JONES';
```
- Po prawej stronie `=` można używać kolumn: `sal = sal * 1.1`. Wszystkie wyrażenia liczą się na **starych** wartościach wiersza.
- **Brak `WHERE` oznacza zmianę WSZYSTKICH wierszy.**

### DELETE

```sql
DELETE FROM tabela WHERE warunek;
```
```sql
DELETE FROM emp  WHERE deptno = 30;   -- najpierw pracownicy
DELETE FROM dept WHERE deptno = 30;   -- potem departament
```
- Kolejność ma sens: najpierw dane „zależne”, potem „nadrzędne”. Przy kluczu obcym odwrotna kolejność skończyłaby się błędem. Tutaj klucza obcego nie ma, więc baza przyjęłaby obie kolejności.
- `DELETE` bez `WHERE` kasuje wszystkie wiersze, ale tabela zostaje. Całą tabelę usuwa `DROP TABLE`.

### Transakcje: COMMIT i ROLLBACK

- Zmiany z `INSERT`/`UPDATE`/`DELETE` są w Oracle **tymczasowe**, dopóki nie wykonamy `COMMIT`. Do tego czasu widzi je tylko nasza sesja.
- `ROLLBACK` cofa wszystkie niezatwierdzone zmiany. Daje to bezpieczny sposób na testowanie zadań.
- **Uwaga:** polecenia DDL (`CREATE`, `ALTER`, `DROP`) wykonują **niejawny `COMMIT`**. Po `CREATE TABLE` nie da się już cofnąć wcześniejszych `INSERT`/`UPDATE`/`DELETE`.
- **Dobra praktyka przed `UPDATE`/`DELETE`:** najpierw uruchomić `SELECT * FROM … WHERE <ten sam warunek>`, żeby zobaczyć, które wiersze zostaną zmienione.

> **Poprawka do materiałów:** w przykładzie `UPDATE emp SET sal = sal/2;   # :(` znak `#` **nie jest komentarzem w SQL**. W Oracle komentarze to `-- do końca linii` albo `/* blokowy */`.

---

## 4. Zadanie 4 (część I, DML): rozwiązania

Kroki są od siebie zależne, więc wykonujemy je **po kolei**.

> Jeśli wcześniej wykonano przykłady z lekcji (dział 50 `SUPPLY`, HEISENBERG o numerze 8000, „pizza guys” 8499–8844), numery mogą się powtórzyć. **Baza tego nie zablokuje**, bo nie ma kluczy głównych. Dlatego poniżej używam działu 50 z zastrzeżeniem i swojego numeru 8888, który na pewno jest wolny.

### 4.1. Departament IT z Warszawy

```sql
INSERT INTO dept (deptno, dname, loc) VALUES (50, 'IT', 'WARSZAWA');
```

Wersja odporna na zajęty numer, która sama wylicza kolejny wolny numer:
```sql
INSERT INTO dept (deptno, dname, loc)
    SELECT MAX(deptno) + 10, 'IT', 'WARSZAWA' FROM dept;
```

**Wnioski:**
- Na świeżej bazie numer 50 jest wolny. Ponieważ `DEPT` nie ma klucza głównego, drugi departament 50 zostałby **wstawiony bez błędu**, a późniejsze złączenia `emp`–`dept` zaczęłyby dublować wiersze.
- `DEPTNO` to `NUMBER(2)`, więc numery departamentów mieszczą się w zakresie do 99.

### 4.2. Ja jako informatyk w IT, bez przełożonego, pensja 2000

```sql
INSERT INTO emp (empno, ename, job, mgr, hiredate, sal, comm, deptno)
VALUES (8888, 'KOWALSKI', 'DEVELOPER', NULL, SYSDATE, 2000, NULL,
        (SELECT deptno FROM dept WHERE dname = 'IT'));
```
(`KOWALSKI` zastąp własnym nazwiskiem, najwyżej 10 znaków.)

**Wnioski:**
- **Długość pól:** `JOB` to `VARCHAR2(9)`. `'INFORMATYK'` (10 znaków) i `'PROGRAMMER'` (10 znaków) **się nie zmieszczą**, a Oracle zwróci `ORA-12899: value too large for column`. Mieszczą się np. `'DEVELOPER'` (9) albo `'IT'`. Tak samo `ENAME` ma najwyżej 10 znaków.
- `EMPNO` to `NUMBER(4)`, więc najwyżej 9999.
- „Bez przełożonego” oznacza `mgr = NULL`. Można to zapisać jawnie albo po prostu pominąć kolumnę.
- **Podzapytanie skalarne w `VALUES`** (`SELECT deptno FROM dept WHERE dname = 'IT'`) pozwala nie wpisywać numeru „na sztywno”. Musi ono zwrócić **dokładnie jeden wiersz**. Przy dwóch departamentach IT dostaniemy błąd `ORA-01427: single-row subquery returns more than one row`.

### 4.3. Podwyżka o 23% podatku

```sql
UPDATE emp SET sal = sal * 1.23 WHERE empno = 8888;
```

Nowa pensja: **2000 × 1.23 = 2460**.

**Wnioski:**
- Podwyżka „o kwotę podatku 23%” to `sal + sal * 0.23`, czyli `sal * 1.23`.
- Wiersz identyfikujemy po **unikalnym `empno`**, a nie po nazwisku, bo nazwiska mogą się powtarzać (zobacz 4.5).
- Bez `WHERE` podwyżkę dostaliby wszyscy.

### 4.4. Skasuj wszystkich, którzy zarabiają więcej niż ja

```sql
-- najpierw sprawdzamy, kogo skasujemy:
SELECT ename, sal FROM emp WHERE sal > (SELECT sal FROM emp WHERE empno = 8888);

-- potem kasujemy:
DELETE FROM emp WHERE sal > (SELECT sal FROM emp WHERE empno = 8888);
```
(Prostsza wersja: `DELETE FROM emp WHERE sal > 2460;`.)

Usunięte zostaną: **JONES (2975), BLAKE (2850), SCOTT (3000), KING (5000), FORD (3000)**, czyli 5 wierszy. CLARK (2450) zostaje, bo zarabia mniej niż 2460.

Zostaje 10 osób: SMITH, ALLEN, WARD, MARTIN, CLARK, TURNER, ADAMS, JAMES, MILLER i ja.

**Wnioski:**
- Wersja z podzapytaniem jest lepsza od wpisania 2460, bo zadziała przy każdej mojej pensji.
- Oracle liczy podzapytanie na **stanie danych z początku polecenia** (spójność odczytu na poziomie polecenia), więc kasowanie wierszy w trakcie nie zmienia progu.
- **Kolejność kroków jest ważna:** gdyby 4.4 wykonać przed 4.3, próg wynosiłby 2000 i skasowano by dodatkowo CLARK-a (2450). Wynik zależy więc od tego, co już zostało wykonane.
- **Utrata spójności danych:** po skasowaniu szefów wielu pracowników wskazuje w `MGR` na **nieistniejące osoby**. Na przykład SMITH wskazuje na 7902 (FORD), ALLEN, WARD, MARTIN, TURNER i JAMES na 7698 (BLAKE), ADAMS na 7788 (SCOTT), a CLARK na 7839 (KING). Baza na to pozwoliła, bo **nie ma klucza obcego** `mgr → empno`. Z kluczem obcym `DELETE` skończyłby się błędem albo (przy `ON DELETE SET NULL`) wyzerowałby `MGR` podwładnym.

### 4.5. Bliźniak Millera (numer 8015) i podział pensji

```sql
-- 1) kopia wiersza Millera z nowym numerem (bez przepisywania danych ręcznie)
INSERT INTO emp (empno, ename, job, mgr, hiredate, sal, comm, deptno)
    SELECT 8015, ename, job, mgr, hiredate, sal, comm, deptno
    FROM emp
    WHERE empno = 7934;

-- 2) osobnym zapytaniem dzielimy pensję obu Millerów na pół
UPDATE emp SET sal = sal / 2 WHERE ename = 'MILLER';
```

Wynik: **dwóch pracowników MILLER (7934 i 8015), każdy z pensją 650** (wcześniej jeden miał 1300).

**Wnioski:**
- `INSERT … SELECT` z jedną stałą (`8015`) i resztą kolumn ze źródła to standardowy sposób **kopiowania wiersza**.
- W `INSERT … SELECT` w Oracle nawiasy wokół `SELECT` są opcjonalne.
- **Kolejność kroków ma znaczenie:** gdyby najpierw podzielić pensję (`WHERE ename = 'MILLER'` trafia wtedy tylko w jeden wiersz), a potem skopiować wiersz, obaj też mieliby po 650. Gdyby jednak po skopiowaniu użyć `WHERE empno = 7934`, pensję podzieliłby tylko jeden z braci. Zawsze trzeba sprawdzić, w ile wierszy trafia warunek.
- `WHERE ename = 'MILLER'` trafia teraz w **dwa wiersze**. Tu jest to zamierzone, ale pokazuje, że **nazwisko nie identyfikuje pracownika**. Wersja odporna na pomyłki: `WHERE empno IN (7934, 8015)`.
- Gdyby kolumna `ename` miała `UNIQUE` (jak w przykładowej definicji tabeli w części 5), **wstawienie bliźniaka by się nie udało**.

**Stan tabeli `EMP` po całym zadaniu 4 (na świeżej bazie):** SMITH, ALLEN, WARD, MARTIN, CLARK, TURNER, ADAMS, JAMES, MILLER (7934, 650), ja (8888, 2460), MILLER (8015, 650). Razem 11 osób.

---

## 5. CREATE TABLE: definiowanie tabel

### Składnia

```sql
CREATE TABLE tabela (
  kolumna_1 typ_danych [DEFAULT wartość] [ograniczenia],
  kolumna_2 typ_danych [DEFAULT wartość] [ograniczenia],
  ...
  [ograniczenia tabelowe]
);
```

> W Oracle **`DEFAULT` musi stać przed ograniczeniami**: `aktywny CHAR(1) DEFAULT 'T' NOT NULL` jest poprawne, a `aktywny CHAR(1) NOT NULL DEFAULT 'T'` daje błąd składni.

### Podstawowe typy danych w Oracle

| Typ | Opis | Uwagi |
|-----|------|-------|
| `CHAR(n)` | napis o stałej długości n | krótsze wartości są **dopełniane spacjami** do n znaków |
| `VARCHAR2(n)` | napis o zmiennej długości ≤ n | typ domyślny dla tekstu; **pusty napis `''` to w Oracle `NULL`** |
| `NUMBER(n,k)` | liczba o n cyfrach, z czego k po przecinku | n − k cyfr przed przecinkiem |
| `DATE` | data **i czas** (z dokładnością do sekundy) | zawsze przechowuje godzinę, nawet 00:00:00 |
| `LONG` | bardzo długi tekst (**nie** duża liczba!) | przestarzały; dziś używa się `CLOB` |

> **Poprawka do materiałów:** liczba 123,456 zapisana w `NUMBER(5,2)` daje **123,46**, a nie 123,45. Oracle **zaokrągla** do zadanej liczby miejsc po przecinku, a nie obcina. Natomiast liczba z więcej niż n − k = 3 cyframi przed przecinkiem (np. 1234,5) się nie zmieści i spowoduje błąd `ORA-01438`.

### Ograniczenia (constraints)

| Ograniczenie | Znaczenie |
|---|---|
| `NOT NULL` | wartość musi być podana |
| `UNIQUE` | wartości (te, które nie są NULL) nie mogą się powtarzać |
| `PRIMARY KEY` | klucz główny, czyli `NOT NULL` + `UNIQUE`; jednoznacznie identyfikuje wiersz; jeden na tabelę |
| `FOREIGN KEY … REFERENCES` | klucz obcy, czyli wartość musi istnieć w innej tabeli |
| `DEFAULT` | wartość wstawiana, gdy kolumnę pominięto w `INSERT` (formalnie nie jest to ograniczenie) |
| `CHECK (warunek)` | dowolny warunek na wartość |

Ograniczenia tabelowe (pod listą kolumn) dotyczą kilku kolumn naraz, np. `UNIQUE (job, deptno)` oznacza, że na danym stanowisku w danym departamencie pracuje najwyżej jedna osoba.

Ograniczenia warto **nazywać**: `CONSTRAINT emp_pk PRIMARY KEY (empno)`. Wtedy komunikat błędu mówi, które ograniczenie zostało naruszone (zamiast nazwy w stylu `SYS_C0012345`).

### Przykładowa „porządna” definicja `EMP` z lekcji i co z niej wynika

```sql
CREATE TABLE emp (
  empno    NUMBER(4) PRIMARY KEY,
  ename    VARCHAR2(10) NOT NULL UNIQUE,
  job      VARCHAR2(9) NOT NULL,
  mgr      NUMBER(4),
  hiredate DATE DEFAULT '01-JAN-81',
  sal      NUMBER(7,2) CHECK (sal > 500 AND sal < 5000),
  comm     NUMBER(7,2) DEFAULT 0,
  deptno   NUMBER(2) NOT NULL
);
```

Porównanie z obecną tabelą i z zadaniami pokazuje, że **przy tej definicji część danych i poleceń zostałaby odrzucona**:
- **KING** (sal = 5000) narusza `CHECK (sal < 5000)`, bo nierówność jest ostra.
- **HEISENBERG** (sal = 10000) narusza ten sam `CHECK`.
- **„Pizza guys”** (sal = 500) naruszają `CHECK (sal > 500)`.
- **Bliźniak Millera** (zadanie 4.5) narusza `UNIQUE` na `ename`.
- **Duplikaty numerów** (np. drugi pracownik 8000) narusza `PRIMARY KEY`.

Ogólny wniosek: ograniczenia chronią dane przed błędami, ale muszą **odpowiadać rzeczywistości**. Zbyt ciasne ograniczenia (np. „nazwiska są unikalne”) blokują poprawne dane.

Dodatkowo `DEFAULT '01-JAN-81'` opiera się na niejawnej konwersji tekstu na datę według ustawień NLS. Bezpieczniej użyć literału ANSI: `DEFAULT DATE '1981-01-01'`.

### Zmiana i usuwanie tabeli

```sql
ALTER TABLE emp MODIFY (ename VARCHAR2(15));   -- zmiana typu/rozmiaru kolumny
ALTER TABLE emp ADD (dunno NUMBER(3));         -- dodanie kolumny
ALTER TABLE emp DROP COLUMN dunno;             -- usunięcie kolumny
DROP TABLE tabela;                             -- usunięcie całej tabeli (z danymi!)
```

Ograniczenia można też dodać później:
```sql
ALTER TABLE emp ADD CONSTRAINT emp_pk PRIMARY KEY (empno);
ALTER TABLE emp ADD CONSTRAINT emp_dept_fk FOREIGN KEY (deptno) REFERENCES dept(deptno);
```
(Drugie polecenie wymaga, żeby `dept.deptno` było kluczem głównym lub `UNIQUE`, a wszystkie istniejące wartości `emp.deptno` musiały istnieć w `dept`.)

---

## 6. Zadanie 4 (część II): tabela `Student`

```sql
CREATE TABLE student (
  nr_indeksu     CHAR(6)       CONSTRAINT student_pk PRIMARY KEY
                               CONSTRAINT student_nr_chk CHECK (REGEXP_LIKE(nr_indeksu, '^[0-9]{6}$')),
  imie           VARCHAR2(30)  NOT NULL,
  nazwisko       VARCHAR2(50)  NOT NULL,
  plec           CHAR(1)       NOT NULL
                               CONSTRAINT student_plec_chk CHECK (plec IN ('K', 'M')),
  aktywny        CHAR(1)       DEFAULT 'T' NOT NULL
                               CONSTRAINT student_akt_chk CHECK (aktywny IN ('T', 'N')),
  data_przyjecia DATE          DEFAULT SYSDATE NOT NULL
);
```

**Uzasadnienie wyborów:**
- **`nr_indeksu` jako klucz główny**, bo jednoznacznie identyfikuje studenta. Typ tekstowy `CHAR(6)` zamiast liczby, bo numer indeksu to **identyfikator, a nie wielkość**: nie wykonuje się na nim obliczeń, a typ tekstowy zachowuje zera wiodące (`012345`). `CHECK` z wyrażeniem regularnym wymusza dokładnie 6 cyfr. Wariant prostszy, też akceptowalny: `nr_indeksu NUMBER(6) PRIMARY KEY`.
- **`imie`, `nazwisko` jako `NOT NULL`**, bo każdy student je ma. **Nie dajemy `UNIQUE`**, bo imiona i nazwiska się powtarzają (wniosek z bliźniaka Millera).
- **`plec` jako `CHAR(1)` + `CHECK`**: stała długość, zamknięty zbiór wartości.
- **`aktywny`**: Oracle do wersji 21c **nie ma typu logicznego `BOOLEAN` w tabelach**. Typ ten pojawił się dopiero w Oracle 23ai. Klasyczne rozwiązanie to `CHAR(1)` z `CHECK (… IN ('T','N'))` albo `NUMBER(1) CHECK (aktywny IN (0, 1))`. Domyślnie nowy student jest aktywny.
- **`data_przyjecia`**: domyślnie dzisiejsza data. Uwaga: **w `CHECK` nie można używać `SYSDATE`** (błąd `ORA-02436`), więc warunku „data nie z przyszłości” nie zapiszemy ograniczeniem.

**Testy ograniczeń:**
```sql
INSERT INTO student (nr_indeksu, imie, nazwisko, plec)
VALUES ('123456', 'Anna', 'Nowak', 'K');        -- OK; aktywny = 'T', data = dziś

INSERT INTO student (nr_indeksu, imie, nazwisko, plec)
VALUES ('123456', 'Jan', 'Kowalski', 'M');      -- ORA-00001: naruszony STUDENT_PK

INSERT INTO student (nr_indeksu, imie, nazwisko, plec)
VALUES ('654321', 'Jan', 'Kowalski', 'X');      -- ORA-02290: naruszony STUDENT_PLEC_CHK

INSERT INTO student (nr_indeksu, imie, plec)
VALUES ('111111', 'Jan', 'M');                  -- ORA-01400: nazwisko nie może być NULL
```

Usunięcie tabeli: `DROP TABLE student;`.

---

## 7. Funkcje wbudowane: daty i napisy

### Daty: najważniejsze funkcje

| Funkcja | Działanie |
|---|---|
| `SYSDATE` | bieżąca data i godzina |
| `TO_CHAR(data, 'format')` | data → tekst w podanym formacie |
| `TO_DATE('tekst', 'format')` | tekst → data |
| `DATE 'YYYY-MM-DD'` | literał daty ANSI (niezależny od ustawień NLS) |
| `EXTRACT(YEAR FROM data)` | wyciąga rok (także `MONTH`, `DAY`) |
| `TRUNC(data)` | obcina godzinę do 00:00:00 (`TRUNC(data, 'YYYY')` daje początek roku) |
| `ADD_MONTHS(data, n)` | dodaje n miesięcy |
| `MONTHS_BETWEEN(d1, d2)` | liczba miesięcy między datami |
| `data + n` | dodaje n **dni** (ułamki to godziny: `+ 1/24` to godzina) |
| `d1 - d2` | różnica w dniach |

Najczęstsze elementy formatu: `YYYY` (rok), `MM` (miesiąc 01–12), `MON` (skrót, np. DEC), `MONTH` (pełna nazwa), `DD` (dzień), `DAY`/`Day` (nazwa dnia tygodnia), `D` (numer dnia tygodnia), `HH24:MI:SS` (godzina), prefiks `fm` (usuwa dopełniające spacje i zera).

**Lata dwucyfrowe:** domyślny format w tej bazie to `DD-MON-RR`. `RR` zamienia `80` na **1980** (lata 50–99 to XX wiek, a 00–49 to XXI wiek). Format `YY` dałby **2080**! Bezpieczniej zawsze podawać rok czterocyfrowy.

### Napisy: najważniejsze funkcje

| Funkcja | Przykład | Wynik |
|---|---|---|
| `UPPER`, `LOWER` | `LOWER('SALESMAN')` | `salesman` |
| `INITCAP` | `INITCAP('ALLEN')` | `Allen` |
| `\|\|` / `CONCAT(a, b)` | `'A' \|\| 'B' \|\| 'C'` | `ABC` |
| `SUBSTR(s, od, ile)` | `SUBSTR('MANAGER', 1, 3)` | `MAN` |
| `LENGTH` | `LENGTH('KING')` | `4` |
| `INSTR(s, szukany)` | `INSTR('MANAGER', 'A')` | `2` |
| `REPLACE(s, co, na_co)` | `REPLACE('CLERK', 'C', 'K')` | `KLERK` |
| `LPAD`, `RPAD` | `LPAD('7', 3, '0')` | `007` |
| `TRIM` | `TRIM('  x  ')` | `x` |

---

## 8. Zadanie 5: rozwiązania

### 5.1. Czy `EMP` zawiera godzinę zatrudnienia?

```sql
SELECT ename, TO_CHAR(hiredate, 'YYYY-MM-DD HH24:MI:SS') AS zatrudniony
FROM emp;

-- ilu pracowników ma godzinę różną od północy?
SELECT COUNT(*) FROM emp WHERE hiredate <> TRUNC(hiredate);
```

**Odpowiedź: formalnie tak, praktycznie nie.** Typ `DATE` w Oracle **zawsze** przechowuje datę razem z godziną. W tabeli dane wstawiono jednak jako tekst bez godziny (`'17-DEC-80'`), więc u wszystkich pracowników godzina to **00:00:00**, a drugie zapytanie zwraca 0. Informacji o godzinie zatrudnienia więc **nie ma**.

**Wnioski:**
- Domyślny format wyświetlania (`DD-MON-RR`) **ukrywa godzinę**. Żeby ją zobaczyć, trzeba użyć `TO_CHAR` z `HH24:MI:SS`.
- Wiersze wstawione przez `SYSDATE` (zadanie 4.2, „pizza guys”) **mają** prawdziwą godzinę. Wtedy drugie zapytanie zwróci liczbę większą od zera.

### 5.2. Kto został zatrudniony w 1982?

```sql
-- sposób 1: EXTRACT
SELECT ename, hiredate FROM emp WHERE EXTRACT(YEAR FROM hiredate) = 1982;

-- sposób 2: TO_CHAR
SELECT ename, hiredate FROM emp WHERE TO_CHAR(hiredate, 'YYYY') = '1982';

-- sposób 3: zakres dat (najlepszy)
SELECT ename, hiredate FROM emp
WHERE hiredate >= DATE '1982-01-01' AND hiredate < DATE '1983-01-01';
```

Wynik (świeża baza): **MILLER (23-JAN-82), SCOTT (09-DEC-82)**.

Po zadaniu 4 SCOTT jest skasowany, a MILLER ma bliźniaka z tą samą datą, więc wynik to: **MILLER, MILLER**.

**Wnioski:**
- Sposób 3 jest najlepszy w praktyce. Nie wykonuje funkcji na kolumnie, więc baza może użyć indeksu na `hiredate`, a półotwarty przedział (`>=` początek, `<` następny rok) **poprawnie obejmuje też daty z godziną** (np. 31-DEC-82 15:30).
- **Pułapka z `BETWEEN`:** `hiredate BETWEEN DATE '1982-01-01' AND DATE '1982-12-31'` **pominie** kogoś zatrudnionego 31 grudnia o 15:30, bo `DATE '1982-12-31'` oznacza północ.
- Wynik `TO_CHAR` to **tekst**, więc porównujemy go z `'1982'` w apostrofach.

### 5.3. Jaki dzień tygodnia był 11 września 2001?

```sql
SELECT TO_CHAR(DATE '2001-09-11', 'fmDay') FROM dual;
-- Tuesday

SELECT TO_CHAR(DATE '2001-09-11', 'fmDay', 'NLS_DATE_LANGUAGE = POLISH') FROM dual;
-- Wtorek
```

Odpowiedź: **wtorek**.

**Wnioski:**
- Bez `fm` format `Day` dopełnia nazwę spacjami do długości najdłuższej nazwy dnia (`'Tuesday  '`). Ma to znaczenie przy porównywaniu, np. `= 'Tuesday'` nie zadziała.
- Wielkość liter w formacie steruje wynikiem: `DAY` daje `TUESDAY`, `Day` daje `Tuesday`, a `day` daje `tuesday`.
- Język nazw zależy od ustawień sesji (`NLS_DATE_LANGUAGE`). Skrypt ustawia `AMERICAN`, dlatego bez trzeciego argumentu dostajemy nazwy angielskie.
- Format `D` (numer dnia tygodnia) zależy od `NLS_TERRITORY`. W `AMERICA` tydzień zaczyna się w niedzielę, więc wtorek to **3**, a w Polsce byłby to 2. Lepiej nie opierać na tym logiki.
- Równoważny zapis daty: `TO_DATE('11-09-2001', 'DD-MM-YYYY')`.

### 5.4. Kolumna postaci „Józek (sprzedawca), WARSZAWA”

Potrzebne są: imię z wielkiej litery, stanowisko po polsku małymi literami i **miasto z tabeli `DEPT`**, czyli połączenie dwóch tabel.

```sql
SELECT INITCAP(e.ename) || ' (' ||
       DECODE(e.job,
              'CLERK',     'urzędnik',
              'SALESMAN',  'sprzedawca',
              'MANAGER',   'kierownik',
              'ANALYST',   'analityk',
              'PRESIDENT', 'prezes',
              LOWER(e.job)) ||
       '), ' || d.loc AS opis
FROM emp e
LEFT JOIN dept d ON e.deptno = d.deptno
ORDER BY e.ename;
```

Wynik (świeża baza, fragment):

```
Adams (urzędnik), DALLAS
Allen (sprzedawca), CHICAGO
Blake (kierownik), CHICAGO
Clark (kierownik), NEW YORK
Ford (analityk), DALLAS
James (urzędnik), CHICAGO
Jones (kierownik), DALLAS
King (prezes), NEW YORK
...
```

Wersja „starym” zapisem złączenia (bez słowa `JOIN`):
```sql
SELECT INITCAP(ename) || ' (' || LOWER(job) || '), ' || loc
FROM emp, dept
WHERE emp.deptno = dept.deptno;
```

**Wnioski:**
- **Złączenie tabel:** miasto jest w `DEPT`, a pracownik w `EMP`. Łączymy je warunkiem `e.deptno = d.deptno`. Bez tego warunku dostalibyśmy **iloczyn kartezjański**: 14 × 4 = 56 wierszy, czyli każdego pracownika z każdym miastem.
- **`LEFT JOIN` zamiast zwykłego `JOIN`:** pracownik z `deptno`, którego nie ma w `DEPT` (np. HEISENBERG w dziale 50, jeśli tego działu nie dodano), przy zwykłym złączeniu **zniknąłby z wyniku**. `LEFT JOIN` go zachowa, a `loc` będzie NULL.
- **Sklejanie z NULL:** w Oracle `'abc' || NULL` daje `'abc'`, bo NULL jest traktowany jak pusty napis. Wiersz nie znika, tylko kończy się na `"), "`. Można to poprawić przez `NVL(d.loc, 'brak')`. W innych bazach (np. PostgreSQL) cały wynik byłby NULL.
- `DECODE(wyr, w1, wynik1, w2, wynik2, …, domyślny)` to oraclowy skrót prostego `CASE`. Ostatni argument jest wartością domyślną, tu `LOWER(job)` dla stanowisk spoza listy, np. `'pizza guy'`.
- `||` jest wygodniejszy od `CONCAT`, bo `CONCAT` przyjmuje tylko dwa argumenty i trzeba by go zagnieżdżać.
- `INITCAP('ALLEN')` daje `'Allen'`.

---

## 9. Ściągawka: najważniejsze wnioski z lekcji

1. **NULL** porównuje się tylko przez `IS NULL` / `IS NOT NULL`. `= NULL` nigdy nie jest prawdą. Uwaga na `NOT IN` z podzapytaniem, które może zwrócić NULL.
2. **`AND` wiąże silniej niż `OR`.** Warto pisać nawiasy.
3. **`BETWEEN` obejmuje końce przedziału.** Dla dat z godziną lepszy jest półotwarty przedział `>= … AND < …`.
4. **Bez `ORDER BY` kolejność wierszy jest nieokreślona.** W Oracle NULL sortuje się jak największa wartość.
5. **Alias z `SELECT` działa w `ORDER BY`, ale nie w `WHERE`.**
6. **Napisy w apostrofach, porównania rozróżniają wielkość liter.**
7. **`UPDATE`/`DELETE` bez `WHERE` dotyczą całej tabeli.** Przed wykonaniem warto sprawdzić warunek `SELECT`-em.
8. **Zmiany wymagają `COMMIT`**, a `ROLLBACK` je cofa. **DDL (`CREATE`/`ALTER`/`DROP`) robi niejawny `COMMIT`.**
9. **Wiersze identyfikuje się kluczem (`empno`)**, a nie nazwiskiem.
10. **Rozmiar kolumn jest twardym limitem** (`ORA-12899`): `JOB` ma 9 znaków, `ENAME` 10.
11. **Brak ograniczeń (PK, FK) oznacza ciche psucie danych**: duplikaty, „wiszące” odwołania do usuniętych szefów. **Zbyt ciasne ograniczenia blokują poprawne dane** (KING z pensją 5000, bliźniak Millera).
12. **`DATE` zawsze zawiera godzinę.** Domyślny format jej nie pokazuje, a `TO_CHAR(…, 'HH24:MI:SS')` ujawnia.
13. **Oracle nie ma `BOOLEAN` w tabelach (przed 23ai).** Zamiast tego stosuje się `CHAR(1)`/`NUMBER(1)` + `CHECK`.
14. **`NUMBER(n,k)` zaokrągla do k miejsc po przecinku**, a za dużo cyfr przed przecinkiem daje błąd.
15. **`SELECT` bez tabeli wymaga `FROM dual`.**
16. **Komentarze w SQL to `--` i `/* */`**, a nie `#`.
