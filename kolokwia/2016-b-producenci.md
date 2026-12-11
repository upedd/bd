---
title: "2016/17 B: Producenci"
parent: Kolokwia
nav_order: 8
---

# SQL (Oracle): kolokwium „Producenci” (2016/17), rozwiązania i wnioski

Rozwiązania 7 zadań z kolokwium (wersja B) o zakładach, które produkują i konsumują towary. Każde zapytanie zostało wykonane na danych z pliku `producenci.sql`, a podane wyniki pochodzą z tego wykonania. Przy każdym zadaniu jest też komentarz do rozwiązania wzorcowego prowadzącego.

Kolokwium sprawdza głównie materiał z lekcji o złączeniach, podzapytaniach i grupowaniu:

| Zadanie | Główna technika |
|---|---|
| 1 | `COUNT(DISTINCT …)`, złączenie lub `EXISTS` |
| 2 | antyzłączenie: `NOT EXISTS` / `LEFT JOIN … IS NULL` / `MINUS` |
| 3 | `UNION ALL` + `GROUP BY` albo `FULL JOIN` dwóch agregatów, `ORDER BY … DESC` |
| 4 | podzapytania skorelowane z `SUM`, ostra nierówność |
| 5 | równość zbiorów: podwójne `NOT EXISTS` / `MINUS` w obie strony |
| 6 | relacja „surowiec → produkt” w CTE + self-join (cykl długości 2) |
| 7 | iloraz jako miara, „nieskończoność” przy braku konsumpcji, kwantyfikator „dla każdego” |

---

## 0. Dane i ich pułapki

### Schemat

- `produkuje(kto, co, ile)`: klucz główny `(kto, co)`,
- `konsumuje(kto, co, ile)`: klucz główny `(kto, co)`.

Czego **nie ma**:
- **nie ma tabeli zakładów.** Zakład istnieje tylko przez wiersze w `produkuje` lub `konsumuje`. Zakład, który tylko konsumuje (armia), nie występuje w `produkuje` i odwrotnie (sad, wiatrak),
- **nie ma tabeli towarów** ani klucza obcego między tabelami. Towar może być konsumowany, choć nikt go nie produkuje,
- **`ile` może być NULL** (nie ma `NOT NULL`) i może być **0**.

> `set lin 160` na początku skryptu to polecenie **SQL*Plus** (szerokość wydruku), a nie SQL.

### Zakłady: co konsumują i co produkują

| Zakład | Konsumuje | Σ kons. | Produkuje | Σ prod. |
|---|---|---:|---|---:|
| sad | – | 0 | jablka 160, gruszki 20 | 180 |
| tlocznia | jablka 200, rzepak 30 | 230 | olej 10, sok 100, kompost 120 | 230 |
| farma | kompost 100 | 100 | rzepak 300 | 300 |
| farma hydroponiczna | kompost 100, prad 100 | 200 | rzepak 300 | 300 |
| olejarnia | rzepak 300 | 300 | olej 100, kompost 200 | 300 |
| kopalnia | prad 1000, sok 100 | 1100 | wegiel 2000 | 2000 |
| elektrownia | wegiel 2000 | 2000 | prad 1500 | 1500 |
| wiatrak | – | 0 | prad 90 | 90 |
| sorbeciarnia | sok 100, prad 10 | 110 | sorbet 100 | 100 |
| armia | sok 50, prad 100 | 150 | – | 0 |

### Towary: zapotrzebowanie i produkcja

| Towar | Zapotrzebowanie | Produkcja |
|---|---:|---:|
| gruszki | 0 | 20 |
| jablka | **200** | **160** |
| kompost | 200 | 320 |
| olej | 0 | 110 |
| prad | 1210 | 1590 |
| rzepak | 330 | 600 |
| sok | **250** | **100** |
| sorbet | 0 | 100 |
| wegiel | **2000** | **2000** |

### Na co uważać

