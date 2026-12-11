---
title: "2018/19 B: Kontrakty"
parent: Kolokwia
nav_order: 5
---

# SQL (Oracle): kolokwium „Kontrakty” (2018/19), rozwiązania i wnioski

Rozwiązania 7 zadań z kolokwium (wersja B) o produkcji i handlu towarami między krajami, z wynikami, wyjaśnieniem i pułapkami. Wyniki zostały sprawdzone przez wykonanie zapytań na danych z pliku `kontrakty.sql`.

Kolokwium sprawdza głównie złączenia, agregację i podzapytania. Większość zadań to warianty jednego problemu: **brak wiersza oznacza 0**.

| Zadanie | Główna technika |
|---|---|
| 1 | złączenie po dwóch kolumnach, `COUNT(DISTINCT …)` |
| 2 | self-join „w obie strony”, `kto < komu` przeciw duplikatom |
| 3 | `LEFT JOIN` z warunkiem w `ON`, `COALESCE(SUM(…), 0)` |
| 4 | agregacja przed porównaniem, `LEFT JOIN` + `COALESCE` |
| 5 | maksimum w grupie z remisami (`RANK` albo podzapytanie skorelowane) |
| 6 | „następny na liście” z remisami: `DENSE_RANK` albo `MAX(…) < …` / `NOT EXISTS` |
| 7 | lista wszystkich krajów (`UNION`) + bilans przez `UNION ALL` ze znakiem |

---

## 0. Dane i ich pułapki

### Schemat

- `produkuje(kto, co, ile)`, **PK `(kto, co)`**: kraj `kto` produkuje `ile` towaru `co`.
- `sprzedaje(kto, komu, co, ile)`, **PK `(kto, co, komu)`**: kraj `kto` sprzedaje krajowi `komu` `ile` towaru `co`.
- **Nie ma tabeli krajów ani towarów.** Zbiór krajów trzeba wyliczyć z obu tabel (`produkuje.kto`, `sprzedaje.kto`, `sprzedaje.komu`).
- **Kolumna `ile` nie ma `NOT NULL` ani `CHECK (ile > 0)`.** Może więc być 0 (a formalnie nawet NULL albo liczba ujemna).
- **Brak wiersza oznacza 0** (tak mówi treść). To główna myśl całego kolokwium.
- Klucz `sprzedaje` nie zabrania wiersza `kto = komu` (sprzedaż samemu sobie).

> `set lin 160` w skrypcie to polecenie **SQL*Plus** (szerokość wydruku), a nie SQL. W innym narzędziu można je pominąć.

### Produkcja

| KTO | CO | ILE |
|---|---|---:|
| Rosja | wegiel | 600 |
| Ukraina | wegiel | 200 |
| Polska | wegiel | 100 |
| Czechy | wegiel | 50 |
| Rumunia | wegiel | 50 |
| Polska | jablka | 60 |
| Bialorus | jablka | 10 |
| Polska | wieprzowina | 60 |

### Handel

| KTO → KOMU | CO | ILE |
|---|---|---:|
| Rosja → Chiny | wegiel | 300 |
| Rosja → Polska | wegiel | 70 |
| Ukraina → Polska | wegiel | 30 |
| Czechy → Slowacja | wegiel | 20 |
| Rumunia → Moldawia | wegiel | 20 |
| Polska → Slowacja | wegiel | 15 |
| Bialorus → Rosja | jablka | 51 |
| Polska → Bialorus | jablka | 50 |
| Polska → Bialorus | wieprzowina | 50 |
| Bialorus → Polska | wieprzowina | 50 |
| Bialorus → Rosja | wieprzowina | 45 |

### Eksport kraju w podziale na towary (suma `sprzedaje` po `kto, co`) i produkcja

| KTO | CO | EKSPORT | PRODUKCJA |
|---|---|---:|---:|
| Bialorus | jablka | 51 | 10 |
| Bialorus | wieprzowina | 95 | *(brak wiersza = 0)* |
| Czechy | wegiel | 20 | 50 |
| Polska | jablka | 50 | 60 |
| Polska | wegiel | 15 | 100 |
| Polska | wieprzowina | 50 | 60 |
| Rosja | wegiel | 370 | 600 |
| Rumunia | wegiel | 20 | 50 |
| Ukraina | wegiel | 30 | 200 |

### Na co uważać

