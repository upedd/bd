---
title: "2019/20 A: Harmonogram"
parent: Kolokwia
nav_order: 2
---

# SQL (Oracle): kolokwium „Harmonogram” (2019/20), rozwiązania i wnioski

Rozwiązania 6 zadań z kolokwium o harmonogramie projektów (wersja A), z wynikami, wyjaśnieniem i pułapkami. Wyniki zostały sprawdzone przez wykonanie zapytań na danych z kolokwium. Wszystkie zapytania testowałem w PostgreSQL. Tam, gdzie Oracle zachowuje się inaczej, jest to zaznaczone w tekście.

Kolokwium łączy materiał z czterech lekcji:

| Zadanie | Główna technika |
|---|---|
| 1 | `LEFT JOIN` + `COUNT(kolumna)`, sortowanie z remisami |
| 2 | `GROUP BY` + `HAVING`, arytmetyka dat |
| 3 | „ile przedziałów zawiera punkt”: self-join po punktach początkowych albo suma narastająca (`SUM … OVER`) |
| 4 | liczenie warunkowe + `NOT EXISTS`, projekty z wynikiem 0 |
| 5 | domknięcie przechodnie (`WITH` / `CONNECT BY`) + `COUNT(DISTINCT …)` |
| 6 | najdłuższa ścieżka w grafie zależności (rekurencyjne `WITH` z sumą wag) |

---

## 0. Dane i ich pułapki

### Schemat

- `zadanie(nazwa PK, projekt NOT NULL, procent, osoby, poczatek, koniec)`
- `zalezy(co → zadanie, od → zadanie)`, klucz główny `(co, od)`. Wiersz `(co, od)` znaczy: **zadanie `co` zależy od zadania `od`** (może się zacząć dopiero po jego zakończeniu).

Czego **nie ma** w schemacie:
- **Tabeli `projekt`.** Projekt istnieje tylko jako wartość w `zadanie.projekt`. Projekt bez zadań nie istnieje, więc „dla każdego projektu” znaczy „dla każdej wartości `projekt` w `zadanie`”.
- **Ograniczeń `NOT NULL`** na `procent`, `osoby`, `poczatek`, `koniec`. Zapytania powinny działać „dla dowolnych danych zgodnych z definicją tabel”, więc warto mieć z tyłu głowy NULL-e.
- **Warunku `poczatek <= koniec`** ani zakazu cykli w `zalezy`. Zakładamy, że graf zależności jest acykliczny (z cyklem projekt byłby niewykonalny).
- **Warunku, że `co` i `od` są w tym samym projekcie.** Na danych zawsze są, ale schemat tego nie wymusza (ważne w zadaniu 6).

> Plik dla Oracle wpisuje daty jako napisy `'15-JAN-2019'`. Działa to tylko przy angielskim `NLS_DATE_LANGUAGE` i formacie `DD-MON-YYYY`. Bezpieczniej: `DATE '2019-01-15'` albo `TO_DATE('15-01-2019', 'DD-MM-YYYY')`. Komentarz `set lin 160` to polecenie **SQL*Plus**, a nie SQL.

### Zadania

Czas trwania liczę **włącznie z oboma końcami**: `koniec - poczatek + 1` (w Oracle i w Postgresie różnica dwóch dat to liczba dni). Osobodni = `osoby * dni`.

| NAZWA | PROJEKT | PROCENT | OSOBY | POCZATEK–KONIEC | DNI | OSOBODNI | ZALEŻY OD |
|---|---|---:|---:|---|---:|---:|---|
| Baza | SKLEP | 50 | 1 | 15.01–15.03.2019 | 60 | 60 | – |
| Backend | SKLEP | 50 | 2 | 01.02–15.03.2019 | 43 | 86 | – |
| API | SKLEP | 30 | 1 | 01.04–30.04.2019 | 30 | 30 | Baza, Backend |
| Frontend | SKLEP | **0** | 3 | 15.07–30.10.2019 | 108 | 324 | API |
| WWW | SKLEP | **0** | 2 | 20.07–30.10.2019 | 103 | 206 | API |
| Logika | PASJANS | **100** | 1 | 01.01–30.01.2019 | 30 | 30 | – |
| Grafika | PASJANS | **0** | 1 | 01.03–30.03.2019 | 30 | 30 | Logika |

Graf zależności (strzałka: „musi się skończyć przed”):