- **Zakłady „jednostronne”.** Sad i wiatrak nic nie konsumują, armia nic nie produkuje. Każde zwykłe złączenie `produkuje JOIN konsumuje ON kto` gubi te trzy zakłady (zadanie 3).
- **Pusty zbiór surowców.** Sad i wiatrak mają ten sam (pusty) zbiór surowców. Od interpretacji zależy, czy to „korzystanie z tych samych surowców” (zadanie 5).
- **Remis 2000 = 2000 dla węgla.** Produkcja węgla jest równa zapotrzebowaniu, więc „mniejsza niż” musi być ostre `<` (zadanie 4).
- **Dzielenie przez brak konsumpcji.** Zakład bez konsumpcji ma efektywność „nieskończoną” (`x / NULL` daje NULL), a zakład z konsumpcją równą 0 powoduje błąd dzielenia przez zero (zadanie 7).
- **Prąd to towar** (treść zadania mówi to wprost). Wiatrak jest więc producentem, a armia konsumentem prądu.

---

## Zadanie 1. Ilu jest producentów oleju rzepakowego?

**Pomysł:** „olej rzepakowy” to olej wytwarzany w zakładzie, który konsumuje rzepak. Liczymy zakłady, które produkują `olej` **i** konsumują `rzepak`.

```sql
SELECT COUNT(DISTINCT p.kto) AS ilu
FROM produkuje p
WHERE p.co = 'olej'
  AND EXISTS (SELECT 1 FROM konsumuje k
              WHERE k.kto = p.kto AND k.co = 'rzepak');
```

**Wynik:**

| ILU |
|---:|
| 2 |

Są to **tlocznia** (rzepak 30 → olej 10) i **olejarnia** (rzepak 300 → olej 100).

**Wyjaśnienie i wnioski:**
- Rozwiązanie wzorcowe robi to samo przez złączenie `produkuje JOIN konsumuje ON kto` z warunkiem `produkuje.co = 'olej' AND konsumuje.co = 'rzepak'`. Przy złączeniu **`DISTINCT` w `COUNT` jest ważne**: gdyby zakład konsumował kilka towarów spełniających warunek, byłby policzony kilka razy. Przy `EXISTS` zakład i tak pojawia się raz na produkt, ale `DISTINCT` nic nie kosztuje.
- **Interpretacja.** Gdyby „olej rzepakowy” rozumieć po prostu jako `co = 'olej'`, wynik byłby ten sam (**2**), bo obaj producenci oleju konsumują rzepak. Zapytanie z `EXISTS` jest jednak bliższe treści i działa dla dowolnych danych (np. dla tłoczni oleju słonecznikowego).
- Na kolokwium warto dopisać komentarz z przyjętą interpretacją.

---

## Zadanie 2. Producenci, którzy nic nie konsumują

**Pomysł:** antyzłączenie. Bierzemy zakłady z `produkuje`, dla których **nie istnieje** żaden wiersz w `konsumuje`.

```sql
SELECT DISTINCT p.kto
FROM produkuje p
WHERE NOT EXISTS (SELECT 1 FROM konsumuje k WHERE k.kto = p.kto);
```

**Wynik:**

| KTO |
|---|
| sad |
| wiatrak |

**Wersje alternatywne** (ten sam wynik):
```sql
-- operacja na zbiorach (MINUS sam usuwa duplikaty)
SELECT kto FROM produkuje
MINUS
SELECT kto FROM konsumuje;

-- LEFT JOIN + IS NULL
SELECT DISTINCT p.kto
FROM produkuje p LEFT JOIN konsumuje k ON k.kto = p.kto
WHERE k.kto IS NULL;
```

**Wyjaśnienie i wnioski:**
- **`DISTINCT` jest potrzebny** w wersjach z `NOT EXISTS` i `LEFT JOIN`, bo sad produkuje dwa towary i bez niego pojawiłby się dwa razy. `MINUS` (w Postgresie `EXCEPT`) usuwa duplikaty sam.
- W `LEFT JOIN` warunek `k.kto IS NULL` musi być w **`WHERE`**, a nie w `ON`. W `ON` nie odfiltrowałby niczego (ten sam wzorzec co w lekcji o złączeniach: „`ON` czy `WHERE`?”).
- **`NOT IN` też zadziała:** `WHERE kto NOT IN (SELECT kto FROM konsumuje)`. Jest bezpieczne tylko dlatego, że `konsumuje.kto` jest częścią klucza głównego, więc nie ma w nim NULL-i. Przy kolumnie bez `NOT NULL` jeden NULL sprawiłby, że wynik byłby pusty.
- Rozwiązanie wzorcowe jest poprawne (obie wersje).