- **Brak wiersza = 0.** Białoruś sprzedaje 95 wieprzowiny, choć w `produkuje` nie ma dla niej wiersza. Zwykły `JOIN` z `produkuje` ją zgubi (zadanie 4). Białoruś nie handluje węglem, a w zadaniu 7 też jest „krajem” z konsumpcją 0.
- **Wiersz z `ile = 0` to też „brak”.** Treść każe rozumieć brak wiersza jako 0, więc wiersz z zerem nie może dawać więcej niż brak wiersza. W zadaniach 1 i 2 trzeba dopisać `ile > 0`, a w zadaniu 3 jest to wprost w treści („niezerowej ilości”).
- **Eksport to suma po odbiorcach.** Rosja sprzedaje węgiel dwóm krajom (300 + 70), więc w zadaniach 3, 4 i 6 trzeba najpierw sumować po `(kto, co)`.
- **Remisy są w danych:** import wieprzowiny Polska 50 = Białoruś 50 (zadanie 5), eksport węgla Czechy 20 = Rumunia 20 (zadanie 6), konsumpcja węgla Czechy 30 = Rumunia 30 (zadanie 7).
- **Kraje bez żadnej roli w danym towarze:** Chiny, Słowacja i Mołdawia tylko importują, a Białoruś w ogóle nie dotyka węgla. Przy zbiorze krajów trzeba je świadomie włączyć albo wykluczyć.
- **Oracle a inne bazy:** `NVL(x, 0)` istnieje tylko w Oracle. `COALESCE(x, 0)` działa wszędzie i w notatce używam go.

---

## Zadanie 1. Ile krajów kupuje towar, który produkuje

**Pomysł:** szukamy par (kraj, towar), dla których kraj **jest odbiorcą** (`sprzedaje.komu`) i **producentem** (`produkuje.kto`) tego samego towaru. Złączenie idzie po **dwóch kolumnach**: kraju i towarze. Na koniec liczymy **różne** kraje.

```sql
SELECT COUNT(DISTINCT s.komu) AS ile_krajow
FROM sprzedaje s
JOIN produkuje p ON p.kto = s.komu AND p.co = s.co
WHERE s.ile > 0 AND p.ile > 0;
```

**Wynik:**

| ILE_KRAJOW |
|---:|
| 2 |

Pasujące wiersze złączenia:

| KOMU | CO | OD KOGO | KUPUJE | PRODUKUJE |
|---|---|---|---:|---:|
| Polska | wegiel | Rosja | 70 | 100 |
| Polska | wegiel | Ukraina | 30 | 100 |
| Polska | wieprzowina | Bialorus | 50 | 60 |
| Bialorus | jablka | Polska | 50 | 10 |

Są to **Polska** (węgiel, wieprzowina) i **Białoruś** (jabłka). Rosja kupuje jabłka i wieprzowinę, ale produkuje tylko węgiel, więc się nie liczy.

**Wyjaśnienie i wnioski:**
- **`COUNT(DISTINCT …)`, a nie `COUNT(*)`.** Złączenie ma 4 wiersze, bo Polska kupuje węgiel od dwóch krajów i dodatkowo kupuje wieprzowinę. `COUNT(*)` dałby **4**, a pytanie dotyczy krajów.
- **Złączenie tylko po kraju to błąd:** `ON p.kto = s.komu` bez `p.co = s.co` liczyłoby kraj, który kupuje cokolwiek i produkuje cokolwiek. Rosja (kupuje jabłka, produkuje węgiel) weszłaby do wyniku.
- **`ile > 0` po obu stronach:** wiersz `produkuje` z zerem albo sprzedaż 0 sztuk to według treści „brak produkcji” i „brak przepływu”.
- **Przypadek brzegowy:** wiersz `kto = komu` (sprzedaż samemu sobie) jest dozwolony przez klucz. Jeśli nie chcemy uznawać go za „kupowanie”, wystarczy dopisać `AND s.kto <> s.komu`. Na tych danych nie ma to znaczenia.

**Wersja z `EXISTS`** (bez ryzyka powielenia, więc wystarczy zwykłe `DISTINCT`):
```sql
SELECT COUNT(*) AS ile_krajow
FROM (SELECT DISTINCT s.komu
      FROM sprzedaje s
      WHERE s.ile > 0
        AND EXISTS (SELECT 1 FROM produkuje p
                    WHERE p.kto = s.komu AND p.co = s.co AND p.ile > 0));
```
Wynik ten sam: **2**.

Rozwiązanie wzorcowe jest takie samo jak pierwsza wersja (stary zapis złączenia przecinkiem).

---

## Zadanie 2. Pary krajów z przepływem w obie strony