```
SKLEP:    Baza ─┐
                ├─> API ─┬─> Frontend
          Backend ┘      └─> WWW

PASJANS:  Logika ──> Grafika
```

### Na co uważać

- **Zadania bez zależności (Baza, Backend, Logika)** nie występują w `zalezy` jako `co`. Każde zwykłe `JOIN zalezy` je zgubi (zadania 1 i 5).
- **Logika jest jedynym zadaniem zrealizowanym (100%).** Tylko dzięki niemu w zadaniu 4 Grafika jest liczona. Brak projektu, w którym wynik zadania 4 wynosiłby 0, ukrywa błąd rozwiązania wzorcowego.
- **Brak rombu w grafie.** Do każdego zadania prowadzi z danego poprzednika co najwyżej jedna ścieżka, więc `COUNT` i `COUNT(DISTINCT)` dają w zadaniu 5 to samo. Ogólnie tak nie jest.
- **Remisy w sortowaniu** (zadania 1 i 5): trzy zadania z 1 zależnością, trzy z 0. Bez drugiego klucza sortowania kolejność jest przypadkowa.
- **Przedziały dat zachodzą na siebie** (Baza i Backend, Frontend i WWW). Na tym opiera się zadanie 3.
- **Granica „dłużej niż”** w zadaniu 2: ostra nierówność. Na danych to bez znaczenia (89 vs 60, 289 vs 706), ale wzorcowe rozwiązanie ma tu błąd.

---

## Zadanie 1. Zadania według liczby bezpośrednich zależności

> Wypisz zadania malejąco wg liczby zadań, od których bezpośrednio zależą; w przypadku remisów wypisać alfabetycznie wg nazw.

**Pomysł:** `LEFT JOIN` od `zadanie` do `zalezy` (po `co`), grupowanie po zadaniu i liczenie **niepustych** dopasowań.

```sql
SELECT z.nazwa, COUNT(d.od) AS liczba
FROM zadanie z
LEFT JOIN zalezy d ON d.co = z.nazwa
GROUP BY z.nazwa
ORDER BY liczba DESC, z.nazwa;
```

**Wynik:**

| NAZWA | LICZBA |
|---|---:|
| API | 2 |
| Frontend | 1 |
| Grafika | 1 |
| WWW | 1 |
| Backend | 0 |
| Baza | 0 |
| Logika | 0 |

**Wyjaśnienie i wnioski:**
- **`LEFT JOIN`, bo zadania bez zależności też mają być wypisane** (z liczbą 0). Zwykły `JOIN` zgubiłby Backend, Bazę i Logikę.
- **`COUNT(d.od)`, a nie `COUNT(*)`.** Po `LEFT JOIN` zadanie bez zależności daje jeden wiersz z `d.od = NULL`. `COUNT(*)` policzyłby go jako **1**, a `COUNT(d.od)` pomija NULL i daje **0**.
  ```sql
  -- ŹLE: Backend, Baza i Logika dostają 1 zamiast 0 i remisują z Frontendem
  SELECT z.nazwa, COUNT(*) FROM zadanie z LEFT JOIN zalezy d ON d.co = z.nazwa
  GROUP BY z.nazwa ORDER BY 2 DESC, z.nazwa;
  ```
- **Drugi klucz sortowania `z.nazwa` jest wymagany w treści.** Bez niego kolejność wśród remisów (Frontend/Grafika/WWW, Backend/Baza/Logika) zależy od planu wykonania.
- `ORDER BY liczba` (alias z `SELECT`) jest w Oracle dozwolone, bo `ORDER BY` wykonuje się po `SELECT`.
- **Alternatywa bez złączenia:** podzapytanie skalarne. `COUNT(*)` w podzapytaniu daje 0 dla pustego zbioru, więc tu jest poprawne.
  ```sql
  SELECT nazwa, (SELECT COUNT(*) FROM zalezy WHERE co = nazwa) AS liczba
  FROM zadanie
  ORDER BY liczba DESC, nazwa;
  ```

**Uwaga do rozwiązania wzorcowego:** ma `ORDER BY zalezy_od DESC` **bez `nazwa`**, więc nie spełnia warunku „w przypadku remisów alfabetycznie”. W Postgresie wynik przypadkiem wyszedł posortowany, ale to nic nie gwarantuje.

---

## Zadanie 2. Projekty trwające dłużej niż suma osobodni

> Wypisz wszystkie projekty, które trwają dłużej niż łączna liczba osobodni składających się na nie zadań.