---

## Zadanie 3. Zakłady posortowane malejąco wg odpadów

Odpady = **łączna konsumpcja − łączna produkcja**.

**Pomysł:** każdy wiersz `konsumuje` wnosi `+ile`, a każdy wiersz `produkuje` wnosi `−ile`. Łączymy obie tabele przez `UNION ALL` i grupujemy po zakładzie. Dzięki temu w wyniku są **wszystkie** zakłady, także jednostronne.

```sql
SELECT kto, SUM(ile) AS odpady
FROM (
    SELECT kto,  ile FROM konsumuje
    UNION ALL
    SELECT kto, -ile FROM produkuje
)
GROUP BY kto
ORDER BY odpady DESC;
```

**Wynik:**

| KTO | KONSUMPCJA | PRODUKCJA | ODPADY |
|---|---:|---:|---:|
| elektrownia | 2000 | 1500 | **500** |
| armia | 150 | 0 | **150** |
| sorbeciarnia | 110 | 100 | **10** |
| olejarnia | 300 | 300 | **0** |
| tlocznia | 230 | 230 | **0** |
| wiatrak | 0 | 90 | **−90** |
| farma hydroponiczna | 200 | 300 | **−100** |
| sad | 0 | 180 | **−180** |
| farma | 100 | 300 | **−200** |
| kopalnia | 1100 | 2000 | **−900** |

(Kolumny pośrednie dodane dla wyjaśnienia; 10 wierszy, czyli wszystkie zakłady.)

**Wersja z `FULL JOIN` dwóch agregatów** (podejście prowadzącego, z poprawionym kierunkiem sortowania):
```sql
SELECT NVL(k.kto, p.kto) AS kto,
       NVL(k.ile, 0) - NVL(p.ile, 0) AS odpady
FROM      (SELECT kto, SUM(ile) ile FROM konsumuje GROUP BY kto) k
FULL JOIN (SELECT kto, SUM(ile) ile FROM produkuje GROUP BY kto) p
       ON p.kto = k.kto
ORDER BY odpady DESC;
```

**Wyjaśnienie i wnioski:**
- **Uwaga do rozwiązania wzorcowego:** kończy się `ORDER BY NVL(kons.ile,0) - NVL(prod.ile,0)` **bez `DESC`**, więc sortuje **rosnąco** (kopalnia −900 na początku, elektrownia 500 na końcu). Treść wymaga sortowania malejącego. Poza tym zapytanie jest poprawne. `NVL(SUM(...), 0)` wewnątrz podzapytań jest zbędne, bo grupa zawsze ma co najmniej jeden wiersz (chyba że wszystkie `ile` są NULL).
- **Najpierw agregujemy, potem łączymy.** Typowy błąd to złączenie surowych tabel:
  ```sql
  -- ŹLE: iloczyn wierszy w obrębie zakładu + zgubione zakłady jednostronne
  SELECT k.kto, SUM(k.ile) - SUM(p.ile)
  FROM konsumuje k JOIN produkuje p ON p.kto = k.kto
  GROUP BY k.kto;
  ```
  Daje tylko **7** zakładów (brak sadu, wiatraka i armii), a do tego złe liczby: tlocznia ma 2 wiersze konsumpcji i 3 produkcji, więc każda konsumpcja liczy się 3 razy, a każda produkcja 2 razy. Wychodzi 690 − 460 = **230** zamiast 0. Kopalnia dostaje −2900 zamiast −900.
- **`FULL JOIN` jest konieczny** w wersji z dwoma agregatami. `LEFT JOIN` od konsumpcji zgubi sad i wiatrak, a od produkcji zgubi armię. Do tego trzeba `NVL(…, 0)` po obu stronach, bo `150 − NULL` to NULL.
- **`UNION ALL`, a nie `UNION`.** Przy `UNION` dwa identyczne wiersze, np. `(kopalnia, 100)` gdyby kopalnia konsumowała dwa towary po 100, zlałyby się w jeden.
- **Remis:** olejarnia i tlocznia mają po 0. Treść nie mówi, jak rozstrzygać remisy, więc kolejność między nimi jest dowolna (można dopisać `, kto`).
- **Kontrola:** suma odpadów wszystkich zakładów to 4190 − 5000 = **−810**, czyli tyle, ile wynosi nadwyżka produkcji nad zapotrzebowaniem w tabeli towarów (5000 − 4190). Liczby się zgadzają.