> Wypisz wszystkie pary krajów, między którymi zachodzi przepływ jakiegoś towaru w obie strony. Nie wypisuj dwukrotnie tej samej pary w dwóch różnych kolejnościach.

**Pomysł:** self-join tabeli `sprzedaje`. Wiersz `s` to przepływ A → B, wiersz `p` to przepływ B → A **tego samego towaru**. Warunek `s.kto < s.komu` zostawia każdą parę tylko w jednej kolejności.

```sql
SELECT DISTINCT s.kto AS kraj1, s.komu AS kraj2
FROM sprzedaje s
JOIN sprzedaje p ON p.kto = s.komu
                AND p.komu = s.kto
                AND p.co = s.co
WHERE s.ile > 0 AND p.ile > 0
  AND s.kto < s.komu;
```

**Wynik:**

| KRAJ1 | KRAJ2 |
|---|---|
| Bialorus | Polska |

Białoruś i Polska wymieniają się **wieprzowiną** (po 50 w każdą stronę).

**Wyjaśnienie i wnioski:**
- **„Jakiegoś towaru w obie strony”** czytamy jako ten sam towar w obu kierunkach. Bez `p.co = s.co` para Białoruś–Polska weszłaby też przez kombinację „Polska → Białoruś jabłka” i „Białoruś → Polska wieprzowina”. Na tych danych wynik się nie zmienia (para i tak jest), ale dla innych danych to inne zapytanie: dwa kraje handlujące różnymi towarami w przeciwnych kierunkach nie mają „przepływu towaru w obie strony”.
- **`s.kto < s.komu` zamiast `<>`.** Warunek `<>` przepuściłby obie kolejności: (Bialorus, Polska) i (Polska, Bialorus). Porządek leksykograficzny wybiera jedną. Przy okazji odpada wiersz `kto = komu`.
- **`DISTINCT` jest potrzebne**, bo para może wymieniać kilka towarów w obie strony i wtedy pojawiłaby się kilka razy.
- **`ile > 0` ma znaczenie.** Test: po dopisaniu `('Polska','Rosja','wieprzowina',0)` i `('Rosja','Polska','wieprzowina',0)` zapytanie bez tego warunku zwraca dodatkowo parę **(Polska, Rosja)**, choć żaden towar nie płynie.

**Wersja z `LEAST` / `GREATEST` i grupowaniem** (bez self-joinu):
```sql
SELECT DISTINCT LEAST(kto, komu) AS kraj1, GREATEST(kto, komu) AS kraj2
FROM sprzedaje
WHERE ile > 0 AND kto <> komu
GROUP BY LEAST(kto, komu), GREATEST(kto, komu), co
HAVING COUNT(*) = 2;
```
Dla pary krajów i towaru są co najwyżej dwa wiersze (klucz `(kto, co, komu)`): A → B i B → A. `COUNT(*) = 2` oznacza więc „w obie strony”. Wynik ten sam.

Rozwiązanie wzorcowe jest równoważne pierwszej wersji.

---

## Zadanie 3. Producenci węgla według łącznego eksportu węgla

> Wypisz producentów niezerowej ilości węgla w kolejności malejącego łącznego eksportu węgla.

**Pomysł:** wychodzimy od **producentów** węgla (`produkuje`, `ile > 0`) i dołączamy `LEFT JOIN`-em ich sprzedaż węgla. Producent, który nic nie eksportuje, ma zostać w wyniku z eksportem 0.

```sql
SELECT p.kto, COALESCE(SUM(s.ile), 0) AS eksport
FROM produkuje p
LEFT JOIN sprzedaje s ON s.kto = p.kto
                     AND s.co  = p.co          -- czyli 'wegiel'
WHERE p.co = 'wegiel' AND p.ile > 0
GROUP BY p.kto
ORDER BY eksport DESC, p.kto;
```

**Wynik:**

| KTO | EKSPORT |
|---|---:|
| Rosja | 370 |
| Ukraina | 30 |
| Czechy | 20 |
| Rumunia | 20 |
| Polska | 15 |