**Pomysł:** czas trwania projektu to okres od najwcześniejszego początku do najpóźniejszego końca jego zadań (`MAX(koniec) - MIN(poczatek) + 1`). Osobodni to `SUM(osoby * dni zadania)`. Oba liczymy w jednej grupie i porównujemy w `HAVING`.

```sql
SELECT projekt
FROM zadanie
GROUP BY projekt
HAVING MAX(koniec) - MIN(poczatek) + 1 > SUM(osoby * (koniec - poczatek + 1));
```

**Wynik:**

| PROJEKT |
|---|
| PASJANS |

**Analiza:**

| PROJEKT | OD–DO | CZAS (dni) | OSOBODNI | Czas > osobodni? |
|---|---|---:|---:|---|
| SKLEP | 15.01–30.10.2019 | 289 | 60 + 86 + 30 + 324 + 206 = **706** | ✘ |
| PASJANS | 01.01–30.03.2019 | **89** | 30 + 30 = **60** | ✔ |

PASJANS ma przerwę między Logiką a Grafiką (luty), a każde zadanie robi jedna osoba. Dlatego kalendarzowo trwa dłużej, niż wynosi praca.

**Wyjaśnienie i wnioski:**
- **Jedna grupa wystarczy.** `MAX`, `MIN` i `SUM` liczą się w tej samej grupie (projekcie), więc nie trzeba podzapytań.
- **Ta sama konwencja liczenia dni po obu stronach.** Jeśli czas projektu liczymy z `+ 1`, to dni zadań też. Mieszanie konwencji przesuwa wynik o liczbę zadań (każde zadanie traci 1 dzień). Przy jednym zadaniu 1-osobowym trwającym 10 dni mamy 10 vs 10. Bez `+ 1` tylko po prawej stronie wyszłoby 10 > 9, czyli błędnie „dłużej”.
- **„Dłużej niż” to ostre `>`.** Projekt z jednym zadaniem jednoosobowym trwa dokładnie tyle, ile ma osobodni, i nie powinien być w wyniku.
- **NULL-e:** zadanie z `osoby = NULL` lub bez dat nie wnosi nic do `SUM` (agregaty pomijają NULL). Jeśli cały projekt nie ma dat, `HAVING` daje UNKNOWN i projekt odpada. Na tych danych NULL-i nie ma.

**Uwaga do rozwiązania wzorcowego:** używa `>=` zamiast `>`. Sprawdziłem to na dodatkowym projekcie `JEDEN` z jednym zadaniem (1 osoba, 01.05–10.05, czyli 10 dni i 10 osobodni). Wersja wzorcowa go wypisuje, a według treści nie powinna. Na danych z kolokwium obie wersje dają PASJANS.

---

## Zadanie 3. Maksymalna liczba pracowników jednocześnie

> Dla każdego projektu wypisz ilu maksymalnie pracowników pracuje równocześnie nad zadaniami tego projektu.

**Pomysł:** liczba pracujących osób zmienia się tylko na początkach i końcach zadań. **Maksimum zawsze występuje w dniu rozpoczęcia jakiegoś zadania**: jeśli kilka przedziałów zachodzi na siebie, to ich część wspólna zaczyna się w najpóźniejszym z ich początków. Wystarczy więc dla każdego początku zadania zsumować osoby z zadań, które wtedy trwają, i wziąć maksimum w projekcie.

```sql
SELECT projekt, MAX(razem) AS max_osob
FROM (
    SELECT t.projekt, t.poczatek, SUM(z.osoby) AS razem
    FROM zadanie t
    JOIN zadanie z ON z.projekt = t.projekt
                  AND z.poczatek <= t.poczatek
                  AND t.poczatek <= z.koniec
    GROUP BY t.projekt, t.poczatek
)
GROUP BY projekt
ORDER BY projekt;
```

**Wynik:**

| PROJEKT | MAX_OSOB |
|---|---:|
| PASJANS | 1 |
| SKLEP | 5 |

**Stan w punktach kontrolnych (zapytanie wewnętrzne):**

| PROJEKT | DZIEŃ | TRWAJĄ | OSÓB |
|---|---|---|---:|
| PASJANS | 01.01 | Logika | 1 |
| PASJANS | 01.03 | Grafika | 1 |
| SKLEP | 15.01 | Baza | 1 |
| SKLEP | 01.02 | Baza, Backend | 3 |
| SKLEP | 01.04 | API | 1 |
| SKLEP | 15.07 | Frontend | 3 |
| SKLEP | 20.07 | Frontend, WWW | **5** |

