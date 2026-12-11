---
title: "2011/12: Rodzice"
parent: Kolokwia
nav_order: 13
---

# SQL (Oracle): kolokwium „Rodzice” (2011/12), rozwiązania i wnioski

Rozwiązania 8 zadań z kolokwium o drzewie genealogicznym Jagiellonów: jedna tabela `czlowiek`, w której każdy wiersz wskazuje na ojca i matkę. Wyniki zostały sprawdzone przez wykonanie zapytań na podanych danych.

Całe kolokwium to **złączenia tabeli z samą sobą** (self-join) w różnych odmianach, plus NULL-e w miejscach, gdzie rodzic jest nieznany:

| Zadanie | Główna technika |
|---|---|
| 1 | `LEFT JOIN` z samą sobą, `ORDER BY … NULLS LAST` |
| 2 | podwójny self-join (ojciec i matka), `GREATEST` |
| 3 | self-join + `GROUP BY`, `AVG` |
| 4 | `LEFT JOIN` albo podzapytanie skalarne |
| 5 | antyzłączenie (`NOT EXISTS`), warunek `zm IS NOT NULL` |
| 6 | podzapytania skalarne z `MIN`/`MAX`, remisy (alternatywnie `RANK`) |
| 7 | `ROW_NUMBER() OVER (PARTITION BY id_matki …)` albo zliczanie starszych |
| 8 | „najbliższy poprzedni” w nieprzechodniej relacji: self-join + `NOT EXISTS` albo `ROW_NUMBER` |

---

## 0. Dane i ich pułapki

### Schemat

```sql
CREATE TABLE czlowiek (
  id       NUMBER(2) PRIMARY KEY,
  imie     VARCHAR2(10) NOT NULL,
  nazwisko VARCHAR2(13) NOT NULL,
  id_ojca  NUMBER(3) REFERENCES czlowiek,
  id_matki NUMBER(3) REFERENCES czlowiek,
  ur       DATE NOT NULL,
  zm       DATE,
  wzrost   NUMBER(3)
);
```

- **Nie ma kolumny „płeć”.** Ojcem jest ten, na kogo wskazuje czyjeś `id_ojca`, matką ta, na którą wskazuje `id_matki`. „Matka” w zadaniu 3 to więc „osoba występująca jako czyjaś `id_matki`”.
- Mogą być NULL-ami: `id_ojca`, `id_matki`, `zm` (osoba żyje), `wzrost`. Nie są NULL-ami: `imie`, `nazwisko`, `ur`.
- **Nie ma klucza na `(ur, imie)`.** Dwójka dzieci tej samej matki może mieć tę samą datę urodzenia **i to samo imię**. To przypadek brzegowy zadań 7 i 8.
- Daty w skrypcie są napisami w stylu `'01-JAN-1362'`, konwertowanymi niejawnie według `NLS_DATE_FORMAT`. Przy innych ustawieniach sesji INSERT-y zawiodą; pewniej jest pisać `DATE '1362-01-01'` albo `TO_DATE(…)`.
- Polecenie `set lin 120` to polecenie **SQL*Plus**, nie SQL.

### Dane

| ID | IMIE | NAZWISKO | OJCIEC | MATKA | UR | ZM | WZROST |
|---:|---|---|---:|---:|---|---|---:|
| 1 | Wladyslaw | Jagiello | – | – | 1362-01-01 | 1434-06-01 | 165 |
| 2 | Zofia | Holszanska | – | – | 1405-01-01 | 1461-09-21 | 160 |
| 3 | Wladyslaw | Warnenczyk | 1 | 2 | 1424-10-31 | 1444-11-10 | 170 |
| 4 | Kazimierz | Jagiellonczyk | 1 | 2 | 1427-11-30 | 1492-06-07 | 171 |
| 5 | Elzbieta | Rakuszanka | – | – | 1437-01-01 | 1505-08-30 | 162 |
| 6 | Wladyslaw | Jagiellonczyk | 4 | 5 | 1456-03-01 | 1516-03-13 | 171 |
| 7 | Jan | Olbracht | 4 | 5 | 1459-12-27 | 1501-06-17 | 169 |
| 8 | Aleksander | Jagiellonczyk | 4 | 5 | 1461-08-05 | 1596-08-19 | 168 |
| 9 | Zygmunt | Stary | 4 | 5 | 1467-01-01 | 1548-04-01 | 177 |
| 10 | Bona | Sforza | – | – | 1494-02-02 | 1557-11-19 | 159 |
| 11 | Izabela | Jagiellonka | 9 | 10 | 1519-01-18 | 1519-09-15 | 163 |
| 12 | Belaiza | Jagiellonka | 9 | 10 | 1519-01-18 | 1523-05-17 | 163 |
| 13 | Zygmunt | August | 9 | – | 1520-08-01 | 1572-07-07 | 178 |
| 14 | Alojzy | Dlugowieczny | 9 | – | 1520-08-01 | **NULL** | 178 |

Drzewo w skrócie:
```
Jagiello (1) + Zofia (2)          -> Warnenczyk (3), Kazimierz (4)
Kazimierz (4) + Elzbieta (5)      -> Wladyslaw (6), Jan (7), Aleksander (8), Zygmunt Stary (9)
Zygmunt Stary (9) + Bona (10)     -> Izabela (11), Belaiza (12)       [bliźniaczki, ta sama data]
Zygmunt Stary (9) + matka NULL    -> Zygmunt August (13), Alojzy (14) [bliźniacy, ta sama data]
```