---

## Zadanie 4. Zakłady korzystające z surowca, którego brakuje

„Brakuje” = łączna produkcja towaru < łączne zapotrzebowanie na niego.

**Pomysł:** dla każdego wiersza `konsumuje` porównujemy dwie sumy po tym samym towarze, policzone podzapytaniami skorelowanymi.

```sql
SELECT DISTINCT k.kto
FROM konsumuje k
WHERE (SELECT NVL(SUM(p.ile), 0) FROM produkuje p  WHERE p.co  = k.co)
    < (SELECT SUM(k2.ile)        FROM konsumuje k2 WHERE k2.co = k.co);
```

**Wynik:**

| KTO |
|---|
| armia |
| kopalnia |
| sorbeciarnia |
| tlocznia |

Brakuje dwóch towarów: **soku** (250 > 100), który biorą armia, kopalnia i sorbeciarnia, oraz **jabłek** (200 > 160), które bierze tlocznia.

**Wersja alternatywna:** najpierw lista „deficytowych” towarów (`GROUP BY` + `HAVING`), potem zakłady.
```sql
WITH deficyt AS (
    SELECT k.co
    FROM konsumuje k
    GROUP BY k.co
    HAVING SUM(k.ile) > (SELECT NVL(SUM(p.ile), 0) FROM produkuje p WHERE p.co = k.co)
)
SELECT DISTINCT kto
FROM konsumuje
WHERE co IN (SELECT co FROM deficyt);
```

**Wyjaśnienie i wnioski:**
- **`NVL(SUM(...), 0)` po stronie produkcji jest kluczowe.** Gdy towaru nikt nie produkuje, `SUM` z pustego zbioru to **NULL**, a `NULL < 30` daje UNKNOWN. Zakład konsumujący taki towar (największy możliwy deficyt!) by zniknął. Tu każdy konsumowany towar ktoś produkuje, więc na tych danych błąd byłby niewidoczny. To samo psuje wersja ze złączeniem `konsumuje JOIN (SELECT co, SUM(ile) … FROM produkuje GROUP BY co)`: towar bez produkcji nie ma pary.
- **Ostra nierówność.** Węgiel ma produkcję **równą** zapotrzebowaniu (2000 = 2000). Przy `<=` do wyniku dołączyłaby **elektrownia**, a to błąd.
- **`DISTINCT`**: kopalnia konsumuje sok i prąd, a gdyby brakowało obu, pojawiłaby się dwa razy.
- „Wykorzystujące” = konsumujące, więc zaczynamy od `konsumuje`.
- Rozwiązanie wzorcowe jest takie samo i poprawne (ma `NVL` także po stronie konsumpcji, co nie szkodzi).

---

## Zadanie 5. Pary zakładów o tych samych surowcach, z których każdy coś produkuje

**Pomysł:** „te same surowce” to **równość zbiorów** konsumowanych towarów. Zbiory są równe, gdy żaden surowiec pierwszego zakładu nie jest „brakujący” u drugiego i odwrotnie. To podwójne `NOT EXISTS` w obie strony (dzielenie relacyjne). Pary budujemy tylko z zakładów występujących w `produkuje`, z warunkiem `a < b`.

```sql
WITH zaklady AS (SELECT DISTINCT kto FROM produkuje)
SELECT a.kto AS pierwszy, b.kto AS drugi
FROM zaklady a JOIN zaklady b ON a.kto < b.kto
WHERE NOT EXISTS (SELECT 1 FROM konsumuje x            -- surowiec a, którego nie ma b
                  WHERE x.kto = a.kto
                    AND NOT EXISTS (SELECT 1 FROM konsumuje y
                                    WHERE y.kto = b.kto AND y.co = x.co))
  AND NOT EXISTS (SELECT 1 FROM konsumuje x            -- surowiec b, którego nie ma a
                  WHERE x.kto = b.kto
                    AND NOT EXISTS (SELECT 1 FROM konsumuje y
                                    WHERE y.kto = a.kto AND y.co = x.co));
```

**Wynik:**