**Wyjaśnienie i wnioski:**
- **Nie wystarczy suma osób w projekcie** (SKLEP: 9) ani maksimum z jednego zadania (3). Trzeba sprawdzić, które zadania faktycznie trwają równocześnie.
- **Nie wystarczy sprawdzać par zadań.** Część wspólna może dotyczyć trzech i więcej zadań, dlatego liczymy sumę dla **punktu w czasie**, a nie dla pary.
- **Przedziały są domknięte** (`<=` po obu stronach). Zadanie kończące się 15.03 i zadanie zaczynające się 15.03 liczą się razem: tego dnia pracują obie ekipy. To zgodne z liczeniem dni z `+ 1` w zadaniu 2.
- **`GROUP BY t.projekt, t.poczatek`, a nie `t.nazwa`.** Dwa zadania zaczynające się tego samego dnia dają ten sam punkt kontrolny, więc grupujemy po dniu. Grupowanie po `t.nazwa` też dałoby dobre maksimum, tylko z powtórzeniami.
- **Typowy błąd: maksimum po parach zachodzących zadań.**
  ```sql
  -- ŹLE: gubi projekty bez nakładających się zadań i nie widzi trzech zadań naraz
  SELECT a.projekt, MAX(a.osoby + b.osoby)
  FROM zadanie a JOIN zadanie b
    ON a.projekt = b.projekt AND a.nazwa < b.nazwa
   AND a.poczatek <= b.koniec AND b.poczatek <= a.koniec
  GROUP BY a.projekt;
  ```
  Na danych daje tylko `SKLEP 5`. **PASJANS znika**, bo Logika i Grafika na siebie nie nachodzą (a odpowiedź to 1). Gdyby trzy zadania trwały naraz, wynik byłby zaniżony.

**Wersja alternatywna: zamiatanie (suma narastająca).** Każde zadanie daje dwa zdarzenia: `+osoby` w dniu `poczatek` i `-osoby` w dniu `koniec + 1` (pierwszy dzień, w którym już nie pracują). Suma narastająca po czasie to liczba pracujących osób.

```sql
SELECT projekt, MAX(stan) AS max_osob
FROM (
    SELECT projekt,
           SUM(delta) OVER (PARTITION BY projekt ORDER BY chwila) AS stan
    FROM (
        SELECT projekt, poczatek   AS chwila,  osoby AS delta FROM zadanie
        UNION ALL
        SELECT projekt, koniec + 1 AS chwila, -osoby AS delta FROM zadanie
    )
)
GROUP BY projekt
ORDER BY projekt;
```

Wynik ten sam (PASJANS 1, SKLEP 5).
- **Domyślne okno przy `ORDER BY` to `RANGE BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW`.** Obejmuje ono **wszystkie zdarzenia z tego samego dnia naraz** (wiersze równorzędne). Dzięki temu nie ma pośrednich, fałszywych stanów, gdy tego samego dnia jedno zadanie się kończy, a inne zaczyna. Z `ROWS` trzeba by pilnować kolejności (najpierw minusy).
- **`koniec + 1`, a nie `koniec`:** przy `koniec` zadanie przestawałoby się liczyć już w swoim ostatnim dniu.
- `UNION ALL`, a nie `UNION`: dwa identyczne zdarzenia (ten sam projekt, dzień i liczba osób) muszą się zsumować.
- Ta wersja jest liniowo-logarytmiczna, a self-join jest kwadratowy względem liczby zadań w projekcie.

**Uwaga do rozwiązania wzorcowego:** jako punkty kontrolne bierze **końce** zadań zamiast początków. To też jest poprawne dla przedziałów domkniętych (część wspólna przedziałów kończy się w najwcześniejszym z ich końców). Wynik ten sam. Zapytanie używa jednak starego złączenia przecinkiem z warunkiem w `WHERE`.

**Założenie:** różne zadania obsługują różne osoby (tabela nie mówi, kto konkretnie pracuje), więc „pracowników” sumujemy jako `osoby`.

---

## Zadanie 4. Niezrealizowane zadania, które nie czekają na nic niezrealizowanego

> Dla każdego projektu wypisz liczbę niezrealizowanych zadań, które nie zależą bezpośrednio od żadnego niezrealizowanego zadania. (Niezrealizowane: `procent < 100`.)