### Na co uważać

- **4 osoby nie mają żadnego rodzica** (1, 2, 5, 10), a **2 osoby mają tylko ojca** (13, 14). Każde zwykłe złączenie z ojcem lub matką gubi te wiersze (zadania 1, 4, 7, 8).
- **Alojzy (14) żyje** (`zm IS NULL`). To pułapka zadania 5: „zmarły bezpotomnie” wymaga, żeby osoba w ogóle zmarła.
- **Dwie pary bliźniąt** (11–12 i 13–14) z tą samą datą urodzenia. Kolejność rozstrzyga imię: **Belaiza < Izabela**, **Alojzy < Zygmunt**. Tak więc Belaiza jest „starsza” od Izabeli, choć ma wyższe `id`.
- **Bliźnięta 13–14 mają nieznaną matkę.** Dla zadania 7 nie są więc „dziećmi swojej matki”, ale w zadaniu 8 są rodzeństwem (wspólny ojciec 9) i rodzeństwem przyrodnim Izabeli i Belaizy.
- **Remisy w zadaniu 6:** najwyżsi są dwaj (178), a najpóźniej urodzeni ci sami dwaj (1520-08-01).
- **`id_ojca`/`id_matki` zawierają NULL-e**, więc `NOT IN (SELECT id_ojca …)` bez filtra zwraca pusty wynik (zadanie 5).
- Ciekawostka danych: Aleksander ma datę śmierci 1596 (historycznie 1506). Na zapytania to nie wpływa, zmienia tylko kolejność w zadaniu 5.

---

## Zadanie 1. Ludzie z imieniem ojca

> Wypisz wszystkich ludzi wraz z imieniem ich ojca, posortuj po nazwisku ojca. Ludzi, których ojciec jest nieznany, wypisz na końcu.

**Pomysł:** self-join „dziecko → ojciec”. Musi być **zewnętrzny**, bo mamy wypisać *wszystkich*, także tych bez ojca.

```sql
SELECT d.id, d.imie, d.nazwisko,
       o.imie AS imie_ojca, o.nazwisko AS nazwisko_ojca
FROM czlowiek d
LEFT JOIN czlowiek o ON o.id = d.id_ojca
ORDER BY o.nazwisko NULLS LAST, d.id;
```

**Wynik (14 wierszy):**

| ID | IMIE | NAZWISKO | IMIE_OJCA | NAZWISKO_OJCA |
|---:|---|---|---|---|
| 3 | Wladyslaw | Warnenczyk | Wladyslaw | Jagiello |
| 4 | Kazimierz | Jagiellonczyk | Wladyslaw | Jagiello |
| 6 | Wladyslaw | Jagiellonczyk | Kazimierz | Jagiellonczyk |
| 7 | Jan | Olbracht | Kazimierz | Jagiellonczyk |
| 8 | Aleksander | Jagiellonczyk | Kazimierz | Jagiellonczyk |
| 9 | Zygmunt | Stary | Kazimierz | Jagiellonczyk |
| 11 | Izabela | Jagiellonka | Zygmunt | Stary |
| 12 | Belaiza | Jagiellonka | Zygmunt | Stary |
| 13 | Zygmunt | August | Zygmunt | Stary |
| 14 | Alojzy | Dlugowieczny | Zygmunt | Stary |
| 1 | Wladyslaw | Jagiello | | |
| 2 | Zofia | Holszanska | | |
| 5 | Elzbieta | Rakuszanka | | |
| 10 | Bona | Sforza | | |

**Wyjaśnienie i wnioski:**
- **`LEFT JOIN`, nie `JOIN`.** Zwykłe złączenie daje **10 wierszy** zamiast 14: znikają 1, 2, 5 i 10. To ten sam wzorzec co „nazwisko przełożonego” w lekcji o złączeniach (KING bez szefa).
- **NULL-e na końcu:** w Oracle przy `ASC` NULL jest traktowany jak wartość największa, więc trafia na koniec **domyślnie** (rozwiązanie wzorcowe na tym polega). `NULLS LAST` zapisuje intencję jawnie i chroni przed zmianą na `DESC`: przy `ORDER BY o.nazwisko DESC` cztery osoby bez ojca wyskoczyłyby **na początek**.
- **Drugi klucz sortowania (`d.id`)** nie jest wymagany, ale bez niego kolejność dzieci tego samego ojca jest przypadkowa.
- Warunek złączenia piszemy **w `ON`**. Gdyby dodać filtr na ojca w `WHERE` (np. `WHERE o.wzrost > 160`), wiersze z NULL-em by odpadły i `LEFT JOIN` zamieniłby się po cichu w `JOIN`.

---

## Zadanie 2. Wyżsi od obojga rodziców

> Wypisz wszystkich ludzi wyższych od obojga swoich rodziców, wraz z ich wzrostem i maksimum z wzrostu rodziców. Posortuj po różnicy między ich wzrostem a maksimum wzrostu rodziców.

**Pomysł:** dołączamy tabelę **dwa razy**: raz jako ojca, raz jako matkę. Tu zwykły `JOIN` jest właściwy: „wyższy od obojga rodziców” wymaga, żeby obaj rodzice byli znani.