| PIERWSZY | DRUGI |
|---|---|
| sad | wiatrak |
| kopalnia | sorbeciarnia |

Zbiory surowców producentów:

| Zakład | Surowce |
|---|---|
| kopalnia, sorbeciarnia | **prad, sok** |
| sad, wiatrak | **(brak)** |
| tlocznia | jablka, rzepak |
| farma | kompost |
| farma hydroponiczna | kompost, prad |
| olejarnia | rzepak |
| elektrownia | wegiel |

**Wersja z `MINUS`** (rozwiązanie wzorcowe, ten sam wynik): różnica symetryczna zbiorów ma być pusta.
```sql
SELECT pierwszy, drugi
FROM (SELECT DISTINCT kto pierwszy FROM produkuje)
JOIN (SELECT DISTINCT kto drugi    FROM produkuje) ON pierwszy < drugi
WHERE NOT EXISTS (
    ((SELECT co FROM konsumuje WHERE kto = pierwszy) MINUS
     (SELECT co FROM konsumuje WHERE kto = drugi))
    UNION ALL
    ((SELECT co FROM konsumuje WHERE kto = drugi) MINUS
     (SELECT co FROM konsumuje WHERE kto = pierwszy)));
```

**Wersja z liczeniem:** zbiory są równe, gdy mają tyle samo elementów i tyle samo elementów wspólnych. Działa, bo `(kto, co)` jest kluczem, więc nie ma powtórzeń.
```sql
WITH zaklady AS (SELECT DISTINCT kto FROM produkuje)
SELECT a.kto, b.kto
FROM zaklady a JOIN zaklady b ON a.kto < b.kto
WHERE (SELECT COUNT(*) FROM konsumuje WHERE kto = a.kto)
    = (SELECT COUNT(*) FROM konsumuje WHERE kto = b.kto)
  AND (SELECT COUNT(*) FROM konsumuje WHERE kto = a.kto)
    = (SELECT COUNT(*) FROM konsumuje x JOIN konsumuje y ON x.co = y.co
        WHERE x.kto = a.kto AND y.kto = b.kto);
```

**Wyjaśnienie i wnioski:**
- **Para (sad, wiatrak) to przypadek brzegowy.** Oba zakłady nic nie konsumują, więc ich zbiory surowców są równe (oba puste). Wszystkie trzy wersje, także wzorcowa, ją zwracają. Jeśli „korzystają z tych samych surowców” ma oznaczać, że w ogóle z jakichś korzystają, trzeba dopisać `AND EXISTS (SELECT 1 FROM konsumuje WHERE kto = a.kto)`. Wtedy wynik to tylko **(kopalnia, sorbeciarnia)**. Warto napisać w komentarzu, którą interpretację się wybrało.
- **Typowy błąd: „mają wspólny surowiec” zamiast „mają te same surowce”.**
  ```sql
  -- ŹLE: to są pary z co najmniej jednym wspólnym surowcem
  SELECT DISTINCT a.kto, b.kto
  FROM konsumuje a JOIN konsumuje b ON a.co = b.co AND a.kto < b.kto
  WHERE a.kto IN (SELECT kto FROM produkuje) AND b.kto IN (SELECT kto FROM produkuje);
  ```
  Daje **5** par, m.in. (farma, farma hydroponiczna), choć farma hydroponiczna bierze dodatkowo prąd. Gubi też (sad, wiatrak), bo te zakłady nie mają wierszy w `konsumuje`.
- **`a.kto < b.kto`** usuwa pary typu (x, x) i duplikaty (x, y)/(y, x). Przy `<>` każda para wyszłaby dwa razy.
- **„Każdy coś produkuje”** realizuje wyjście od `produkuje`. Armia (nic nie produkuje) nie może więc być w żadnej parze.
- **`UNION ALL` w wersji wzorcowej** wystarcza, bo sprawdzamy tylko, czy wynik jest pusty. Duplikaty nie mają znaczenia.

---

## Zadanie 6. Towary, które są surowcem dla swojego surowca

Towar `t` jest szukany, gdy istnieje towar `s` taki, że `t` jest surowcem dla `s` (w pewnym zakładzie), a `s` jest surowcem dla `t` (w pewnym, być może innym zakładzie).