**Pomysł:** liczenie warunkowe w grupie projektu. Zadanie się liczy, jeśli jest niezrealizowane i **nie istnieje** jego bezpośredni poprzednik, który jest niezrealizowany. Warunek jest w `CASE`, a nie w `WHERE`, żeby projekty z wynikiem 0 nie zniknęły.

```sql
SELECT p.projekt,
       COUNT(CASE WHEN p.procent < 100
                   AND NOT EXISTS (SELECT 1
                                   FROM zalezy d
                                   JOIN zadanie o ON o.nazwa = d.od
                                   WHERE d.co = p.nazwa
                                     AND o.procent < 100)
                  THEN 1 END) AS liczba
FROM zadanie p
GROUP BY p.projekt
ORDER BY p.projekt;
```

**Wynik:**

| PROJEKT | LICZBA |
|---|---:|
| PASJANS | 1 |
| SKLEP | 2 |

**Analiza:**

| Zadanie | Niezrealizowane? | Bezpośredni poprzednicy (procent) | Liczy się? |
|---|---|---|---|
| Baza | ✔ (50) | – | ✔ |
| Backend | ✔ (50) | – | ✔ |
| API | ✔ (30) | Baza (50), Backend (50) | ✘ |
| Frontend | ✔ (0) | API (30) | ✘ |
| WWW | ✔ (0) | API (30) | ✘ |
| Logika | ✘ (100) | – | ✘ |
| Grafika | ✔ (0) | Logika (**100**) | ✔ |

Sens praktyczny: to zadania, nad którymi **można teraz pracować** (wszystko, na co czekają, jest gotowe).

**Wyjaśnienie i wnioski:**
- **„Dla każdego projektu” oznacza także projekty z wynikiem 0.** Gdyby warunki były w `WHERE`, projekt, w którym nic nie spełnia warunku (np. wszystko zrobione), zniknąłby z wyniku zamiast mieć 0. Na danych taki projekt nie występuje. Dodałem więc testowo projekt `STARY` z jednym zadaniem zrealizowanym w 100%: moje zapytanie daje `STARY 0`, a wzorcowe go nie wypisuje.
- **`COUNT(CASE WHEN … THEN 1 END)`:** `CASE` bez `ELSE` daje NULL, a `COUNT` pomija NULL-e. Ten sam wzorzec był w lekcji o grupowaniu.
- **Zadanie bez poprzedników spełnia „nie zależy od żadnego niezrealizowanego”** (kwantyfikator ogólny po zbiorze pustym). `NOT EXISTS` obsługuje to sam: Baza i Backend się liczą.
- **„Bezpośrednio” = tylko jeden krok w `zalezy`.** Frontend nie liczy się przez API, a nie przez Bazę. Rekurencja nie jest tu potrzebna.
- **`NOT IN` a `NOT EXISTS`:** wzorcowe `nazwa NOT IN (SELECT co …)` jest tu bezpieczne, bo `co` należy do klucza głównego i nie może być NULL. Gdyby kolumna podzapytania mogła być NULL, `NOT IN` zwróciłby pusty wynik. `NOT EXISTS` nie ma tego problemu.
- **`procent = NULL`:** dosłownie według definicji takie zadanie nie jest niezrealizowane (`NULL < 100` to UNKNOWN), więc ani się nie liczy, ani nikogo nie blokuje. Rozsądniejsza interpretacja „brak danych = nie skończone” to `NVL(procent, 0) < 100` w obu miejscach. Warto to skomentować na kolokwium.

**Wersja alternatywna (złączenie zewnętrzne zamiast podzapytania):**
```sql
SELECT p.projekt,
       COUNT(DISTINCT CASE WHEN p.procent < 100 THEN p.nazwa END)
     - COUNT(DISTINCT CASE WHEN p.procent < 100 AND o.procent < 100 THEN p.nazwa END) AS liczba
FROM zadanie p
LEFT JOIN zalezy  d ON d.co = p.nazwa
LEFT JOIN zadanie o ON o.nazwa = d.od
GROUP BY p.projekt;
```
Liczba niezrealizowanych minus liczba niezrealizowanych mających niezrealizowanego poprzednika. `DISTINCT` jest konieczne, bo API ma dwóch niezrealizowanych poprzedników i bez niego liczyłoby się dwa razy. Wersja z `NOT EXISTS` jest czytelniejsza.

**Uwaga do rozwiązania wzorcowego:** filtr `procent < 100` w `WHERE` gubi projekty z wynikiem 0 (patrz wyżej). Poza tym jest poprawne.