**Wyjaśnienie i wnioski:**
- **Warunek na towar sprzedaży musi być w `ON`, nie w `WHERE`.** To ta sama pułapka co w lekcji o złączeniach („`ON` czy `WHERE`?”). `WHERE s.co = 'wegiel'` odrzuciłby wiersze z NULL-em, czyli producentów bez eksportu, i `LEFT JOIN` zamieniłby się w zwykły `JOIN`. Na tych danych każdy producent węgla coś eksportuje, więc wynik się nie zmienia, ale dla producenta bez eksportu (np. nowy wiersz `('Slowacja','wegiel',5)`) wersja z `WHERE` by go zgubiła.
- **Pominięcie towaru w `ON` to błąd, który widać na tych danych:**
  ```sql
  -- ŹLE: brak s.co = p.co, do węgla doliczają się wszystkie towary eksportera
  ... LEFT JOIN sprzedaje s ON s.kto = p.kto
  WHERE p.co = 'wegiel' AND p.ile > 0 ...
  ```
  Polska dostaje wtedy eksport **115** (15 węgla + 50 jabłek + 50 wieprzowiny) i ląduje na drugim miejscu.
- **`COALESCE(SUM(…), 0)`:** `SUM` z samych NULL-i to NULL, a nie 0. Bez `COALESCE` producent bez eksportu miałby NULL, a w Oracle NULL przy `ORDER BY … DESC` trafia **na początek** listy (domyślnie `NULLS FIRST` przy `DESC`).
- **Złączenie nie powiela wierszy:** po stronie `produkuje` dla `(kto, 'wegiel')` jest co najwyżej jeden wiersz (klucz), więc suma eksportu jest liczona raz.
- **Remis Czechy–Rumunia (20):** dopisane `p.kto` w `ORDER BY` daje deterministyczną kolejność.
- Eksporterzy węgla, którzy go nie produkują, nie są „producentami”, więc słusznie ich nie ma.

**Wersja z podzapytaniem skalarnym:**
```sql
SELECT p.kto,
       (SELECT COALESCE(SUM(s.ile), 0) FROM sprzedaje s
        WHERE s.kto = p.kto AND s.co = 'wegiel') AS eksport
FROM produkuje p
WHERE p.co = 'wegiel' AND p.ile > 0
ORDER BY eksport DESC, p.kto;
```

Rozwiązanie wzorcowe jest takie samo jak pierwsza wersja (z `NVL`), tylko bez rozstrzygania remisów.

---

## Zadanie 4. Kraje, które sprzedają jakiegoś towaru więcej, niż go produkują

**Pomysł:** najpierw **sumujemy eksport** każdego kraju dla każdego towaru (po wszystkich odbiorcach), potem dołączamy produkcję `LEFT JOIN`-em i porównujemy z `COALESCE(produkcja, 0)`.

```sql
WITH eksport AS (
    SELECT kto, co, SUM(ile) AS ile
    FROM sprzedaje
    GROUP BY kto, co
)
SELECT DISTINCT e.kto
FROM eksport e
LEFT JOIN produkuje p ON p.kto = e.kto AND p.co = e.co
WHERE e.ile > COALESCE(p.ile, 0);
```

**Wynik:**

| KTO |
|---|
| Bialorus |

Białoruś spełnia warunek **dwukrotnie**: jabłka (eksport 51 > produkcja 10) i wieprzowina (95 > brak wiersza, czyli 0). Pozostali eksportują mniej, niż produkują (patrz tabela w sekcji 0). Polska jest blisko: 50 z 60 jabłek i 50 z 60 wieprzowiny.

**Wyjaśnienie i wnioski:**
- **Najpierw suma, potem porównanie.** Typowy błąd to porównanie pojedynczych wierszy sprzedaży: `s.ile > p.ile`. Gdyby Polska sprzedała 50 wieprzowiny Białorusi i 50 innemu krajowi, każdy wiersz z osobna (50 ≤ 60) przeszedłby test, a łącznie 100 > 60.
- **`LEFT JOIN` + `COALESCE`, bo brak produkcji to 0.** Przy zwykłym `JOIN` Białoruś z wieprzowiną odpada. Tutaj wynik się nie zmienia (Białoruś i tak przechodzi przez jabłka), ale kraj, który **tylko** odsprzedaje towar, zniknąłby z wyniku.
- **`DISTINCT`**, bo kraj może spełniać warunek dla kilku towarów (Białoruś: dwa).
- **NULL w `produkuje.ile`:** `COALESCE` traktuje go jak 0. To zgodne z duchem treści („brak danych = 0”).

**Wersja z porównaniem w `HAVING` (jak w rozwiązaniu wzorcowym):**
```sql
SELECT DISTINCT s.kto
FROM sprzedaje s
LEFT JOIN produkuje p ON p.kto = s.kto AND p.co = s.co
GROUP BY s.kto, s.co, p.ile
HAVING SUM(s.ile) > COALESCE(p.ile, 0);
```
Tu złączenie jest przed grupowaniem, ale to bezpieczne: dla `(kto, co)` jest najwyżej jeden wiersz `produkuje`, więc suma sprzedaży się nie mnoży. `p.ile` musi być w `GROUP BY`, żeby można go było użyć w `HAVING`. Wynik ten sam: **Bialorus**.