**Pomysł:** budujemy relację **`wymaga(produkt, surowiec)`**: zakład, który produkuje `produkt` i konsumuje `surowiec`, tworzy taką parę. Szukamy cykli długości 2 przez self-join.

```sql
WITH wymaga AS (
    SELECT p.co AS produkt, k.co AS surowiec
    FROM produkuje p JOIN konsumuje k ON p.kto = k.kto
)
SELECT DISTINCT a.produkt AS towar
FROM wymaga a JOIN wymaga b
  ON a.surowiec = b.produkt     -- surowiec a jest produkowany z ...
 AND b.surowiec = a.produkt;    -- ... towaru a
```

**Wynik:**

| TOWAR |
|---|
| kompost |
| prad |
| rzepak |
| wegiel |

Znalezione cykle:

| Cykl | Zakład: t → s | Zakład: s → t |
|---|---|---|
| rzepak ↔ kompost | tlocznia, olejarnia (rzepak → kompost) | farma, farma hydroponiczna (kompost → rzepak) |
| wegiel ↔ prad | elektrownia (wegiel → prad) | kopalnia (prad → wegiel) |

**Wyjaśnienie i wnioski:**
- **„Surowiec dla produktu” to relacja między towarami**, wyprowadzona z zakładów. Jeden zakład konsumujący 2 towary i produkujący 3 daje 6 par. Tu `wymaga` ma 16 par.
- **`DISTINCT` jest potrzebny:** cykl rzepak ↔ kompost realizują 2 × 2 kombinacje zakładów, więc bez `DISTINCT` każdy towar wyszedłby 4 razy.
- **Każdy towar cyklu pojawia się sam**, bo para (a, b) i para (b, a) to dwa osobne wiersze self-joinu. Nie trzeba więc `UNION`.
- **Przypadek brzegowy:** zakład, który konsumuje i produkuje ten sam towar (np. hipotetyczna elektrownia, która sama zużywa część prądu), daje wiersz `(prad, prad)`. Złączy się sam ze sobą i prąd będzie w wyniku jako „surowiec swojego surowca” (siebie samego). Zgodne z literą treści.
- **Uwaga: to tylko cykle długości 2.** Treść mówi o „surowcu dla swojego surowca”, czyli o dwóch krokach. Pytanie „czy towar jest pośrednio surowcem samego siebie” wymagałoby rekurencji (lekcja 4) i dałoby **dodatkowo `sok`**: sok → wegiel (kopalnia) → prad (elektrownia) → rzepak (farma hydroponiczna) → sok (tlocznia). To cykl długości 4, którego zapytanie z zadania słusznie nie łapie.
  ```sql
  WITH wymaga AS (SELECT DISTINCT k.co AS surowiec, p.co AS produkt
                  FROM produkuje p JOIN konsumuje k ON p.kto = k.kto),
  dom (surowiec, produkt) AS (
      SELECT surowiec, produkt FROM wymaga
    UNION ALL
      SELECT d.surowiec, w.produkt
      FROM dom d JOIN wymaga w ON w.surowiec = d.produkt
  ) CYCLE surowiec, produkt SET cykl TO 'T' DEFAULT 'N'
  SELECT DISTINCT surowiec FROM dom WHERE surowiec = produkt;
  -- wynik: kompost, prad, rzepak, sok, wegiel
  ```
  Tu graf ma cykle, więc **klauzula `CYCLE` jest konieczna** (w Postgresie testowane jako `WITH RECURSIVE … UNION`, które samo odrzuca powtórzone pary).
- Rozwiązanie wzorcowe jest takie samo i poprawne.

---

## Zadanie 7. Zakłady mniej efektywne od kogoś w każdym swoim produkcie

Efektywność produkcji towaru `t` w zakładzie `z` = `ile` wyprodukowanego `t` / **łączna** konsumpcja zakładu `z`. Szukamy zakładów, dla których **każdy** produkt ktoś inny produkuje efektywniej.

**Pomysł:** kwantyfikator „dla każdego” zapisujemy jako „nie istnieje produkt, w którym nikt nas nie bije”: podwójne `NOT EXISTS`. Żeby uniknąć dzielenia (i dzielenia przez zero), porównujemy ilorazy **na krzyż**: `y.ile / y.suma > x.ile / x.suma` ⇔ `y.ile * x.suma > x.ile * y.suma` (sumy są nieujemne). Zakład bez konsumpcji ma `suma = 0`, co działa jak **nieskończona** efektywność.