---

## Zadanie 5. Zadania według liczby wszystkich (pośrednich) zależności

> Wypisz zadania malejąco wg liczby zadań, od których zależą (nie tylko bezpośrednio); w przypadku remisów wypisać alfabetycznie wg nazw.

**Pomysł:** domknięcie przechodnie relacji `zalezy` (ten sam wzorzec co w lekcji o rekurencji). Para `(co, od)` jest w domknięciu, jeśli istnieje ścieżka zależności z `co` do `od`. Potem jak w zadaniu 1: `LEFT JOIN` od `zadanie` i liczenie, tym razem **bez powtórzeń**.

```sql
WITH zal (co, od) AS (
    SELECT co, od FROM zalezy
  UNION ALL
    SELECT z.co, d.od
    FROM zal z
    JOIN zalezy d ON d.co = z.od
)
SELECT t.nazwa, COUNT(DISTINCT zal.od) AS liczba
FROM zadanie t
LEFT JOIN zal ON zal.co = t.nazwa
GROUP BY t.nazwa
ORDER BY liczba DESC, t.nazwa;
```

(W Postgresie trzeba napisać `WITH RECURSIVE`. W Oracle słowa `RECURSIVE` nie ma, za to lista kolumn `zal (co, od)` jest obowiązkowa.)

**Wynik:**

| NAZWA | LICZBA |
|---|---:|
| Frontend | 3 |
| WWW | 3 |
| API | 2 |
| Grafika | 1 |
| Backend | 0 |
| Baza | 0 |
| Logika | 0 |

Domknięcie ma 9 par: 5 krawędzi z `zalezy` oraz (Frontend, Baza), (Frontend, Backend), (WWW, Baza), (WWW, Backend).

**Wersja z `CONNECT BY`** (brak `START WITH`, więc każdy wiersz `zalezy` jest korzeniem):
```sql
SELECT t.nazwa, COUNT(DISTINCT h.od) AS liczba
FROM zadanie t
LEFT JOIN (SELECT CONNECT_BY_ROOT co AS co, od
           FROM zalezy
           CONNECT BY PRIOR od = co) h ON h.co = t.nazwa
GROUP BY t.nazwa
ORDER BY liczba DESC, t.nazwa;
```
`CONNECT_BY_ROOT co` to zadanie, od którego zaczęliśmy schodzić po zależnościach, a `od` to kolejne zadania osiągalne z niego.

**Wyjaśnienie i wnioski:**
- **`COUNT(DISTINCT …)` jest konieczne przy rombie.** Na danych nie ma rombu, więc `COUNT(zal.od)` dałoby to samo. Sprawdziłem to na dodatkowym zadaniu „Testy” zależnym od Frontendu i WWW: poprawnie **5** (Frontend, WWW, API, Baza, Backend), a bez `DISTINCT` **8** (API, Baza i Backend liczą się dwa razy, bo prowadzą do nich dwie ścieżki).
- **`LEFT JOIN` od `zadanie`:** zadania bez zależności (Backend, Baza, Logika) mają się pojawić z 0. Tu `COUNT(DISTINCT zal.od)` też pomija NULL, więc daje 0.
- **Kierunek przedłużania:** do pary `(co, od)` doklejamy krawędź wychodzącą z `od` (`d.co = z.od`). Pomylenie kierunku daje relację odwrotną: „ile zadań zależy od mnie”. Na danych wyszłoby wtedy np. Baza 3, a Frontend 0.
- **Kończenie się rekurencji:** graf zależności jest acykliczny, więc ścieżki nie mogą się wydłużać w nieskończoność. Przy cyklu Oracle zgłosi `ORA-32044` (rekurencyjne `WITH`) albo `ORA-01436` (`CONNECT BY`). Zabezpieczenia to klauzula `CYCLE co, od SET cykl TO 'T' DEFAULT 'N'` albo `CONNECT BY NOCYCLE`.
- **Liczba wierszy w `zal`:** `UNION ALL` w rekurencji wypisuje każdą ścieżkę osobno, a nie każdą parę. W dużym grafie z wieloma rombami to może być bardzo dużo wierszy. `DISTINCT` w części rekurencyjnej jest w Oracle niedozwolony.

**Uwaga do rozwiązania wzorcowego:** poprawne (obie wersje). W tym zadaniu sortowanie ma już `nazwa` jako drugi klucz.