---

## Zadanie 5. Najwięksi importerzy każdego towaru (z remisami)

**Pomysł:** import kraju to suma `sprzedaje.ile` po `(komu, co)`. W obrębie towaru wybieramy wiersze z największą sumą. `RANK() = 1` zostawia **wszystkich** ex aequo.

```sql
SELECT co, kraj, import
FROM (
    SELECT komu AS kraj, co, SUM(ile) AS import,
           RANK() OVER (PARTITION BY co ORDER BY SUM(ile) DESC) AS r
    FROM sprzedaje
    GROUP BY komu, co
)
WHERE r = 1
ORDER BY co, kraj;
```

**Wynik:**

| CO | KRAJ | IMPORT |
|---|---|---:|
| jablka | Rosja | 51 |
| wegiel | Chiny | 300 |
| wieprzowina | Bialorus | 50 |
| wieprzowina | Polska | 50 |

Import wszystkich par:

| CO | KRAJ | IMPORT |
|---|---|---:|
| jablka | Rosja | 51 |
| jablka | Bialorus | 50 |
| wegiel | Chiny | 300 |
| wegiel | Polska | 100 |
| wegiel | Slowacja | 35 |
| wegiel | Moldawia | 20 |
| wieprzowina | Bialorus | 50 |
| wieprzowina | Polska | 50 |
| wieprzowina | Rosja | 45 |

**Wyjaśnienie i wnioski:**
- **Remis jest w danych:** wieprzowinę Białoruś i Polska importują po 50. Dlatego `RANK` (albo `DENSE_RANK`), a **nie `ROW_NUMBER`**, który wybrałby tylko jeden kraj (dowolny).
- **Funkcja okienkowa po agregacie:** `RANK() OVER (… ORDER BY SUM(ile) DESC)` jest liczona **po** `GROUP BY`, więc w `OVER` można użyć `SUM(ile)`. Filtr `r = 1` musi być w zapytaniu zewnętrznym, bo funkcji okienkowych nie wolno używać w `WHERE` (`ORA-30483`).
- **Sumowanie jest konieczne.** Polska kupuje węgiel od Rosji (70) i Ukrainy (30). Bez `SUM` najlepszym „importerem” byłby nadal Chiny (300), ale przy innych danych wiele drobnych zakupów może przebić jeden duży.
- **Przypadek brzegowy:** jeśli dla jakiegoś towaru są tylko wiersze z `ile = 0`, maksimum to 0 i wszyscy „importerzy zera” zostaną wypisani. Żeby tego uniknąć, wystarczy `WHERE ile > 0` przed `GROUP BY`.

**Wersja bez funkcji okienkowych** (jak w rozwiązaniu wzorcowym): podzapytanie skorelowane z `MAX`.
```sql
WITH import AS (
    SELECT komu AS kraj, co, SUM(ile) AS ile
    FROM sprzedaje
    GROUP BY komu, co
)
SELECT i.co, i.kraj
FROM import i
WHERE i.ile = (SELECT MAX(j.ile) FROM import j WHERE j.co = i.co)
ORDER BY i.co, i.kraj;
```
Wynik ten sam (4 wiersze). Porównanie z `MAX` przepuszcza remisy samo z siebie.

---

## Zadanie 6. Następny eksporter na liście

> Dla każdego eksportera A i eksportowanego przez niego towaru T wypisz kraj B, który jest następny na liście głównych eksporterów towaru T. Jeśli takiego nie ma, wypisz null (puste pole). Jeśli jest kilku ex aequo, wypisz wszystkich.

**Interpretacja:** lista eksporterów towaru T jest posortowana malejąco po łącznym eksporcie. „Następny po A” to kraj(e) o **największym eksporcie mniejszym niż eksport A**. Kraje z takim samym eksportem jak A są na tym samym miejscu listy, więc nie są „następne”.

**Pomysł:** numerujemy eksporterów w towarze przez `DENSE_RANK` (remisy dostają ten sam numer, a numery idą bez dziur). Następni to ci z numerem o 1 większym. `LEFT JOIN` daje NULL dla ostatniego.