```sql
WITH kons AS (
    SELECT kto, SUM(ile) AS suma FROM konsumuje GROUP BY kto
),
ef AS (
    SELECT p.kto, p.co, p.ile, NVL(k.suma, 0) AS suma
    FROM produkuje p LEFT JOIN kons k ON k.kto = p.kto
)
SELECT DISTINCT a.kto
FROM ef a
WHERE NOT EXISTS (                          -- nie ma produktu x zakładu a ...
        SELECT 1 FROM ef x
        WHERE x.kto = a.kto
          AND NOT EXISTS (                  -- ... w którym nikt nie jest lepszy
                SELECT 1 FROM ef y
                WHERE y.co = x.co AND y.kto <> x.kto
                  AND y.ile * x.suma > x.ile * y.suma));
```

**Wynik:**

| KTO |
|---|
| elektrownia |
| farma hydroponiczna |

**Efektywności wg towarów:**

| Towar | Zakład | Produkcja | Konsumpcja | Efektywność |
|---|---|---:|---:|---:|
| gruszki | sad | 20 | 0 | ∞ |
| jablka | sad | 160 | 0 | ∞ |
| kompost | olejarnia | 200 | 300 | 0,667 |
| kompost | tlocznia | 120 | 230 | 0,522 |
| olej | olejarnia | 100 | 300 | 0,333 |
| olej | tlocznia | 10 | 230 | 0,043 |
| prad | wiatrak | 90 | 0 | **∞** |
| prad | elektrownia | 1500 | 2000 | 0,750 |
| rzepak | farma | 300 | 100 | **3,000** |
| rzepak | farma hydroponiczna | 300 | 200 | 1,500 |
| sok | tlocznia | 100 | 230 | 0,435 |
| sorbet | sorbeciarnia | 100 | 110 | 0,909 |
| wegiel | kopalnia | 2000 | 1100 | 1,818 |

- **elektrownia** ma jeden produkt (prąd) i przegrywa z **wiatrakiem**, który nic nie konsumuje (∞). ✔
- **farma hydroponiczna** ma jeden produkt (rzepak) i przegrywa z **farmą** (3,0 > 1,5). ✔
- **tlocznia** przegrywa w oleju i kompoście z olejarnią, ale jest **jedynym producentem soku**, więc nie jest gorsza w każdym produkcie. ✘
- **olejarnia** wygrywa w obu swoich produktach. ✘
- sad, wiatrak (∞), kopalnia, sorbeciarnia (jedyni producenci) ✘.

**Wersja wzorcowa (z dzieleniem):**
```sql
WITH efektywnosc AS (
    SELECT kto, co,
           ile / (SELECT SUM(ile) FROM konsumuje WHERE konsumuje.kto = produkuje.kto) AS ile
    FROM produkuje
)
SELECT DISTINCT kto
FROM produkuje
WHERE kto NOT IN (SELECT kto                 -- zakłady najlepsze w jakimś produkcie
                  FROM efektywnosc a
                  WHERE ile IS NULL           -- NULL = brak konsumpcji = nieskończoność
                     OR ile >= ALL (SELECT b.ile FROM efektywnosc b WHERE b.co = a.co));
```
Daje ten sam wynik.