---

## Zadanie 6 (*). Minimalny czas realizacji projektu

> Dla każdego projektu wypisz minimalny możliwy czas jego realizacji przy którym da się zapewnić, że każde zadanie jest rozpoczynane dopiero po ukończeniu wszystkich zadań, od których zależy.

**Pomysł:** to klasyczna **ścieżka krytyczna**. Każde zadanie trwa swoje `koniec - poczatek + 1` dni. Zadania bez zależności mogą ruszyć od razu, a każde inne startuje po zakończeniu najpóźniej kończącego się poprzednika. Minimalny czas projektu to więc **długość najdłuższej ścieżki** w grafie zależności, gdzie wagą wierzchołka jest czas trwania zadania.

W części rekurencyjnej nie wolno agregować (nie da się trzymać „maksimum po poprzednikach”). Dlatego wyliczamy **wszystkie ścieżki** z sumą czasów, a `MAX` bierzemy na końcu.

```sql
WITH sciezka (projekt, nazwa, dni) AS (
    SELECT projekt, nazwa, koniec - poczatek + 1
    FROM zadanie t
    WHERE NOT EXISTS (SELECT 1 FROM zalezy d WHERE d.co = t.nazwa)   -- start: zadania bez zależności
  UNION ALL
    SELECT t.projekt, t.nazwa, s.dni + (t.koniec - t.poczatek + 1)
    FROM sciezka s
    JOIN zalezy  d ON d.od = s.nazwa          -- zadanie d.co czeka na s.nazwa
    JOIN zadanie t ON t.nazwa = d.co
)
SELECT projekt, MAX(dni) AS min_czas
FROM sciezka
GROUP BY projekt
ORDER BY projekt;
```

**Wynik:**

| PROJEKT | MIN_CZAS |
|---|---:|
| PASJANS | 60 |
| SKLEP | 198 |

**Wszystkie ścieżki wyliczone przez rekurencję:**

| PROJEKT | ŚCIEŻKA | DNI |
|---|---|---:|
| PASJANS | Logika (30) > Grafika (30) | **60** |
| PASJANS | Logika | 30 |
| SKLEP | Baza (60) > API (30) > Frontend (108) | **198** |
| SKLEP | Baza > API > WWW (103) | 193 |
| SKLEP | Backend (43) > API > Frontend | 181 |
| SKLEP | Backend > API > WWW | 176 |
| SKLEP | Baza > API | 90 |
| SKLEP | Backend > API | 73 |
| SKLEP | Baza | 60 |
| SKLEP | Backend | 43 |

Ścieżka krytyczna SKLEPU to **Baza → API → Frontend**. Backend (43 dni) i WWW (103 dni) mają zapas, bo równolegle trwają dłuższe Baza i Frontend.

**Wyjaśnienie i wnioski:**
- **Czas projektu to nie suma czasów zadań** (SKLEP: 344 dni), tylko najdłuższa ścieżka. Zadania niezależne od siebie (Baza i Backend, Frontend i WWW) mogą iść równolegle. Zakładamy nieograniczoną liczbę pracowników.
- **To nie jest też faktyczny czas z harmonogramu** (`MAX(koniec) - MIN(poczatek) + 1` = 289 dni dla SKLEPU). Faktyczny plan ma przerwy (maj–lipiec), a zadanie pyta o minimalny możliwy czas.
- **Dlaczego wystarczy startować od zadań bez zależności?** Czasy trwania są dodatnie, więc każdą ścieżkę da się przedłużyć „wstecz” aż do takiego zadania i tylko się wydłuży. Rozwiązanie wzorcowe startuje od **wszystkich** zadań. Daje to ten sam wynik, ale więcej wierszy: 13 zamiast 8 dla SKLEPU i 3 zamiast 2 dla PASJANSA (wszystkie „ogony” ścieżek).
- **Kierunek złączenia:** `d.od = s.nazwa` i `t.nazwa = d.co`, czyli doklejamy zadanie, które **czeka** na ostatnie zadanie ścieżki. Odwrotny kierunek też da dobry wynik, jeśli start będzie od zadań, od których nic nie zależy. Ważne, żeby nie pomylić kierunku tylko w jednym miejscu.
- **Rekurencja się kończy**, bo graf jest acykliczny (każdy krok idzie „w przód” po zależnościach).
- **Liczba ścieżek może rosnąć wykładniczo** (łańcuch rombów). Na kolokwium to akceptowalne, bo w rekurencyjnym `WITH` w Oracle nie da się zrobić `MAX` po poprzednikach wewnątrz rekurencji.
- **NULL-e:** zadanie bez dat ma czas NULL, więc każda ścieżka przez nie ma sumę NULL i `MAX` ją pomija. Jeśli brak dat ma znaczyć „0 dni”, trzeba dać `NVL(koniec - poczatek + 1, 0)`.
- **Zależności między projektami:** schemat ich nie zabrania. Obie wersje (moja i wzorcowa) przypisują ścieżkę do projektu **ostatniego** zadania, więc czas projektu uwzględnia wtedy zadania z innego projektu, na które trzeba czekać. Na danych wszystkie zależności są wewnątrz projektów. Jeśli liczyć tylko zadania własnego projektu, trzeba dodać `AND t.projekt = s.projekt` w części rekurencyjnej i zmienić start na „brak zależności **w tym samym projekcie**”.