```sql
SELECT d.id, d.imie, d.nazwisko, d.wzrost,
       GREATEST(o.wzrost, m.wzrost)            AS maks_rodzicow,
       d.wzrost - GREATEST(o.wzrost, m.wzrost) AS roznica
FROM czlowiek d
JOIN czlowiek o ON o.id = d.id_ojca
JOIN czlowiek m ON m.id = d.id_matki
WHERE d.wzrost > o.wzrost
  AND d.wzrost > m.wzrost
ORDER BY d.wzrost - GREATEST(o.wzrost, m.wzrost), d.id;
```

**Wynik:**

| ID | IMIE | NAZWISKO | WZROST | MAKS_RODZICOW | ROZNICA |
|---:|---|---|---:|---:|---:|
| 3 | Wladyslaw | Warnenczyk | 170 | 165 | 5 |
| 4 | Kazimierz | Jagiellonczyk | 171 | 165 | 6 |
| 9 | Zygmunt | Stary | 177 | 171 | 6 |

**Analiza:** synowie Jagiełły (165) i Zofii (160) są obaj wyżsi. Z dzieci Kazimierza (171) i Elżbiety (162) tylko Zygmunt Stary (177); Władysław (171) **remisuje** z ojcem, a „wyższy” to `>`. Córki Zygmunta (163) są niższe od niego, a 13 i 14 nie mają znanej matki.

**Wyjaśnienie i wnioski:**
- **`d.wzrost > o.wzrost AND d.wzrost > m.wzrost`** jest równoważne `d.wzrost > GREATEST(o.wzrost, m.wzrost)`. Druga forma jest krótsza.
- **NULL-e we wzroście:** jeśli wzrost dziecka lub rodzica jest NULL, porównanie daje UNKNOWN i wiersz odpada. To rozsądne: nie wiemy, czy jest wyższy. Uwaga: `GREATEST` w Oracle zwraca **NULL, jeśli którykolwiek argument jest NULL** (Postgres pomija NULL-e).
- **Kierunek sortowania jest niejednoznaczny.** „Różnica między ich wzrostem a maksimum” czytamy jako `wzrost − maks` rosnąco (najmniejsza przewaga najpierw). Rozwiązanie wzorcowe sortuje po `maks − wzrost` rosnąco, czyli **odwrotnie** (najpierw 4 i 9 z przewagą 6, potem 3). Obie wersje są do obrony, warto napisać, którą się wybrało.
- **Uwaga do rozwiązania wzorcowego:** `ORDER BY (maks - dziecko.wzrost)` używa aliasu kolumny **wewnątrz wyrażenia**. To nieprzenośne: PostgreSQL zgłasza `column "maks" does not exist` (sprawdzone). Sam alias (`ORDER BY maks`) jest wszędzie dozwolony, ale w wyrażeniu bezpieczniej powtórzyć `GREATEST(…)` albo sortować po aliasie kolumny `roznica`.
- **Inna interpretacja:** „wyższy od znanych rodziców” (z jednym rodzicem NULL) wymagałaby `LEFT JOIN` i warunków `(o.id IS NULL OR d.wzrost > o.wzrost)`. Dodałoby to 13 i 14 (178 > 177). Dosłowna treść („obojga”) przemawia za wersją ze zwykłym `JOIN`.

---

## Zadanie 3. Średni wzrost dzieci każdej matki

> Dla każdej matki wypisz średni wzrost jej dzieci (kobiety bezdzietne pomiń).

**Pomysł:** złączenie matka–dziecko, grupowanie po matce. Zwykły `JOIN` sam pomija kobiety bezdzietne (i mężczyzn).

```sql
SELECT m.id, m.imie, m.nazwisko, AVG(d.wzrost) AS sredni_wzrost_dzieci
FROM czlowiek m
JOIN czlowiek d ON d.id_matki = m.id
GROUP BY m.id, m.imie, m.nazwisko
ORDER BY m.id;
```

**Wynik:**

| ID | IMIE | NAZWISKO | SREDNI_WZROST_DZIECI |
|---:|---|---|---:|
| 2 | Zofia | Holszanska | 170.5 |
| 5 | Elzbieta | Rakuszanka | 171.25 |
| 10 | Bona | Sforza | 163 |

Kontrola: Zofia (170 + 171) / 2 = 170,5; Elżbieta (171 + 169 + 168 + 177) / 4 = 171,25; Bona (163 + 163) / 2 = 163.

**Wyjaśnienie i wnioski:**
- **„Matka” nie jest atrybutem**, tylko rolą w relacji. Złączenie `d.id_matki = m.id` jednocześnie definiuje matkę i odrzuca osoby bez dzieci.
- **Grupujemy po `m.id`**, a nie po imieniu i nazwisku. Dwie różne matki o tym samym imieniu i nazwisku zlałyby się w jedną grupę. `imie` i `nazwisko` dopisujemy do `GROUP BY` tylko po to, żeby móc je wypisać (złota zasada grupowania z lekcji 3).
- **Typowy błąd:** `FROM czlowiek m LEFT JOIN czlowiek d ON …` daje **14 wierszy**, w tym wszystkich mężczyzn i bezdzietne kobiety ze średnią NULL. Treść każe ich pominąć.
- **`AVG` pomija NULL-e:** dziecko bez wzrostu nie zaniża średniej. Matka, której wszystkie dzieci mają wzrost NULL, dostanie średnią NULL, ale **zostanie** w wyniku (ma dzieci).
- **Wersja bez złączenia** (wystarczy, jeśli nie trzeba wypisywać imienia matki):
  ```sql
  SELECT id_matki, AVG(wzrost)
  FROM czlowiek
  WHERE id_matki IS NOT NULL
  GROUP BY id_matki;
  ```
  Bez `WHERE id_matki IS NOT NULL` pojawiłaby się dodatkowa grupa NULL (średnia wzrostu 6 osób bez znanej matki).

