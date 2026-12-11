---
title: "2019/20 B: Zbiorniki i przepływy"
parent: Kolokwia
nav_order: 3
---

# SQL (Oracle): kolokwium „Zbiorniki i przepływy” (2019/20), rozwiązania i wnioski

Rozwiązania 6 zadań z klasówki 2019/20, wersja B (zbiorniki wodne i przepływy wody między nimi), z wynikami, wyjaśnieniem i pułapkami. Wyniki zostały sprawdzone przez wykonanie zapytań na podanych danych (w PostgreSQL 16, zapytania równoważne wersjom Oracle'owym). Przypadki brzegowe sprawdzono na **dodatkowych, wyraźnie opisanych danych testowych** (zawsze w transakcji wycofywanej przez `ROLLBACK`).

Kolokwium łączy materiał z czterech lekcji:

| Zadanie | Główna technika |
|---|---|
| 1 | `LEFT JOIN` + `COUNT(DISTINCT …)` |
| 2 | agregacja z arytmetyką dat w `HAVING`, porównanie bez dzielenia |
| 3 | maksimum sumy przedziałów nachodzących na siebie (punkty startu albo `SUM … OVER` po zdarzeniach) |
| 4 | kwantyfikator „wyłącznie” przez `NOT EXISTS` albo `COUNT(*) = COUNT(CASE …)` |
| 5 | domknięcie przechodnie (rekurencyjne `WITH` / `CONNECT BY`) z obsługą cykli |
| 6 | najdłuższa ścieżka ważona w grafie (rekurencja + `MAX`) |

---

## 0. Dane i ich pułapki

### Schemat

- `zbiornik(nazwa PK, pojemnosc)`: **`pojemnosc` może być NULL** (brak `NOT NULL`),
- `przeplyw(skad → zbiornik, dokad → zbiornik, od_kiedy, do_kiedy, ile)`, klucz główny `(skad, dokad, od_kiedy, do_kiedy)`.
  - `ile` to ilość wody **na dobę**, a przepływ trwa od `od_kiedy` do `do_kiedy` **włącznie**, czyli `do_kiedy - od_kiedy + 1` dni.
  - Klucz pozwala na **kilka przepływów między tą samą parą zbiorników** (w różnych terminach, także nachodzących na siebie) i na pętlę `skad = dokad`.
  - Nic nie zabrania **cykli** (A → B → A). Treść mówi wprost: „zapytania powinny działać dla dowolnych danych zgodnych z definicją tabel”.

> **Uwaga do skryptu postgresowego:** w `hydro-postgres.sql` klucz główny jest zapisany jako `PRIMARY KEY (skad, dokad, od_kiedy, do)`. Kolumny `do` nie ma (a `DO` to słowo zastrzeżone), więc `CREATE TABLE przeplyw` się nie wykonuje i wszystkie `INSERT`-y do niej padają. Wersja Oracle'owa ma poprawnie `do_kiedy`. Do testów poprawiono tę jedną rzecz. Polecenia `set lin 160` i `COMMIT` w wersji Oracle'owej to odpowiednio polecenie SQL*Plus i koniec transakcji, a nie część zadań.

> Daty w skrypcie Oracle'owym są napisami `'12-MAR-2019'`. Oracle zamienia je na `DATE` niejawnie według `NLS_DATE_FORMAT` (i języka sesji). Bezpieczniej pisać `DATE '2019-03-12'` albo `TO_DATE('12-03-2019', 'DD-MM-YYYY')`.

### Dane

| Zbiornik | Pojemność |
|---|---:|
| Gorny | 100 |
| Wschodni | 50 |
| Zachodni | 50 |
| Dolny | 200 |

| SKAD → DOKAD | OD–DO (marzec 2019) | Dni | ILE / dobę | Objętość |
|---|---|---:|---:|---:|
| Zachodni → Dolny | 10–13 | 4 | 2 | 8 |
| Wschodni → Dolny | 11–14 | 4 | 5 | 20 |
| Gorny → Wschodni | 12–15 | 4 | 10 | 40 |
| Gorny → Zachodni | 14–16 | 3 | 4 | 12 |

Graf przepływów to „romb”: **Gorny → {Wschodni, Zachodni} → Dolny**. Gorny tylko oddaje, Dolny tylko przyjmuje.

### Na co uważać

- **Zbiorniki bez przepływów w jedną stronę:** Gorny nic nie przyjmuje, Dolny nic nie oddaje. Zwykły `JOIN` je gubi (zadania 1, 3, 5).
- **Granice dat:** przepływ trwa **włącznie** z oboma końcami. W zadaniu 2 to, czy doda się `+ 1`, **zmienia wynik** (Gorny: 10,4 vs 9,5).
- **Powtórzone pary `(skad, dokad)`:** w danych ich nie ma, ale klucz je dopuszcza. Powtórzone momenty startu psują rozwiązanie wzorcowe zadania 3, a powtórzone krawędzie mnożą wiersze w rekurencji (zadanie 5).
- **Cykle w grafie:** w danych ich nie ma, ale wtedy rekurencja z zadań 5 i 6 się nie kończy (w Postgresie) albo kończy błędem.
- **NULL w `pojemnosc`:** porównanie z NULL daje UNKNOWN, co w `NOT EXISTS` działa jak „nie ma przeszkody” (zadanie 4).
- **Dane są bardzo małe** i kilka błędnych zapytań daje na nich przypadkiem dobry wynik (zadania 3 i 5). Dlatego przy każdym zadaniu jest kontrprzykład.

---

## Zadanie 1. Zbiorniki według liczby bezpośrednich dostawców

> Wypisz wszystkie zbiorniki malejąco wg liczby zbiorników, od których bezpośrednio przyjęły wodę.

**Pomysł:** dla zbiornika liczymy **różne** wartości `skad` w przepływach, w których jest on `dokad`. „Wszystkie zbiorniki” wymusza `LEFT JOIN` od tabeli `zbiornik`.

```sql
SELECT z.nazwa, COUNT(DISTINCT p.skad) AS przyjmuje_z
FROM zbiornik z
LEFT JOIN przeplyw p ON p.dokad = z.nazwa
GROUP BY z.nazwa
ORDER BY przyjmuje_z DESC, z.nazwa;
```

**Wynik:**

| NAZWA | PRZYJMUJE_Z |
|---|---:|
| Dolny | 2 |
| Wschodni | 1 |
| Zachodni | 1 |
| Gorny | **0** |

**Wyjaśnienie i wnioski:**
- **`COUNT(DISTINCT p.skad)`, a nie `COUNT(*)`.** Ten sam dostawca może mieć kilka przepływów do zbiornika (różne terminy), a liczymy zbiorniki, nie przepływy.
- **`COUNT(*)` przy `LEFT JOIN` to typowy błąd:** dla Gorny wiersz złączenia istnieje (z NULL-ami po prawej), więc `COUNT(*)` daje **1** zamiast 0:

  ```sql
  -- ŹLE: Gorny dostaje 1, a przepływy od tego samego dostawcy liczą się wielokrotnie
  SELECT z.nazwa, COUNT(*) FROM zbiornik z LEFT JOIN przeplyw p ON p.dokad = z.nazwa GROUP BY z.nazwa;
  ```
  `COUNT(DISTINCT p.skad)` pomija NULL, więc daje 0. Pamiętaj: przy `LEFT JOIN` licz kolumnę z prawej tabeli.
- **Remisy:** Wschodni i Zachodni mają po 1. Drugi klucz sortowania (`z.nazwa`) czyni wynik deterministycznym. Rozwiązanie wzorcowe go nie ma, co jest dopuszczalne, ale kolejność remisów jest wtedy przypadkowa.
- **Pętla `skad = dokad`** (dopuszczalna przez klucz) liczyłaby zbiornik jako własnego dostawcę. Jeśli tego nie chcemy, wystarczy dopisać `AND p.skad <> p.dokad` w `ON`.
- Rozwiązanie wzorcowe jest poprawne i równoważne.

---

## Zadanie 2. Średni wypływ co najmniej 10

> Wypisz zbiorniki, dla których średni wypływ w okresie od momentu rozpoczęcia pierwszego wypływu do momentu zakończenia ostatniego wypływu wynosił co najmniej 10.

**Pomysł:** średni wypływ = **łączna objętość, która wypłynęła**, podzielona przez **liczbę dni okresu** od `MIN(od_kiedy)` do `MAX(do_kiedy)`. Objętość jednego przepływu to `ile * (do_kiedy - od_kiedy + 1)`. Porównanie zapisujemy bez dzielenia.

```sql
SELECT skad AS zbiornik
FROM przeplyw
GROUP BY skad
HAVING SUM(ile * (do_kiedy - od_kiedy + 1)) >= 10 * (MAX(do_kiedy) - MIN(od_kiedy) + 1);
```

**Wynik:**

| ZBIORNIK |
|---|
| Gorny |

**Analiza:**

| Zbiornik | Objętość | Okres | Dni | Średnia | `+ 1` pominięte w obu miejscach |
|---|---:|---|---:|---:|---:|
| Gorny | 10·4 + 4·3 = **52** | 12–16 | 5 | **10,4** ✔ | 38 / 4 = **9,5** ✘ |
| Wschodni | 20 | 11–14 | 4 | 5 | 5 |
| Zachodni | 8 | 10–13 | 4 | 2 | 2 |

**Wyjaśnienie i wnioski:**
- **Daty są włącznie.** Przepływ 12–15 trwa 4 doby, nie 3. Bez `+ 1` (w obu miejscach) Gorny ma średnią 9,5 i **odpada**. To jedyny zbiornik w wyniku, więc ta granica decyduje o całym zadaniu. Mieszanie konwencji (`+ 1` tylko w liczniku) daje z kolei 52 / 4 = 13.
- **Okres liczymy od pierwszego startu do ostatniego końca**, a nie jako sumę długości przepływów. Dni, w których nic nie wypływa (przerwy), też są w okresie, a dni z kilkoma przepływami liczą się raz. Typowe błędy:
  - `AVG(ile) >= 10`: to średnia **szybkość** przepływów (Gorny: (10 + 4) / 2 = 7), bez uwzględnienia czasu trwania. Gorny odpada.
  - dzielenie przez `SUM(do_kiedy - od_kiedy + 1)` = 7: daje 52 / 7 ≈ 7,4. Dni 14–15, w których płyną oba przepływy, liczą się dwa razy.
- **Mnożenie zamiast dzielenia:** `SUM(...) >= 10 * dni` jest odporne na dzielenie całkowite (w Postgresie `date - date` to liczba całkowita) i na dzielenie przez zero.
- **Arytmetyka dat:** w Oracle `DATE - DATE` daje liczbę dni (typ `NUMBER`). Gdyby daty miały godziny, wynik byłby ułamkowy. W tych danych wszystkie daty są o północy.
- **Zbiorniki bez wypływów** (Dolny) nie pojawiają się, bo grupujemy tabelę `przeplyw`. To dobrze: dla nich okres jest pusty, a średnia nieokreślona.
- Rozwiązanie wzorcowe jest poprawne i równoważne.

---

## Zadanie 3. Maksymalny łączny wypływ w jednej chwili

> Wypisz zbiorniki według maksymalnej sumarycznej wartości równoczesnych wypływów.

**Pomysł:** dla każdego zbiornika szukamy dnia, w którym suma `ile` wszystkich jego **trwających** wypływów jest największa. Suma trwających przepływów rośnie tylko w dniu, w którym któryś się **zaczyna**. Wystarczy więc sprawdzić **dni startu** (bez powtórzeń!) i dla każdego zsumować przepływy, które wtedy trwają.

```sql
SELECT z.nazwa, COALESCE(MAX(m.razem), 0) AS maks_wyplyw
FROM zbiornik z
LEFT JOIN (
    SELECT s.skad, s.od_kiedy AS moment, SUM(p.ile) AS razem
    FROM (SELECT DISTINCT skad, od_kiedy FROM przeplyw) s
    JOIN przeplyw p ON p.skad = s.skad
                   AND p.od_kiedy <= s.od_kiedy AND s.od_kiedy <= p.do_kiedy
    GROUP BY s.skad, s.od_kiedy
) m ON m.skad = z.nazwa
GROUP BY z.nazwa
ORDER BY maks_wyplyw DESC, z.nazwa;
```

**Wynik:**

| NAZWA | MAKS_WYPLYW |
|---|---:|
| Gorny | **14** |
| Wschodni | 5 |
| Zachodni | 2 |
| Dolny | 0 |

**Przebieg dla Gorny:** w dniu 12 startuje przepływ do Wschodniego (10), więc suma wynosi 10. W dniu 14 startuje przepływ do Zachodniego (4), a pierwszy jeszcze trwa (do 15), więc suma wynosi **14**. W dniu 16 płynie już tylko 4.

**Wyjaśnienie i wnioski:**
- **Dlaczego wystarczą dni startu?** Funkcja „suma trwających przepływów w dniu d” zmienia się tylko w dniach startu (rośnie) i po dniach końca (maleje). Maksimum jest więc przyjmowane w którymś dniu startu.
- **Warunek „trwa w dniu d”:** `od_kiedy <= d AND d <= do_kiedy`, **obie nierówności nieostre** (daty włącznie).
- **`DISTINCT` w liście momentów jest konieczny.** To pomija rozwiązanie wzorcowe:

  > **Uwaga do rozwiązania wzorcowego:** podzapytanie `(SELECT skad AS zb, od_kiedy AS moment FROM przeplyw)` zawiera ten sam moment **tyle razy, ile przepływów z danego zbiornika startuje tego dnia**. Złączenie z `przeplyw` powiela wtedy wiersze i `SUM(ile)` liczy je wielokrotnie. Test: dodajemy przepływ Gorny → Dolny w dniu 14 marca (1 dzień, `ile = 1`). Prawdziwe maksimum to 10 + 4 + 1 = **15**, a rozwiązanie wzorcowe daje **30**. Na oryginalnych danych błąd nie wychodzi, bo żadne dwa przepływy z jednego zbiornika nie startują tego samego dnia. Poza tym wzorcowe rozwiązanie **nie sortuje** wyniku (a treść mówi „według…”) i pomija zbiorniki bez wypływów (Dolny). To ostatnie można uznać za dopuszczalne.

- **Typowy błąd: suma bez patrzenia na czas.**
  ```sql
  -- ŹLE: sumuje wszystkie wypływy, także te, które nigdy nie płyną równocześnie
  SELECT skad, SUM(ile) FROM przeplyw GROUP BY skad;
  ```
  Na oryginalnych danych daje **przypadkiem** poprawne 14 (oba przepływy Gorny nachodzą na siebie w dniach 14–15). Dla danych testowych Gorny → Wschodni 10–13 (`ile` 7) i Gorny → Zachodni 14–15 (`ile` 5) daje 12, choć poprawnie jest 7.
- **`LEFT JOIN` + `COALESCE`** dają wiersz dla Dolnego (0). Jeśli uznać, że „zbiorniki” to tylko te z wypływami, wystarczy zapytanie wewnętrzne z `GROUP BY skad`.

**Wersja alternatywna: zdarzenia + suma narastająca.** Każdy przepływ to dwa zdarzenia: `+ile` w dniu `od_kiedy` i `−ile` w dniu **`do_kiedy + 1`** (pierwszy dzień, w którym już nie płynie). Suma narastająca zdarzeń w porządku dat to wypływ w danym dniu.

```sql
WITH zdarzenia AS (
    SELECT skad, od_kiedy AS dzien,  ile AS zmiana FROM przeplyw
  UNION ALL
    SELECT skad, do_kiedy + 1,      -ile           FROM przeplyw
),
na_dzien AS (                         -- zdarzenia z jednego dnia scalamy przed sumą narastającą
    SELECT skad, dzien, SUM(zmiana) AS zmiana
    FROM zdarzenia
    GROUP BY skad, dzien
),
stan AS (
    SELECT skad, dzien,
           SUM(zmiana) OVER (PARTITION BY skad ORDER BY dzien) AS razem
    FROM na_dzien
)
SELECT skad, MAX(razem) AS maks_wyplyw
FROM stan
GROUP BY skad
ORDER BY maks_wyplyw DESC;
```

Wynik: Gorny 14, Wschodni 5, Zachodni 2 (ten sam).
- **`do_kiedy + 1`, a nie `do_kiedy`:** przepływ płynie jeszcze w dniu `do_kiedy`.
- **Scalanie zdarzeń z jednego dnia (`na_dzien`)** sprawia, że koniec jednego przepływu i start drugiego tego samego dnia nie dają chwilowego, fałszywego maksimum. Przy samym `ORDER BY dzien` domyślne okno `RANGE` też bierze wszystkie wiersze z tym samym dniem naraz, ale jawne scalenie jest czytelniejsze i nie zależy od rodzaju okna.
- Ta wersja jest **liniowo-logarytmiczna** (sortowanie), a wersja z momentami startu to złączenie kwadratowe względem liczby przepływów jednego zbiornika.

---

## Zadanie 4. Zbiorniki zasilane wyłącznie przez mniejsze

> Ile jest zbiorników, które bezpośrednio przyjmują wodę wyłącznie od zbiorników ściśle mniejszych od siebie.

**Pomysł:** „wyłącznie” to kwantyfikator ogólny, czyli **nie istnieje** dostawca o pojemności ≥ mojej. Liczymy zbiorniki, dla których nie ma takiego przepływu.

```sql
SELECT COUNT(*) AS ile_zbiornikow
FROM zbiornik d
WHERE NOT EXISTS (
    SELECT 1
    FROM przeplyw p
    JOIN zbiornik o ON o.nazwa = p.skad
    WHERE p.dokad = d.nazwa
      AND LNNVL(o.pojemnosc < d.pojemnosc)   -- „nie jest ściśle mniejszy”, także gdy NULL
);
```

**Wynik: 2** (Dolny i Gorny).

**Analiza:**

| Zbiornik | Pojemność | Dostawcy (pojemność) | Wszyscy ściśle mniejsi? |
|---|---:|---|---|
| Dolny | 200 | Wschodni (50), Zachodni (50) | ✔ |
| Wschodni | 50 | Gorny (100) | ✘ |
| Zachodni | 50 | Gorny (100) | ✘ |
| Gorny | 100 | **brak** | ✔ **pusto** (nie ma kontrprzykładu) |

**Wyjaśnienie i wnioski:**
- **Gorny nie przyjmuje wody wcale, a mimo to jest liczony.** `NOT EXISTS` nad pustym zbiorem jest prawdziwe („każdy z zera dostawców jest mniejszy”). Tak liczy rozwiązanie wzorcowe. Jeśli „przyjmują wodę wyłącznie od…” czytać jako „przyjmują wodę i to tylko od…”, wynik to **1** (sam Dolny). Na kolokwium warto napisać, którą interpretację się przyjmuje. Wersja wymagająca co najmniej jednego dostawcy:

  ```sql
  SELECT COUNT(*) AS ile_zbiornikow
  FROM (
      SELECT p.dokad
      FROM przeplyw p
      JOIN zbiornik o ON o.nazwa = p.skad
      JOIN zbiornik d ON d.nazwa = p.dokad
      GROUP BY p.dokad
      HAVING COUNT(*) = COUNT(CASE WHEN o.pojemnosc < d.pojemnosc THEN 1 END)
  );
  ```
  Wynik: **1**. „Wszystkie wiersze grupy spełniają warunek” to `COUNT(*) = COUNT(CASE WHEN warunek THEN 1 END)`. Grupy istnieją tylko dla zbiorników, które coś przyjmują, a warunek z NULL-em daje UNKNOWN, więc taki wiersz nie jest liczony jako spełniający.
- **NULL w `pojemnosc`.** Rozwiązanie wzorcowe szuka przeszkody warunkiem `oddaje.pojemnosc >= przyjmuje.pojemnosc`. Dla nieznanej pojemności warunek jest UNKNOWN, przeszkody „nie ma” i zbiornik **jest liczony**, choć nie wiemy, czy dostawca jest mniejszy. Test: dodajemy zbiornik `Nieznany` (pojemność NULL) z przepływem do Dolnego. Rozwiązanie wzorcowe daje **3** (Gorny, Dolny i pusty `Nieznany`), wersja z `LNNVL` daje **2** (Gorny i `Nieznany`, bez Dolnego), a wersja z `HAVING` daje **0**.
  - `LNNVL(warunek)` to funkcja Oracle: zwraca TRUE, gdy warunek jest FALSE **albo UNKNOWN**. Przenośny odpowiednik: `(o.pojemnosc >= d.pojemnosc OR o.pojemnosc IS NULL OR d.pojemnosc IS NULL)`. W Postgresie nie ma `LNNVL`, testowano tę drugą postać.
  - **Błędne „zaprzeczenie”:** `NOT (o.pojemnosc < d.pojemnosc)` przy NULL to nadal UNKNOWN, więc niczego nie naprawia.
- **„Ściśle mniejszych”:** przeszkodą jest dostawca o pojemności **równej** (`>=`, a nie `>`). Wschodni i Zachodni mają po 50, więc gdyby wymieniały się wodą, żaden by się nie liczył.
- **Typowy błąd: warunek pozytywny z `EXISTS`** („istnieje mniejszy dostawca”) liczy też zbiorniki, które mają **dodatkowo** większego dostawcę. „Wyłącznie” zawsze wymaga `NOT EXISTS` (albo porównania liczników).

---

## Zadanie 5. Zbiorniki według liczby wszystkich (pośrednich) dostawców

> Wypisz wszystkie zbiorniki malejąco wg liczby zbiorników, od których przyjęły wodę (niekoniecznie bezpośrednio).

**Pomysł:** domknięcie przechodnie grafu przepływów (para `(skad, dokad)` = „woda z `skad` mogła dotrzeć do `dokad`”), a potem to samo liczenie co w zadaniu 1. To dokładnie wzorzec „poprawnego domknięcia przechodniego” z lekcji o rekurencji: **najpierw usuwamy powtórzone krawędzie, potem chronimy się przed cyklami** klauzulą `CYCLE`.

```sql
WITH krawedz AS (
    SELECT DISTINCT skad, dokad FROM przeplyw
),
dociera (skad, dokad) AS (
    SELECT skad, dokad FROM krawedz
  UNION ALL
    SELECT k.skad, d.dokad
    FROM krawedz k
    JOIN dociera d ON k.dokad = d.skad
) CYCLE skad, dokad SET cykl TO 'T' DEFAULT 'N'
SELECT z.nazwa, COUNT(DISTINCT d.skad) AS przyjmuje_z
FROM zbiornik z
LEFT JOIN dociera d ON d.dokad = z.nazwa AND d.cykl = 'N'
GROUP BY z.nazwa
ORDER BY przyjmuje_z DESC, z.nazwa;
```

**Wynik:**

| NAZWA | PRZYJMUJE_Z |
|---|---:|
| Dolny | **3** (Wschodni, Zachodni, Gorny) |
| Wschodni | 1 |
| Zachodni | 1 |
| Gorny | 0 |

**Wyjaśnienie i wnioski:**
- **Krok rekurencji dokleja krawędź z przodu:** jeśli woda z `d.skad` dociera do `d.dokad`, a `k.skad` oddaje wodę do `d.skad`, to woda z `k.skad` też dociera do `d.dokad`.
- **`COUNT(DISTINCT …)`**: Gorny dociera do Dolnego dwiema drogami (przez Wschodni i przez Zachodni), więc para (Gorny, Dolny) pojawia się dwa razy.
- **Cykle (dowolne dane!).** Rozwiązanie wzorcowe nie ma `CYCLE`. Po dodaniu przepływu Dolny → Gorny (test):
  - w Postgresie rekurencja wzorcowa **nie kończy się** (przerwana `statement_timeout`),
  - w Oracle wiersz `(skad, dokad)` powtarza przodka, więc pojawi się błąd **`ORA-32044: cycle detected while executing recursive WITH query`**,
  - wersja z `CYCLE` kończy się i daje **4 dla każdego zbiornika**: w cyklu każdy dostaje wodę od każdego, **także od siebie**. Jeśli zbiornik nie ma liczyć sam siebie, dopisujemy `AND d.skad <> z.nazwa`.
  - W Postgresie składnia to `CYCLE skad, dokad SET cykl USING sciezka` (od wersji 14). Tam można też użyć `UNION` zamiast `UNION ALL`, co samo usuwa powtórki i kończy obliczenie. W Oracle rekurencyjne `WITH` wymaga `UNION ALL`.
- **Powtórzone krawędzie mnożą wiersze.** Rozwiązanie wzorcowe startuje z `przeplyw`, a nie z `DISTINCT skad, dokad`. Po dodaniu po jednym drugim przepływie Gorny → Wschodni i Wschodni → Dolny (test) rekurencja wzorcowa produkuje **11** wierszy, a wersja z `krawedz` **6**. Wynik końcowy jest ten sam (dzięki `DISTINCT` w `COUNT`), ale przy wielu powtórzeniach liczba ścieżek rośnie wykładniczo. Za „nieefektywne sformułowanie” można było stracić punkt.
- **`LEFT JOIN` od `zbiornik`**: Gorny ma 0, a nie znika.

**Wersja z `CONNECT BY`** (jak w rozwiązaniu wzorcowym, ale odporna na cykle):

```sql
SELECT z.nazwa, COUNT(DISTINCT h.skad) AS przyjmuje_z
FROM zbiornik z
LEFT JOIN (
    SELECT CONNECT_BY_ROOT dokad AS dokad, skad
    FROM (SELECT DISTINCT skad, dokad FROM przeplyw)
    CONNECT BY NOCYCLE PRIOR skad = dokad      -- idziemy „pod prąd”
) h ON h.dokad = z.nazwa
GROUP BY z.nazwa
ORDER BY przyjmuje_z DESC, z.nazwa;
```
- Brak `START WITH` oznacza, że **każda krawędź jest korzeniem**. `CONNECT_BY_ROOT dokad` to zbiornik, od którego zaczęliśmy wędrówkę w górę rzeki.
- Bez `NOCYCLE` dane z cyklem dają **`ORA-01436: CONNECT BY loop in user data`**. Rozwiązanie wzorcowe `NOCYCLE` nie ma.

**Interpretacja z czasem (dla dociekliwych).** Treść nie wspomina o czasie, więc wystarczy graf. Można jednak żądać, by woda z A rzeczywiście mogła dotrzeć do C: przepływ B → C musi trwać jeszcze **w dniu lub po dniu**, w którym woda z A pojawiła się w B.

```sql
WITH woda (zrodlo, zb, od_dnia) AS (
    SELECT skad, dokad, od_kiedy FROM przeplyw
  UNION ALL
    SELECT w.zrodlo, p.dokad, GREATEST(p.od_kiedy, w.od_dnia)
    FROM woda w
    JOIN przeplyw p ON p.skad = w.zb AND p.do_kiedy >= w.od_dnia
) CYCLE zrodlo, zb SET cykl TO 'T' DEFAULT 'N'
SELECT z.nazwa, COUNT(DISTINCT w.zrodlo) AS przyjmuje_z
FROM zbiornik z
LEFT JOIN woda w ON w.zb = z.nazwa AND w.zrodlo <> z.nazwa
GROUP BY z.nazwa
ORDER BY przyjmuje_z DESC, z.nazwa;
```
Na oryginalnych danych wynik jest **ten sam** (woda z Gorny jest we Wschodnim od 12 marca, a Wschodni oddaje do Dolnego do 14 marca). Droga przez Zachodni jest „zamknięta” (woda z Gorny dociera tam 14, a Zachodni → Dolny kończy się 13). Gdyby przepływ Gorny → Wschodni przesunąć na 15–16 marca, wersja grafowa dalej dawałaby Dolnemu 3, a czasowa **2**.

---

## Zadanie 6 (*). Minimalny czas przeprowadzenia wszystkich przepływów

> Jaka jest minimalna liczba dni, w czasie której można przeprowadzić wszystkie przepływy tak, aby wpływy do zbiornika zaczynały się dopiero po zakończeniu wszystkich wypływów z tego zbiornika? Można jedynie przesuwać przepływy w czasie; nie można zmieniać czasu ich trwania ani ilości płynącej wody. (RECURSIVE WITH się przyda.)

**Pomysł:** warunek tworzy **zależności między przepływami**: przepływ X → V (wpływ do V) może ruszyć dopiero po zakończeniu **każdego** przepływu V → W (wypływu z V). Najpierw opróżniamy zbiorniki „w dół rzeki”, potem dolewamy „z góry”. Minimalny czas to **najdłuższy łańcuch zależności** (ścieżka krytyczna), w którym wagą przepływu jest jego długość w dniach.

Niech `czas(V)` = najwcześniejszy dzień, w którym mogą być skończone wszystkie wypływy z V. Wtedy:
- `czas(V) = 0`, gdy V nic nie oddaje,
- `czas(X) = max po przepływach X → V z (czas(V) + długość przepływu)`.

Agregacji (`MAX`) nie wolno użyć w części rekurencyjnej, więc wyliczamy **wszystkie** łańcuchy i bierzemy maksimum na końcu.

```sql
WITH czas (zb, ile_czasu) AS (
    SELECT nazwa, 0 FROM zbiornik
  UNION ALL
    SELECT p.skad, c.ile_czasu + (p.do_kiedy - p.od_kiedy + 1)
    FROM przeplyw p
    JOIN czas c ON p.dokad = c.zb
) CYCLE zb SET cykl TO 'T' DEFAULT 'N'
SELECT CASE WHEN MAX(cykl) = 'T' THEN NULL     -- cykl: harmonogramu nie da się ułożyć
            ELSE MAX(ile_czasu) END AS min_dni
FROM czas;
```

**Wynik: 8.**

**Analiza (`czas` dla zbiorników i najwcześniejszy harmonogram):**

| Zbiornik | czas | Skąd |
|---|---:|---|
| Dolny | 0 | nic nie oddaje |
| Wschodni | 4 | 0 + 4 (Wschodni → Dolny) |
| Zachodni | 4 | 0 + 4 (Zachodni → Dolny) |
| Gorny | **8** | max(4 + 4 przez Wschodni, 4 + 3 przez Zachodni) |

Przepływ X → V zaczyna się najwcześniej w dniu `czas(V) + 1`:

| Przepływ | Dni | Start | Koniec |
|---|---:|---:|---:|
| Wschodni → Dolny | 4 | 1 | 4 |
| Zachodni → Dolny | 4 | 1 | 4 |
| Gorny → Wschodni | 4 | 5 | **8** |
| Gorny → Zachodni | 3 | 5 | 7 |

**Wyjaśnienie i wnioski:**
- **Kierunek zależności jest „pod prąd”:** wypływy z V idą **przed** wpływami do V. Łatwo to odwrócić. Wtedy liczy się co prawda tę samą liczbę dni (8, bo najdłuższa ścieżka nie zależy od kierunku przechodzenia), ale harmonogram jest błędny: Gorny → Wschodni w dniach 1–4, a Wschodni → Dolny w dniach 5–8, czyli wpływ do Wschodniego **przed** wypływem.
- **Długość przepływu to `do_kiedy - od_kiedy + 1`** (daty włącznie), a kolejny przepływ w łańcuchu zaczyna się **następnego dnia**, więc długości po prostu się sumują.
- **Oryginalny harmonogram trwa 7 dni (10–16 marca), ale łamie warunek:** Wschodni przyjmuje wodę od 12, a oddaje do 14. Wynik 8 jest więc **dłuższy** niż oryginał, co jest w porządku.
- **Typowe błędy:** suma długości wszystkich przepływów (**15**, ignoruje to, że niezależne przepływy mogą iść równolegle) albo `MAX(do_kiedy) - MIN(od_kiedy) + 1` z danych (**7**, ignoruje warunek).
- **Start od wszystkich zbiorników z zerem** (jak w rozwiązaniu wzorcowym) jest wygodny: łańcuch zaczyna się w dowolnym zbiorniku, a pusty graf daje `MAX(0) = 0`. Równoważnie można startować od przepływów:

  ```sql
  WITH lancuch (skad, dlugosc) AS (
      SELECT skad, do_kiedy - od_kiedy + 1 FROM przeplyw
    UNION ALL
      SELECT p.skad, l.dlugosc + (p.do_kiedy - p.od_kiedy + 1)
      FROM lancuch l
      JOIN przeplyw p ON p.dokad = l.skad
  )
  SELECT COALESCE(MAX(dlugosc), 0) AS min_dni FROM lancuch;
  ```
  Wynik: **8**. `COALESCE` obsługuje brak przepływów.
- **Cykle.** Przy cyklu (także pętli `skad = dokad`) harmonogram **nie istnieje**: wpływ do V musiałby się zacząć po wypływie, który sam czeka na ten wpływ.

  > **Uwaga do rozwiązania wzorcowego:** nie obsługuje cykli. Po dodaniu przepływu Dolny → Gorny (test) w Postgresie zapytanie **nie kończy się** (licznik `ile_czasu` rośnie bez końca, więc żaden wiersz nie jest powtórzeniem). W Oracle wykrywanie cykli w rekurencyjnym `WITH` jest heurystyczne (lekcja 4): przy rosnącym liczniku można dostać `ORA-32044` albo zapytanie działające bez końca. Wersja z `CYCLE zb` kończy się (25 wierszy) i zwraca **NULL** jako sygnał „nie da się”. Cykl wykrywamy po samym zbiorniku: łańcuch, który wraca do odwiedzonego już zbiornika, to cykl w grafie.

- **Złożoność:** rekurencja przechodzi **wszystkie ścieżki**, a w grafie „kaskady rombów” ich liczba rośnie wykładniczo. Na kolokwium to akceptowane (agregacji w rekurencji nie ma), ale warto o tym wiedzieć.

---

## Najważniejsze wnioski z kolokwium

1. **Ustal konwencję granic dat.** Przepływ od 12 do 15 trwa 4 dni (`do - od + 1`). W zadaniu 2 to jedno `+ 1` decyduje o całym wyniku (10,4 vs 9,5).
2. **„Wszystkie zbiorniki” = `LEFT JOIN` od `zbiornik`** i liczenie kolumny z prawej tabeli (`COUNT(DISTINCT p.skad)`), a nie `COUNT(*)`, które dla pustego dopasowania daje 1.
3. **Liczymy obiekty, nie wiersze złączenia:** `COUNT(DISTINCT …)`, gdy ten sam dostawca może wystąpić wiele razy (kilka przepływów, kilka ścieżek).
4. **Średnia „w okresie”** to łączna objętość podzielona przez długość okresu, a nie `AVG(ile)` ani suma długości przepływów. Porównania zapisuj przez mnożenie.
5. **Maksimum sumy nachodzących przedziałów:** sprawdź **różne** dni startu albo zrób zdarzenia `+ile` / `−ile` (w dniu `do + 1`) z sumą narastającą. Powtórzone momenty bez `DISTINCT` mnożą sumy (błąd w rozwiązaniu wzorcowym).
6. **„Wyłącznie” = `NOT EXISTS` kontrprzykładu** albo `COUNT(*) = COUNT(CASE WHEN warunek THEN 1 END)`. Pierwsza wersja liczy też zbiorniki bez dostawców (prawda pusta), druga nie. Napisz, którą interpretację przyjmujesz.
7. **NULL w warunku „przeszkody” w `NOT EXISTS` przepuszcza wiersz.** Użyj `LNNVL(...)` albo dopisz jawne `IS NULL`.
8. **Domknięcie przechodnie dla dowolnych danych:** krawędzie przez `DISTINCT`, potem rekurencja z `CYCLE` (lub `CONNECT BY NOCYCLE`). Bez tego cykl daje `ORA-32044` / `ORA-01436` albo nieskończoną pętlę.
9. **Minimalny czas przy zależnościach = najdłuższa ścieżka ważona.** Rekurencja liczy wszystkie łańcuchy, `MAX` bierzemy na końcu. Pilnuj kierunku zależności (tu: najpierw wypływy, potem wpływy).
10. **Rekurencja z rosnącym licznikiem nie powtarza wierszy,** więc cykl w grafie nie zostanie zauważony bez `CYCLE` po kolumnie wierzchołka.
11. **Małe dane maskują błędy.** Naiwna suma w zadaniu 3, brak `DISTINCT` momentów, brak ochrony przed cyklami dają tu dobre wyniki. Zawsze dorób w głowie kontrprzykład: powtórzony dzień startu, przepływy rozłączne w czasie, cykl, NULL.