**Wersja alternatywna (jak wzorcowa, start od każdego zadania):**
```sql
WITH czas (projekt, zad, ile) AS (
    SELECT projekt, nazwa, koniec - poczatek + 1 FROM zadanie
  UNION ALL
    SELECT t.projekt, t.nazwa, c.ile + (t.koniec - t.poczatek + 1)
    FROM czas c
    JOIN zalezy  d ON d.od = c.zad
    JOIN zadanie t ON t.nazwa = d.co
)
SELECT projekt, MAX(ile) AS min_czas
FROM czas
GROUP BY projekt;
```
Krótsza, bez `NOT EXISTS`, ale liczy też ścieżki zaczynające się w środku grafu. Wynik ten sam: PASJANS 60, SKLEP 198.

**Uwaga do rozwiązania wzorcowego:** poprawne. Tylko nadmiarowe (start od każdego zadania) i z niejawną decyzją, że zależności między projektami są wliczane.

---

## Najważniejsze wnioski z kolokwium

1. **„Dla każdego X” oznacza także X z wynikiem 0.** Zadania bez zależności (zadania 1 i 5) wymagają `LEFT JOIN`, a projekty bez kwalifikujących się zadań (zadanie 4) liczenia warunkowego zamiast filtra w `WHERE`.
2. **Po `LEFT JOIN` licz `COUNT(kolumna_z_prawej)`, a nie `COUNT(*)`.** `COUNT(*)` policzy wiersz z NULL-ami jako 1.
3. **Remisy w sortowaniu trzeba rozstrzygnąć jawnie** (`ORDER BY liczba DESC, nazwa`). Wzorcowe rozwiązanie zadania 1 o tym zapomina.
4. **Czytaj dokładnie nierówności w treści.** „Dłużej niż” to `>`, a nie `>=` (drugi błąd we wzorcu, zadanie 2).
5. **Licz dni jedną konwencją wszędzie** (`koniec - poczatek + 1` dla przedziałów domkniętych). W Oracle różnica dat to liczba dni.
6. **„Ile przedziałów naraz” sprawdzaj w punktach, a nie w parach.** Maksimum jest zawsze w którymś początku (albo końcu) przedziału. Alternatywnie: zdarzenia `+/-` i suma narastająca (`SUM … OVER (ORDER BY chwila)`, domyślne okno `RANGE` łączy zdarzenia z tego samego dnia).
7. **„Nie zależy od żadnego …” to `NOT EXISTS`.** Pusty zbiór poprzedników spełnia warunek sam. `NOT IN` jest bezpieczne tylko wtedy, gdy kolumna podzapytania nie może być NULL.
8. **Domknięcie przechodnie + `COUNT(DISTINCT)`.** Rekurencja z `UNION ALL` daje ścieżki, a nie pary, więc przy rombach te same pary się powtarzają.
9. **Najdłuższa ścieżka = wszystkie ścieżki z sumą wag + `MAX` na końcu.** Agregacji nie ma w części rekurencyjnej. Wystarczy startować od zadań bez poprzedników.
10. **Rekurencja kończy się, bo graf zależności jest acykliczny.** Przy możliwych cyklach potrzebne są `CYCLE` / `NOCYCLE`.
11. **Dane z kolokwium są małe i „grzeczne”** (brak NULL-i, rombów, projektów z zerem, równości w zadaniu 2). Błędy wzorcowych rozwiązań wychodzą dopiero na dodatkowych przypadkach testowych, więc warto je sobie dopisać.