---

## Zadanie 4. Data urodzin matki

> Dla każdej osoby wypisz datę urodzin jej matki (lub nic, gdy matka nieznana).

**Pomysł:** ten sam wzorzec co w zadaniu 1: `LEFT JOIN` z samą sobą, tym razem po `id_matki`.

```sql
SELECT d.id, d.imie, d.nazwisko, m.ur AS ur_matki
FROM czlowiek d
LEFT JOIN czlowiek m ON m.id = d.id_matki
ORDER BY d.id;
```

**Wynik (14 wierszy):**

| ID | IMIE | NAZWISKO | UR_MATKI |
|---:|---|---|---|
| 1 | Wladyslaw | Jagiello | |
| 2 | Zofia | Holszanska | |
| 3 | Wladyslaw | Warnenczyk | 1405-01-01 |
| 4 | Kazimierz | Jagiellonczyk | 1405-01-01 |
| 5 | Elzbieta | Rakuszanka | |
| 6 | Wladyslaw | Jagiellonczyk | 1437-01-01 |
| 7 | Jan | Olbracht | 1437-01-01 |
| 8 | Aleksander | Jagiellonczyk | 1437-01-01 |
| 9 | Zygmunt | Stary | 1437-01-01 |
| 10 | Bona | Sforza | |
| 11 | Izabela | Jagiellonka | 1494-02-02 |
| 12 | Belaiza | Jagiellonka | 1494-02-02 |
| 13 | Zygmunt | August | |
| 14 | Alojzy | Dlugowieczny | |

**Wyjaśnienie i wnioski:**
- **Zwykły `JOIN` zgubiłby 6 osób** (8 zamiast 14 wierszy). „Lub nic” to wprost sygnał złączenia zewnętrznego.
- **Wersja z podzapytaniem skalarnym** (bez złączenia w `FROM`, jak w lekcji 2):
  ```sql
  SELECT d.id, d.imie, d.nazwisko,
         (SELECT m.ur FROM czlowiek m WHERE m.id = d.id_matki) AS ur_matki
  FROM czlowiek d;
  ```
  Podzapytanie skalarne, które nie znajdzie wiersza, zwraca NULL. Zachowuje się więc dokładnie jak `LEFT JOIN`. Jest bezpieczne, bo `m.id` to klucz główny (najwyżej jeden wiersz).
- W Oracle `DATE` zawiera też godzinę. Do wypisania bez godziny można użyć `TO_CHAR(m.ur, 'YYYY-MM-DD')`.

---

## Zadanie 5. Zmarli bezpotomnie

> Wypisz osoby zmarłe bezpotomnie, posortuj po dacie śmierci.

**Pomysł:** antyzłączenie. Osoba **zmarła** (`zm IS NOT NULL`), na którą **nie wskazuje nikt** ani jako ojciec, ani jako matka.

```sql
SELECT c.id, c.imie, c.nazwisko, c.zm
FROM czlowiek c
WHERE c.zm IS NOT NULL
  AND NOT EXISTS (SELECT 1
                  FROM czlowiek d
                  WHERE d.id_ojca = c.id OR d.id_matki = c.id)
ORDER BY c.zm;
```

**Wynik (7 wierszy):**

| ID | IMIE | NAZWISKO | ZM |
|---:|---|---|---|
| 3 | Wladyslaw | Warnenczyk | 1444-11-10 |
| 7 | Jan | Olbracht | 1501-06-17 |
| 6 | Wladyslaw | Jagiellonczyk | 1516-03-13 |
| 11 | Izabela | Jagiellonka | 1519-09-15 |
| 12 | Belaiza | Jagiellonka | 1523-05-17 |
| 13 | Zygmunt | August | 1572-07-07 |
| 8 | Aleksander | Jagiellonczyk | 1596-08-19 |

Rodzicami są 1, 2, 4, 5, 9, 10. Bezdzietnych jest 8 osób (3, 6, 7, 8, 11, 12, 13, 14), ale **Alojzy (14) żyje**.

**Wyjaśnienie i wnioski:**
- **Uwaga do rozwiązania wzorcowego:** brakuje w nim warunku `zm IS NOT NULL`. Zwraca **8 wierszy**, w tym żyjącego Alojzego (sprawdzone). W Oracle trafia on na koniec listy, bo NULL przy `ASC` jest „największy”, więc łatwo to przeoczyć. A dane wyraźnie zawierają osobę żyjącą („Długowieczny”), żeby sprawdzić właśnie ten warunek.
- **Pułapka `NOT IN`:** rozwiązanie wzorcowe używa
  ```sql
  id NOT IN (SELECT id_ojca FROM czlowiek WHERE id_ojca IS NOT NULL)
  ```
  i filtr `IS NOT NULL` jest tam **konieczny**. Bez niego `WHERE id NOT IN (SELECT id_ojca FROM czlowiek)` zwraca **0 wierszy** (sprawdzone): lista zawiera NULL (4 osoby bez ojca), a `x <> NULL` daje UNKNOWN. To dokładnie pułapka z lekcji 1 („kto nie ma podwładnych”). `NOT EXISTS` jest na nią odporny.