```sql
WITH eksport AS (
    SELECT kto, co, SUM(ile) AS ile
    FROM sprzedaje
    GROUP BY kto, co
),
lista AS (
    SELECT kto, co, ile,
           DENSE_RANK() OVER (PARTITION BY co ORDER BY ile DESC) AS poz
    FROM eksport
)
SELECT a.co, a.kto AS a, a.ile AS ile_a, b.kto AS b, b.ile AS ile_b
FROM lista a
LEFT JOIN lista b ON b.co = a.co AND b.poz = a.poz + 1
ORDER BY a.co, a.ile DESC, a.kto, b.kto;
```

**Wynik:**

| CO | A | ILE_A | B | ILE_B |
|---|---|---:|---|---:|
| jablka | Bialorus | 51 | Polska | 50 |
| jablka | Polska | 50 | *(NULL)* | |
| wegiel | Rosja | 370 | Ukraina | 30 |
| wegiel | Ukraina | 30 | Czechy | 20 |
| wegiel | Ukraina | 30 | Rumunia | 20 |
| wegiel | Czechy | 20 | Polska | 15 |
| wegiel | Rumunia | 20 | Polska | 15 |
| wegiel | Polska | 15 | *(NULL)* | |
| wieprzowina | Bialorus | 95 | Polska | 50 |
| wieprzowina | Polska | 50 | *(NULL)* | |

10 wierszy: 9 par (eksporter, towar) plus jeden dodatkowy, bo po Ukrainie są **dwaj** ex aequo (Czechy i Rumunia po 20).

**Wyjaśnienie i wnioski:**
- **`DENSE_RANK`, a nie `RANK`.** `RANK` zostawia dziury po remisach. Test: po dopisaniu `('Slowacja','Chiny','wegiel',30)` (remis Słowacji z Ukrainą na 30) `RANK` daje Rosja 1, Słowacja i Ukraina 2, Czechy i Rumunia **4**. Warunek `poz + 1` nie znajduje wtedy nikogo po Ukrainie (3 nie istnieje) ani po Czechach i Rumunii (5 nie istnieje): wynik to same NULL-e poza Rosją. `DENSE_RANK` daje 1, 2, 2, 3, 3, 4 i wszystko działa.
- **`LEAD` to typowy błąd.** `LEAD(kto) OVER (PARTITION BY co ORDER BY ile DESC, kto)` zwraca **jeden** następny wiersz, a nie następne miejsce na liście:
  - dla Ukrainy daje tylko Czechy (bez Rumunii),
  - dla Czech daje **Rumunię**, czyli kraj z tym samym eksportem (20), a nie Polskę.
  Działa tylko, gdy nie ma remisów.
- **Eksport trzeba zsumować** po odbiorcach (Rosja 300 + 70 = 370, Białoruś wieprzowina 50 + 45 = 95).
- **Jeśli A ma remis z C,** to po A i po C następni są ci sami. W teście z Słowacją: Słowacja → Czechy, Rumunia oraz Ukraina → Czechy, Rumunia.
- **Interpretacja alternatywna:** można by uznać, że przy remisie A z C to C jest „następne” po A. Treść mówi jednak o **liście głównych eksporterów**, czyli o pozycjach w rankingu, a „ex aequo” dotyczy kandydatów na B. Rozwiązanie wzorcowe przyjmuje tę samą interpretację co tutaj.

**Wersja z `MAX` (bez funkcji okienkowych):** B ma eksport równy największemu eksportowi mniejszemu od eksportu A.
```sql
WITH eksport AS (
    SELECT kto, co, SUM(ile) AS ile
    FROM sprzedaje
    GROUP BY kto, co
)
SELECT a.co, a.kto AS a, b.kto AS b
FROM eksport a
LEFT JOIN eksport b
       ON b.co = a.co
      AND b.ile = (SELECT MAX(g.ile) FROM eksport g
                   WHERE g.co = a.co AND g.ile < a.ile)
ORDER BY a.co, a.ile DESC, a.kto, b.kto;
```
Dla ostatniego eksportera podzapytanie zwraca NULL, porównanie `b.ile = NULL` daje UNKNOWN, więc `LEFT JOIN` zostawia A z pustym B. Wynik ten sam (10 wierszy).