**Wyjaśnienie i wnioski:**
- **Odwrócenie kwantyfikatora.** „Gorszy od kogoś w **każdym** produkcie” = „**nie** jest najlepszy (ex aequo) w **żadnym** produkcie”. Wersja wzorcowa szuka zakładów najlepszych w czymkolwiek i bierze resztę przez `NOT IN`. Moja wersja zapisuje „dla każdego” wprost przez `NOT EXISTS (… NOT EXISTS …)`. To dwa zapisy tej samej logiki.
- **Brak konsumpcji = nieskończona efektywność.** `SUM` z pustego zbioru to NULL, więc `ile / NULL` to NULL. Wersja wzorcowa obsługuje to sprytnie: `ile IS NULL` oznacza „najlepszy”, a gdy inny zakład ma NULL, porównanie `ile >= ALL (…, NULL, …)` daje UNKNOWN, czyli „nie najlepszy”. Dzięki temu elektrownia odpada na rzecz wiatraka. Gdyby zamienić NULL na 0 (`NVL(…, 0)`), wiatrak stałby się **najgorszy**, a elektrownia zniknęłaby z wyniku.
- **Uwaga do rozwiązania wzorcowego: dzielenie przez zero.** Jeśli zakład ma wiersze w `konsumuje`, ale z `ile = 0` (np. `('mlyn', 'wiatr', 0)`), to `SUM = 0` i zapytanie kończy się błędem **`ORA-01476: divisor is equal to zero`** (sprawdzone: w Postgresie `division by zero`). Porównanie na krzyż nie dzieli i daje poprawny wynik (konsumpcja 0 = ∞).
- **Porównanie na krzyż a remisy.** Dwa zakłady z ∞ (`suma = 0` u obu): `y.ile * 0 > x.ile * 0` to `0 > 0`, czyli fałsz. Żaden nie jest „lepszy”, zgodnie z intuicją. Ostre `>` jest ważne: przy remisie efektywności żaden zakład nie jest „mniej efektywny” od drugiego.
- **`y.kto <> x.kto`** jest tu dla czytelności. Przy ostrym `>` zakład i tak nie bije sam siebie.
- **Jedyny producent towaru** nigdy nie jest gorszy w tym towarze. To dlatego tlocznia (sok), kopalnia (węgiel) i sorbeciarnia (sorbet) odpadają.
- **Dzielenie w Oracle** na typie `NUMBER` jest dokładne (nie całkowite). W Postgresie na `NUMERIC` też, ale na `INTEGER` `300/200` dałoby 1. Porównanie na krzyż omija ten problem.
- **`NOT IN` w wersji wzorcowej jest bezpieczne**, bo `kto` jest częścią klucza głównego, więc podzapytanie nie zwróci NULL-a.

---

## Najważniejsze wnioski z kolokwium

1. **Bez tabeli zakładów zakład „istnieje” w jednej lub w obu tabelach.** Każde zapytanie o „wszystkie zakłady” musi brać oba źródła: `UNION ALL` + `GROUP BY` albo `FULL JOIN` + `NVL` (zadanie 3).
2. **Najpierw agreguj, potem łącz.** Złączenie `konsumuje` i `produkuje` po `kto` mnoży wiersze (tlocznia: 2 × 3) i psuje sumy.
3. **Antyzłączenie na trzy sposoby:** `NOT EXISTS`, `LEFT JOIN … IS NULL`, `MINUS`. `NOT IN` tylko gdy kolumna nie może być NULL.
4. **`SUM` z pustego zbioru to NULL, a nie 0.** W porównaniach (`<`) i różnicach trzeba `NVL(…, 0)`, inaczej przypadki skrajne (towar, którego nikt nie produkuje) po cichu znikają (zadanie 4).
5. **Ostra czy nieostra nierówność:** węgiel 2000 = 2000 decyduje o tym, czy elektrownia jest w wyniku zadania 4.
6. **„Te same X” to równość zbiorów,** a nie „wspólne X”. Zapis: podwójne `NOT EXISTS` w obie strony, `MINUS` w obie strony albo porównanie liczności (zadanie 5).
7. **Puste zbiory są równe.** Sad i wiatrak „korzystają z tych samych surowców”. Trzeba zdecydować, czy to zamierzone, i napisać to w komentarzu.
8. **Pary bez powtórzeń: `a.kto < b.kto`.**
9. **Relacja pochodna w CTE (`wymaga`) + self-join** to sposób na pytania o „X dla swojego X” (zadanie 6). Dłuższe cykle wymagają rekurencji z `CYCLE`.
10. **„Dla każdego” = „nie istnieje kontrprzykład”:** `NOT EXISTS (… NOT EXISTS …)` albo `NOT IN (zbiór kontrprzykładów)` (zadanie 7).
11. **Ilorazy porównuj na krzyż,** jeśli mianownik może być 0 lub NULL. Brak konsumpcji to efektywność nieskończona, a nie zerowa.
12. **Rozwiązanie wzorcowe też trzeba czytać krytycznie:** w zadaniu 3 sortuje rosnąco zamiast malejąco, a w zadaniu 7 wywraca się przy konsumpcji równej 0.