- **Jedno `NOT EXISTS` z `OR`** obsługuje obie role naraz. Równoważnie: dwa osobne `NOT EXISTS` albo `id NOT IN (… UNION …)` z filtrem NULL-i.
- **Wersja przez `MINUS`:**
  ```sql
  SELECT id FROM czlowiek WHERE zm IS NOT NULL
  MINUS
  SELECT id_ojca FROM czlowiek
  MINUS
  SELECT id_matki FROM czlowiek;
  ```
  NULL-e w odejmowanych zbiorach nie szkodzą (operatory zbiorowe traktują NULL-e jak równe), ale zostają same `id`, więc do posortowania po `zm` trzeba to jeszcze złączyć z `czlowiek`. W Postgresie zamiast `MINUS` jest `EXCEPT`.

---

## Zadanie 6. Najwyższy, najniższy, najstarszy, najmłodszy

> Wypisz osobę najwyższą, najniższą, urodzoną najdawniej i urodzoną najbardziej niedawno. W przypadku remisów wypisz wszystkich remisujących.

**Pomysł:** cztery podzapytania skalarne z `MAX`/`MIN` i porównanie przez `=`. Porównanie z wartością (a nie „pierwszy wiersz po sortowaniu”) automatycznie zwraca **wszystkich** remisujących.

```sql
SELECT id, imie, nazwisko, ur, wzrost,
       CASE WHEN wzrost = (SELECT MAX(wzrost) FROM czlowiek) THEN 'najwyzszy ' END ||
       CASE WHEN wzrost = (SELECT MIN(wzrost) FROM czlowiek) THEN 'najnizszy ' END ||
       CASE WHEN ur     = (SELECT MIN(ur)     FROM czlowiek) THEN 'najstarszy ' END ||
       CASE WHEN ur     = (SELECT MAX(ur)     FROM czlowiek) THEN 'najmlodszy' END AS dlaczego
FROM czlowiek
WHERE wzrost IN ((SELECT MAX(wzrost) FROM czlowiek), (SELECT MIN(wzrost) FROM czlowiek))
   OR ur     IN ((SELECT MIN(ur)     FROM czlowiek), (SELECT MAX(ur)     FROM czlowiek))
ORDER BY id;
```

**Wynik:**

| ID | IMIE | NAZWISKO | UR | WZROST | DLACZEGO |
|---:|---|---|---|---:|---|
| 1 | Wladyslaw | Jagiello | 1362-01-01 | 165 | najstarszy |
| 10 | Bona | Sforza | 1494-02-02 | 159 | najnizszy |
| 13 | Zygmunt | August | 1520-08-01 | 178 | najwyzszy najmlodszy |
| 14 | Alojzy | Dlugowieczny | 1520-08-01 | 178 | najwyzszy najmlodszy |

**Wyjaśnienie i wnioski:**
- **Remisy podwójne:** 13 i 14 remisują i we wzroście (178), i w dacie urodzenia. Każdy z nich spełnia dwa warunki, ale pojawia się **raz**, bo to jedno zapytanie z `OR` (rozwiązanie wzorcowe robi to samo, bez kolumny `dlaczego`).
- **Kolumna `dlaczego` korzysta z zachowania Oracle:** `NULL || 'x'` daje `'x'`, bo Oracle traktuje NULL jak pusty napis. W Postgresie (i standardzie SQL) `NULL || 'x'` to NULL, więc tam trzeba użyć `concat_ws(…)` albo `COALESCE`. To typowa różnica między bazami.
- **NULL we wzroście nie szkodzi:** `MAX`/`MIN` pomijają NULL-e, a osoba bez wzrostu może się dalej zakwalifikować przez datę (`UNKNOWN OR TRUE = TRUE`).
- **Typowy błąd:** `ORDER BY wzrost DESC` + `FETCH FIRST 1 ROW ONLY` (albo `ROWNUM = 1`) zwraca **jednego** najwyższego, a mamy dwóch. Remisy wymagają porównania z wartością albo `RANK`.
- **Wersja z `UNION ALL`** (czytelna, z etykietą; osoba może wystąpić kilka razy):
  ```sql
  SELECT 'najwyzszy' AS kto, id, imie, nazwisko FROM czlowiek WHERE wzrost = (SELECT MAX(wzrost) FROM czlowiek)
  UNION ALL
  SELECT 'najnizszy',  id, imie, nazwisko FROM czlowiek WHERE wzrost = (SELECT MIN(wzrost) FROM czlowiek)
  UNION ALL
  SELECT 'najstarszy', id, imie, nazwisko FROM czlowiek WHERE ur = (SELECT MIN(ur) FROM czlowiek)
  UNION ALL
  SELECT 'najmlodszy', id, imie, nazwisko FROM czlowiek WHERE ur = (SELECT MAX(ur) FROM czlowiek);
  ```
  Wynik: 6 wierszy (13 i 14 po dwa razy).