**Rozwiązanie wzorcowe** robi to samo przez `NOT EXISTS` („B ma mniej niż A i nie ma nikogo pomiędzy”):
```sql
... FROM eksport e LEFT JOIN eksport f
      ON e.co = f.co AND e.ile > f.ile AND e.kto <> f.kto
     AND NOT EXISTS (SELECT * FROM eksport g
                     WHERE e.co = g.co AND e.ile > g.ile AND g.ile > f.ile)
```
Daje ten sam wynik. Warunek `e.kto <> f.kto` jest zbędny, bo wynika z `e.ile > f.ile`. To ten sam wzorzec „nic pomiędzy” co poprzednik/następnik w lekcji o grupowaniu i oknach. Wynik wzorcowy ma dwie kolumny o nazwie `KTO`, co Oracle dopuszcza, ale lepiej nadać aliasy.

---

## Zadanie 7. Kraje według konsumpcji węgla

> Posortuj kraje malejąco wg konsumpcji węgla, przy czym za konsumpcję danego towaru w danym kraju uznajemy sumę produkcji i importu pomniejszoną o eksport.

**Pomysł:** każdy kraj dostaje wkłady z trzech źródeł: produkcja (`+`), import (`+`, jako `komu`) i eksport (`−`, jako `kto`). Łączymy je przez `UNION ALL` ze znakiem i grupujemy po kraju. Zbiór krajów bierzemy ze **wszystkich** kolumn z nazwami krajów, żeby kraje bez węgla też miały wiersz (z konsumpcją 0).

```sql
WITH kraje AS (
    SELECT kto AS kraj FROM produkuje
    UNION SELECT kto  FROM sprzedaje
    UNION SELECT komu FROM sprzedaje
),
ruch AS (
    SELECT kto  AS kraj,  ile FROM produkuje WHERE co = 'wegiel'
    UNION ALL
    SELECT komu,  ile FROM sprzedaje WHERE co = 'wegiel'
    UNION ALL
    SELECT kto,  -ile FROM sprzedaje WHERE co = 'wegiel'
)
SELECT k.kraj, COALESCE(SUM(r.ile), 0) AS konsumpcja
FROM kraje k
LEFT JOIN ruch r ON r.kraj = k.kraj
GROUP BY k.kraj
ORDER BY konsumpcja DESC, k.kraj;
```

**Wynik:**

| KRAJ | PRODUKCJA | IMPORT | EKSPORT | KONSUMPCJA |
|---|---:|---:|---:|---:|
| Chiny | 0 | 300 | 0 | **300** |
| Rosja | 600 | 0 | 370 | **230** |
| Polska | 100 | 100 | 15 | **185** |
| Ukraina | 200 | 0 | 30 | **170** |
| Slowacja | 0 | 35 | 0 | **35** |
| Czechy | 50 | 0 | 20 | **30** |
| Rumunia | 50 | 0 | 20 | **30** |
| Moldawia | 0 | 20 | 0 | **20** |
| Bialorus | 0 | 0 | 0 | **0** |

(Kolumny pośrednie dodane dla wyjaśnienia.)

**Kontrola poprawności:** suma konsumpcji to **1000**, czyli łączna produkcja węgla (600 + 200 + 100 + 50 + 50). Handel tylko przenosi węgiel między krajami, więc import i eksport się znoszą.

**Wyjaśnienie i wnioski:**
- **`UNION ALL`, a nie `UNION`.** Polska ma dwa wiersze importu: `(Polska, 70)` i `(Polska, 30)`. Gdyby oba importy były równe (np. po 50), `UNION` scaliłby je w jeden wiersz i zaniżył import o połowę. To ten sam wzorzec „jedna kolumna w dwóch rolach, `UNION ALL` ze znakiem” co bilans portów w kolokwium „Rejsy”.
- **Typowy błąd: dwa złączenia `sprzedaje` naraz** (raz jako import, raz jako eksport). Dla kraju z kilkoma importami i kilkoma eksportami wiersze się mnożą i sumy są zawyżone.
- **Które kraje wypisać?** Treść mówi „posortuj kraje”, więc wypisuję wszystkie znane kraje, także Białoruś (konsumpcja 0). Jeśli przyjąć, że chodzi tylko o kraje mające cokolwiek wspólnego z węglem, wystarczy zwykły `JOIN` zamiast `LEFT JOIN` (wynik bez Białorusi, 8 wierszy).
- **Remis Czechy–Rumunia (30)** rozstrzyga `k.kraj` w `ORDER BY`.
- `ruch` nie ma wierszy dla Białorusi, więc `SUM` daje NULL. Stąd `COALESCE`.