- **Wersja z `RANK`:**
  ```sql
  SELECT id, imie, nazwisko, ur, wzrost
  FROM (SELECT c.*,
               RANK() OVER (ORDER BY wzrost DESC NULLS LAST) AS r_wys,
               RANK() OVER (ORDER BY wzrost ASC  NULLS LAST) AS r_nis,
               RANK() OVER (ORDER BY ur ASC)                 AS r_star,
               RANK() OVER (ORDER BY ur DESC)                AS r_mlod
        FROM czlowiek c)
  WHERE 1 IN (r_wys, r_nis, r_star, r_mlod)
  ORDER BY id;
  ```
  Daje te same 4 osoby. **`RANK`, nie `ROW_NUMBER`**, bo chcemy remisów. **`NULLS LAST` przy `DESC` jest konieczne:** domyślnie `DESC` stawia NULL-e na początku. Po dodaniu testowo osoby bez wzrostu dostała ona `RANK = 1` jako „najwyższa” (sprawdzone).

---

## Zadanie 7. Którym dzieckiem swojej matki jest każda osoba

> Dla każdej osoby wypisz, którym jest dzieckiem swojej matki. Wieloraczki sortuj alfabetycznie według imienia. Jeśli matka jest nieznana, zostaw puste miejsce.

**Pomysł:** numeracja w obrębie grupy, czyli `ROW_NUMBER() OVER (PARTITION BY id_matki ORDER BY ur, imie)`. Dla osób bez matki zwracamy NULL przez `CASE`.

```sql
SELECT id, imie, nazwisko, id_matki,
       CASE WHEN id_matki IS NOT NULL THEN
            ROW_NUMBER() OVER (PARTITION BY id_matki ORDER BY ur, imie, id)
       END AS ktore_dziecko
FROM czlowiek
ORDER BY id;
```

**Wynik (14 wierszy):**

| ID | IMIE | NAZWISKO | ID_MATKI | KTORE_DZIECKO |
|---:|---|---|---:|---:|
| 1 | Wladyslaw | Jagiello | | |
| 2 | Zofia | Holszanska | | |
| 3 | Wladyslaw | Warnenczyk | 2 | 1 |
| 4 | Kazimierz | Jagiellonczyk | 2 | 2 |
| 5 | Elzbieta | Rakuszanka | | |
| 6 | Wladyslaw | Jagiellonczyk | 5 | 1 |
| 7 | Jan | Olbracht | 5 | 2 |
| 8 | Aleksander | Jagiellonczyk | 5 | 3 |
| 9 | Zygmunt | Stary | 5 | 4 |
| 10 | Bona | Sforza | | |
| 11 | Izabela | Jagiellonka | 10 | **2** |
| 12 | Belaiza | Jagiellonka | 10 | **1** |
| 13 | Zygmunt | August | | |
| 14 | Alojzy | Dlugowieczny | | |

**Wyjaśnienie i wnioski:**
- **Bliźniaczki:** Izabela i Belaiza urodziły się tego samego dnia, więc rozstrzyga imię: Belaiza (12) jest pierwsza, Izabela (11) druga. Kolejność `id` nie ma tu znaczenia.
- **`CASE` jest konieczny.** `PARTITION BY id_matki` wrzuca wszystkie NULL-e do **jednej partycji**. Bez `CASE` 6 osób bez matki dostaje numery 1–6, jakby były rodzeństwem (sprawdzone: Jagiełło 1, Zofia 2, Elżbieta 3, Bona 4, Alojzy 5, Zygmunt August 6). W `PARTITION BY` i `GROUP BY` NULL-e są sobie „równe”, inaczej niż w `=`.
- **`id` na końcu `ORDER BY`** rozstrzyga remis bliźniąt o tym samym imieniu. Bez niego `ROW_NUMBER` i tak nada różne numery, ale w nieokreślonej kolejności.
- **Wersja wzorcowa (bez funkcji okienkowych):** dla każdej osoby liczymy rodzeństwo z tą samą matką, urodzone wcześniej lub tego samego dnia z imieniem `<=` (łącznie z sobą):
  ```sql
  SELECT ml.id, ml.imie, ml.nazwisko,
         CASE COUNT(st.id) WHEN 0 THEN NULL ELSE COUNT(st.id) END AS ktore_dziecko
  FROM czlowiek ml
  LEFT JOIN czlowiek st
    ON ml.id_matki = st.id_matki
   AND (st.ur < ml.ur OR (st.ur = ml.ur AND st.imie <= ml.imie))
  GROUP BY ml.id, ml.imie, ml.nazwisko;
  ```
  Na tych danych daje identyczny wynik. Osoba bez matki nie łączy się z nikim (`NULL = NULL` to UNKNOWN), więc `COUNT(st.id) = 0` i `CASE` zamienia to na NULL. Zamiast `CASE` można napisać `NULLIF(COUNT(st.id), 0)`.
- **Uwaga do rozwiązania wzorcowego:** przy bliźniętach o **tym samym imieniu** (dozwolone przez schemat) obie osoby liczą siebie nawzajem jako „starsze lub równe”. Po dodaniu testowo dwóch Ann urodzonych 1519-01-18 z matką 10 obie dostały numer **2**, a numeru 1 nie dostał nikt (sprawdzone). `ROW_NUMBER` z `id` na końcu daje 1 i 2. Naprawa wersji bez okien: dołożyć trzeci poziom porównania `OR (st.ur = ml.ur AND st.imie = ml.imie AND st.id <= ml.id)`.
- Ten sam schemat „pozycja = liczba poprzedników + 1” zastępuje `ROW_NUMBER`/`RANK`, gdy nie wolno używać funkcji okienkowych (lekcja 3).