**Wersja z podzapytaniami skalarnymi** (czytelna, bez ryzyka powielenia):
```sql
WITH kraje AS (
    SELECT kto AS kraj FROM produkuje
    UNION SELECT kto  FROM sprzedaje
    UNION SELECT komu FROM sprzedaje
)
SELECT kraj, konsumpcja
FROM (
    SELECT k.kraj,
           (SELECT COALESCE(SUM(ile), 0) FROM produkuje WHERE co = 'wegiel' AND kto  = k.kraj)
         + (SELECT COALESCE(SUM(ile), 0) FROM sprzedaje WHERE co = 'wegiel' AND komu = k.kraj)
         - (SELECT COALESCE(SUM(ile), 0) FROM sprzedaje WHERE co = 'wegiel' AND kto  = k.kraj) AS konsumpcja
    FROM kraje k
)
ORDER BY konsumpcja DESC, kraj;
```

**Uwagi do rozwiązań wzorcowych** (są dwa):
- **Wersja 1** (`FULL JOIN` eksporterów, importerów i producentów) daje poprawne liczby, ale tylko dla 8 krajów związanych z węglem (bez Białorusi). Złączenie `FULL JOIN … ON eksporter = producent OR importer = producent` działa w Oracle, ale **nie w PostgreSQL** (`FULL JOIN is only supported with merge-joinable or hash-joinable join conditions`). Przy sprawdzaniu zastąpiłem warunek równoważnym `COALESCE(eksporter, importer) = producent` i wynik zgadza się z tabelą wyżej. Ta wersja jest też trudna do sprawdzenia: łatwo pomylić się w `NVL`-ach i warunkach `FULL JOIN`.
- **Wersja 2** (podzapytania skalarne) liczy dobre składniki, ale **sortuje rosnąco** (`ORDER BY produkcja - eksport + import` bez `DESC`), wbrew treści („malejąco”). Na tych danych Białoruś (0) jest na początku, a Chiny (300) na końcu. Nie wypisuje też samej konsumpcji, tylko jej składniki. Dodatkowo `ORDER BY` używa wyrażenia z aliasów kolumn: Oracle na to pozwala, ale np. PostgreSQL nie (trzeba owinąć zapytanie w podzapytanie, jak wyżej).

---

## Najważniejsze wnioski z kolokwium

1. **„Brak wiersza = 0” to `LEFT JOIN` + `COALESCE`.** Zwykły `JOIN` po cichu gubi Białoruś z wieprzowiną (zadanie 4) i kraje bez węgla (zadanie 7).
2. **Warunek na prawą tabelę `LEFT JOIN`-a stawiaj w `ON`.** Ten sam warunek w `WHERE` zamienia złączenie zewnętrzne w wewnętrzne (zadanie 3).
3. **Złączaj po wszystkich kolumnach, które łączą fakty:** kraj **i towar**. Bez `co` Polska dostaje eksport węgla 115 zamiast 15 (zadanie 3), a Rosja „kupuje to, co produkuje” (zadanie 1).
4. **Wiersz z zerem to też brak.** `ile > 0` w zadaniach 1 i 2, bo inaczej przepływ 0 sztuk tworzy fałszywe pary.
5. **Najpierw sumuj na właściwym poziomie (`kto, co`), potem porównuj.** Pojedyncza sprzedaż może być mała, a suma duża (zadania 4, 5, 6).
6. **Liczenie obiektów, a nie wierszy złączenia:** `COUNT(DISTINCT …)` albo `EXISTS` (zadanie 1: 2 kraje, a nie 4 wiersze).
7. **Pary nieuporządkowane: `a < b`** (albo `LEAST`/`GREATEST`), a nie `a <> b` (zadanie 2).
8. **Maksimum z remisami: `RANK() = 1` albo `= (SELECT MAX …)`.** `ROW_NUMBER` gubi ex aequo (zadanie 5).
9. **„Następne miejsce na liście” z remisami to `DENSE_RANK` i `poz + 1`** albo `MAX(…) WHERE … < …`. `LEAD` i `RANK` dają złe wyniki przy remisach (zadanie 6).
10. **Kolumna w dwóch rolach (kupujący / sprzedający) to `UNION ALL` ze znakiem**, a nie dwa złączenia naraz. Kontrola: suma konsumpcji = suma produkcji (zadanie 7).
11. **Zbiór „wszystkich krajów” trzeba zbudować samemu** (`UNION` kolumn `kto`, `komu`), bo nie ma tabeli krajów.
12. **Rozwiązania wzorcowe też mogą mieć błędy:** w zadaniu 7 jedna wersja sortuje rosnąco zamiast malejąco. Zawsze sprawdzaj wynik z treścią.