---

## Zadanie 8. Najmłodszy starszy brat lub siostra

> Dla każdej osoby wypisz jej najmłodszego starszego brata/siostrę (id, imię; wieloraczki sortujemy alfabetycznie po imieniu) lub nic, jeśli osoba nie ma starszego rodzeństwa. Brat/siostra to osoba o tej samej matce **lub** ojcu.

**Pomysł:** dla osoby `m` szukamy rodzeństwa `s`, które jest **starsze** (wcześniejsza data, a przy tej samej dacie imię wcześniej w alfabecie), i takiego, że **między `s` a `m` nie ma żadnego innego rodzeństwa `m`**. Całość w `LEFT JOIN`, żeby osoby bez starszego rodzeństwa zostały z NULL-ami.

```sql
SELECT m.id, m.imie, m.nazwisko, s.id AS id_rodzenstwa, s.imie AS imie_rodzenstwa
FROM czlowiek m
LEFT JOIN czlowiek s
  ON (s.id_ojca = m.id_ojca OR s.id_matki = m.id_matki)        -- s jest rodzeństwem m
 AND (s.ur < m.ur OR (s.ur = m.ur AND s.imie < m.imie))         -- s jest starsze od m
 AND NOT EXISTS (SELECT 1                                       -- nie ma rodzeństwa m pomiędzy
                 FROM czlowiek x
                 WHERE (x.id_ojca = m.id_ojca OR x.id_matki = m.id_matki)
                   AND (x.ur < m.ur OR (x.ur = m.ur AND x.imie < m.imie))
                   AND (x.ur > s.ur OR (x.ur = s.ur AND x.imie > s.imie)))
ORDER BY m.id;
```

**Wynik (14 wierszy):**

| ID | IMIE | NAZWISKO | ID_RODZENSTWA | IMIE_RODZENSTWA |
|---:|---|---|---:|---|
| 1 | Wladyslaw | Jagiello | | |
| 2 | Zofia | Holszanska | | |
| 3 | Wladyslaw | Warnenczyk | | |
| 4 | Kazimierz | Jagiellonczyk | 3 | Wladyslaw |
| 5 | Elzbieta | Rakuszanka | | |
| 6 | Wladyslaw | Jagiellonczyk | | |
| 7 | Jan | Olbracht | 6 | Wladyslaw |
| 8 | Aleksander | Jagiellonczyk | 7 | Jan |
| 9 | Zygmunt | Stary | 8 | Aleksander |
| 10 | Bona | Sforza | | |
| 11 | Izabela | Jagiellonka | 12 | Belaiza |
| 12 | Belaiza | Jagiellonka | | |
| 13 | Zygmunt | August | 14 | Alojzy |
| 14 | Alojzy | Dlugowieczny | 11 | Izabela |

**Analiza najciekawszych wierszy:**
- **Alojzy (14)** nie ma znanej matki, ale ma ojca 9. Jego rodzeństwo przez ojca to 11, 12 (1519) i 13 (1520, ten sam dzień, ale „Zygmunt” > „Alojzy”, więc młodszy). Starsze są 11 i 12, a z nich „najmłodsza” jest **Izabela** (alfabetycznie po Belaizie). To **rodzeństwo przyrodnie**, które łapie dopiero `OR` w warunku rodzeństwa.
- **Zygmunt August (13)**: najmłodszym starszym jest **bliźniak Alojzy**, a nie Izabela.
- **Belaiza (12)** nie ma starszego rodzeństwa, choć ma wyższe `id` niż Izabela.

**Wyjaśnienie i wnioski:**
- **Dlaczego nie `LAG`?** Relacja „rodzeństwo” przy `OR` nie jest podziałem na grupy: Alojzy jest rodzeństwem Izabeli (przez ojca), ale Izabela ma też „grupę matki”, do której Alojzy nie należy. `LAG(…) OVER (PARTITION BY …)` wymaga rozłącznych partycji, więc nie da się go tu użyć wprost. Trzeba zbudować pary (osoba, starsze rodzeństwo) i z nich wybrać najbliższą.
- **Porządek leksykograficzny `(ur, imie)`** zapisany ręcznie: `s.ur < m.ur OR (s.ur = m.ur AND s.imie < m.imie)`. Ostra nierówność wyklucza samą osobę `m`.
- **Rodzeństwo „pomiędzy” musi być rodzeństwem `m`.** Wystarczy warunek rodzeństwa względem `m` (nie względem `s`): `x` ma być starszym rodzeństwem `m` i młodszym od `s`.
- **Uwaga do rozwiązania wzorcowego:** jego `NOT EXISTS` sprawdza, czy pomiędzy `starszy` a `mlodszy` urodził się **ktokolwiek** w całej tabeli, bez warunku, że to rodzeństwo:
  ```sql
  -- ŹLE: x nie musi być rodzeństwem
  AND NOT EXISTS (SELECT id FROM czlowiek
                  WHERE (ur > starszy.ur OR (ur = starszy.ur AND imie > starszy.imie))
                    AND (ur < mlodszy.ur OR (ur = mlodszy.ur AND imie < mlodszy.imie)))
  ```
  Na danych z kolokwium przypadkiem daje poprawny wynik (między kolejnymi dziećmi nikt obcy się nie urodził). Ale po dodaniu testowo obcej osoby urodzonej 1426-01-01 (między Warneńczykiem 1424 a Kazimierzem 1427) Kazimierz traci starszego brata: wzorzec zwraca dla niego NULL, a nasze zapytanie nadal Władysława (3) (sprawdzone). Zasada „zapytania mają działać dla dowolnych danych” jest tu złamana.
- **Przypadek brzegowy:** rodzeństwo przyrodnie raz przez ojca, raz przez matkę. Sprawdzone testowo z dodatkową córką Kazimierza (ojciec 4, matka nieznana, ur. 1458): dla Jana Olbrachta (1459) wynik zmienia się z Władysława na nią, a dla niej samej starszym rodzeństwem jest Władysław (1456).
- **Bliźnięta o tym samym imieniu** nie są dla siebie „starsze”, więc żadne z nich nie wskaże drugiego. Przy pełnym remisie treść nie mówi, co robić; można dołożyć `id` jako trzeci klucz (jak w zadaniu 7).

**Wersja z `ROW_NUMBER`:** budujemy wszystkie pary (osoba, starsze rodzeństwo) i w obrębie osoby bierzemy parę z najpóźniejszym `(ur, imie)`.
```sql
SELECT id, imie, nazwisko, id_rodzenstwa, imie_rodzenstwa
FROM (SELECT m.id, m.imie, m.nazwisko, s.id AS id_rodzenstwa, s.imie AS imie_rodzenstwa,
             ROW_NUMBER() OVER (PARTITION BY m.id ORDER BY s.ur DESC, s.imie DESC) AS rn
      FROM czlowiek m
      LEFT JOIN czlowiek s
        ON (s.id_ojca = m.id_ojca OR s.id_matki = m.id_matki)
       AND (s.ur < m.ur OR (s.ur = m.ur AND s.imie < m.imie)))
WHERE rn = 1
ORDER BY id;
```
Wynik identyczny (14 wierszy). Osoby bez starszego rodzeństwa mają jeden wiersz z `s.*` = NULL i dostają `rn = 1`, więc zostają. Ta wersja jest krótsza i nie wymaga powtarzania warunku rodzeństwa w podzapytaniu. To wzorzec „top 1 w grupie” z lekcji o funkcjach okienkowych.

---

## Najważniejsze wnioski z kolokwium

1. **Jedna tabela z kluczami obcymi do samej siebie to self-join z aliasami** (`d`, `o`, `m`, `s`). Nazwij aliasy po rolach (dziecko, ojciec, matka, starszy), a zapytania czyta się same.
2. **„Wszyscy ludzie” / „lub nic” oznacza `LEFT JOIN`.** Zwykłe złączenie gubi 4 osoby bez ojca (zadanie 1) i 6 osób bez matki (zadanie 4).
3. **„Wyższy od obojga”, „dla każdej matki” oznacza zwykły `JOIN`.** Złączenie wewnętrzne samo odfiltrowuje osoby bez rodzica lub bez dzieci; nie dodawaj zbędnych warunków.
4. **Czytaj treść słowo po słowie:** „zmarłe bezpotomnie” wymaga `zm IS NOT NULL`. Rozwiązanie wzorcowe to pomija i wypisuje żyjącego Alojzego.
5. **`NOT IN` z kolumną, w której są NULL-e, zwraca pusty wynik.** Używaj `NOT EXISTS` albo filtruj `IS NOT NULL` w podzapytaniu.
6. **Sortowanie NULL-i w Oracle:** przy `ASC` na końcu, przy `DESC` na początku. Pisz jawnie `NULLS LAST`/`NULLS FIRST`, szczególnie przy `RANK() OVER (ORDER BY … DESC)`.
7. **Remisy: porównuj z wartością (`= (SELECT MAX…)`) albo używaj `RANK`.** `ROWNUM = 1` / `FETCH FIRST` i `ROW_NUMBER` zwracają jeden wiersz.
8. **`PARTITION BY` traktuje NULL-e jak jedną grupę.** Osoby bez matki trzeba wyłączyć z numeracji przez `CASE`.
9. **Porządek po kilku kluczach** (`ur`, potem `imie`, potem `id`) zapisuj jako `a < b OR (a = b AND …)` albo w `ORDER BY` funkcji okienkowej. Ostatni klucz unikalny gwarantuje deterministyczny wynik.
10. **„Najbliższy poprzedni” to `NOT EXISTS (nic pomiędzy)` albo `ROW_NUMBER … = 1`.** Warunek „pomiędzy” musi dotyczyć **tej samej relacji** (tu: rodzeństwa), a nie całej tabeli. To błąd w rozwiązaniu wzorcowym zadania 8.
11. **`LAG` wymaga rozłącznych grup.** Relacja z `OR` (rodzeństwo przez ojca lub matkę) nie dzieli zbioru na partycje, więc trzeba budować pary przez self-join.
12. **Różnice Oracle/Postgres widoczne w tym kolokwium:** `NULL || 'x'` (Oracle: `'x'`, Postgres: NULL), `GREATEST` z NULL-em (Oracle: NULL, Postgres: pomija), alias w wyrażeniu `ORDER BY` (Postgres: błąd), `MINUS` vs `EXCEPT`.
13. **Testuj na dodatkowych wierszach.** Wzorcowe zadania 7 i 8 dają dobre wyniki na danych z kolokwium, ale psują się po dodaniu bliźniąt o tym samym imieniu albo obcej osoby urodzonej w „złym” momencie.
