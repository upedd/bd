---
title: "Rejsy"
parent: Kolokwia
nav_order: 1
---

# SQL (Oracle): kolokwium „Rejsy”, rozwiązania i wnioski

Rozwiązania 6 zadań z kolokwium o rejsach towarowych, z wynikami, wyjaśnieniem i pułapkami. Wyniki zostały sprawdzone przez wykonanie zapytań na podanych danych.

Kolokwium łączy materiał z czterech lekcji:

| Zadanie | Główna technika |
|---|---|
| 1 | funkcje okienkowe (`LAG`) albo self-join z `NOT EXISTS` |
| 2 | `UNION ALL` + `GROUP BY`, `LEFT JOIN` + `COALESCE` |
| 3 | agregacja dwupoziomowa, liczenie warunkowe, `HAVING` |
| 4 | `ROW_NUMBER` w partycjach, `HAVING` |
| 5 | rekurencja (`WITH` / `CONNECT BY`) z warunkiem czasowym |
| 6 | rekurencja z wielu źródeł naraz + weryfikacja warunków (`NOT EXISTS`) |

---

## 0. Dane i ich pułapki

### Schemat

- `statek(nazwa PK, ladownosc)`
- `port(nazwa PK)`
- `rejs(numer PK, skad → port, dokad → port, poczatek, koniec, statek → statek)`
- `manifest(rejs → rejs, towar, ilosc)`: **bez klucza głównego**

> Polecenia `column … format …` i `set linesize` to polecenia **SQL*Plus** (formatowanie wydruku w konsoli), a nie SQL. W innym narzędziu można je pominąć.

### Rejsy i masy ładunku

Masa rejsu to suma `ilosc` z manifestu.

| NUMER | STATEK | SKAD → DOKAD | POCZATEK–KONIEC | MASA | ŁADOWNOŚĆ |
|---:|---|---|---|---:|---:|
| 100 | Malaclypse | Bara Gaon → Auberon | 1500–1700 | **0** (brak manifestu!) | 200 |
| 110 | Weeping Somnambulist | Ganymede → Kronos | 1910–1990 | 95 (9 towarów) | 100 |
| 111 | Eight Tenants of Bushido | Laconia → Kronos | 1900–2000 | 400 | 400 |
| 112 | Perishable Harvest | Bara Gaon → Kronos | 1900–2001 | 100 | 100 |
| 113 | Malaclypse | Ceres → Kronos | 1900–2003 | 200 | 200 |
| 220 | Weeping Somnambulist | Kronos → Ceres | 1995–2100 | 100 | 100 |
| 222 | Perishable Harvest | Kronos → Bara Gaon | 2010–2101 | 100 | 100 |
| 333 | Eight Tenants of Bushido | Kronos → Auberon | 2002–2202 | 200 | 400 |
| 440 | Weeping Somnambulist | Ceres → Auberon | 2101–2199 | 100 | 100 |
| 444 | Perishable Harvest | Bara Gaon → Laconia | 2110–2200 | 100 | 100 |

### Na co uważać

- **Rejs 100 nie ma manifestu.** Każde zwykłe złączenie `rejs JOIN manifest` go zgubi. To kluczowe w zadaniu 3.
- **`manifest` nie ma klucza**, więc ten sam towar mógłby wystąpić w jednym rejsie kilka razy. Tu tak nie jest, ale ma to znaczenie w zadaniu 4.
- **Ganymede** jest tylko portem startowym, a **Auberon** tylko docelowym. Takie porty łatwo zgubić przy złączeniach (zadanie 2).
- **Czasy rejsów są blisko siebie** (2000, 2001, 2002, 2003). Ostre nierówności „ściśle później” decydują o wynikach zadań 5 i 6.

---

## Zadanie 1. Rejs zaczyna się gdzie indziej, niż skończył się poprzedni

**Pomysł:** dla każdego rejsu potrzebujemy **poprzedniego rejsu tego samego statku**. Dają go funkcje okienkowe: partycja to statek, a kolejność wyznacza czas rozpoczęcia.

```sql
SELECT statek,
       poprz_dokad  AS poprz_koniec_miejsce,
       poprz_koniec AS poprz_koniec_czas,
       skad         AS start_miejsce,
       poczatek     AS start_czas
FROM (
    SELECT statek, skad, poczatek,
           LAG(dokad)  OVER (PARTITION BY statek ORDER BY poczatek) AS poprz_dokad,
           LAG(koniec) OVER (PARTITION BY statek ORDER BY poczatek) AS poprz_koniec
    FROM rejs
)
WHERE skad <> poprz_dokad;
```

**Wynik:**

| STATEK | POPRZ_KONIEC_MIEJSCE | POPRZ_KONIEC_CZAS | START_MIEJSCE | START_CZAS |
|---|---|---:|---|---:|
| Malaclypse | Auberon | 1700 | Ceres | 1900 |

Malaclypse kończy rejs 100 w Auberonie, a następny (113) zaczyna w Ceres. Pozostałe statki zawsze ruszają z portu, w którym skończyły, np. Weeping Somnambulist: Ganymede → Kronos → Ceres → Auberon.

**Wyjaśnienie i wnioski:**
- **`PARTITION BY statek` jest konieczne.** Bez niego `LAG` brałby poprzedni rejs *jakiegokolwiek* statku.
- **Sortujemy po `poczatek`.** Rejsy jednego statku nie nachodzą na siebie, więc kolejność rozpoczęć jest też kolejnością rejsów.
- **Pierwszy rejs statku** ma `poprz_dokad = NULL`. Wtedy `skad <> NULL` daje UNKNOWN i wiersz odpada **sam**. To dobrze, bo pierwszy rejs nie ma poprzednika. Nie trzeba dopisywać `IS NOT NULL`.
- **Filtr musi być w zapytaniu zewnętrznym**, bo funkcji okienkowych nie wolno używać w `WHERE` (`ORA-30483`).

**Wersja bez funkcji okienkowych:** self-join, w którym „następny rejs” oznacza, że między nimi nie ma żadnego innego rejsu.
```sql
SELECT a.statek, a.dokad, a.koniec, b.skad, b.poczatek
FROM rejs a
JOIN rejs b ON b.statek = a.statek AND b.poczatek > a.koniec
WHERE a.dokad <> b.skad
  AND NOT EXISTS (SELECT 1 FROM rejs c
                  WHERE c.statek = a.statek
                    AND c.poczatek > a.koniec
                    AND c.poczatek < b.poczatek);
```

**Pułapka:** bez `NOT EXISTS` porównywalibyśmy rejs ze **wszystkimi** późniejszymi rejsami statku, a nie tylko z następnym. Na przykład dla Weeping Somnambulist para 110 (kończy w Kronos) i 440 (zaczyna w Ceres) dałaby fałszywy wynik.

---

## Zadanie 2. Bilans masowy portów

Bilans portu to **przywiezione − wywiezione**.

**Pomysł:** każdy rejs wnosi swoją masę **dwa razy**: ze znakiem `+` dla portu docelowego i ze znakiem `−` dla portu startowego. Łączymy obie listy przez `UNION ALL` i grupujemy po porcie.

```sql
SELECT p.nazwa AS port,
       COALESCE(SUM(b.masa), 0) AS bilans
FROM port p
LEFT JOIN (
    SELECT r.dokad AS port,  m.ilosc AS masa FROM rejs r JOIN manifest m ON m.rejs = r.numer
    UNION ALL
    SELECT r.skad  AS port, -m.ilosc AS masa FROM rejs r JOIN manifest m ON m.rejs = r.numer
) b ON b.port = p.nazwa
GROUP BY p.nazwa
ORDER BY bilans DESC;
```

**Wynik:**

| PORT | PRZYWIEZIONE | WYWIEZIONE | BILANS |
|---|---:|---:|---:|
| Kronos    | 795 | 400 | **395** |
| Auberon   | 300 | 0   | **300** |
| Ganymede  | 0   | 95  | **−95** |
| Bara Gaon | 100 | 200 | **−100** |
| Ceres     | 100 | 300 | **−200** |
| Laconia   | 100 | 400 | **−300** |

(Kolumny pośrednie dodane dla wyjaśnienia.)

**Kontrola poprawności:** suma bilansów wynosi **0**. Każdy towar zostaje gdzieś wywieziony i gdzieś przywieziony, więc masa się nie zmienia.

**Wyjaśnienie i wnioski:**
- **`UNION ALL`, a nie `UNION`.** `UNION` usuwa duplikaty, więc dwa rejsy przywożące po 100 do tego samego portu zlałyby się w jeden wiersz `(port, 100)`. Bilans byłby zaniżony.
- **`LEFT JOIN` od tabeli `port` + `COALESCE`** gwarantują, że w wyniku jest **każdy port**, także port bez żadnego ruchu (z bilansem 0, a nie NULL).
- Rejs 100 (bez manifestu) wypada przy `JOIN manifest`. Tutaj nie szkodzi, bo jego masa to 0.
- **Typowy błąd: dwa złączenia naraz.**
  ```sql
  -- ŹLE: przywozy i wywozy mnożą się przez siebie (iloczyn kartezjański w obrębie portu)
  SELECT p.nazwa, SUM(mi.ilosc) - SUM(mo.ilosc)
  FROM port p
  LEFT JOIN rejs ri ON ri.dokad = p.nazwa LEFT JOIN manifest mi ON mi.rejs = ri.numer
  LEFT JOIN rejs ro ON ro.skad  = p.nazwa LEFT JOIN manifest mo ON mo.rejs = ro.numer
  GROUP BY p.nazwa;
  ```
  Dla Kronos jest 12 wierszy przywozu (9 towarów rejsu 110 + 3 rejsy po jednym towarze) i 3 wiersze wywozu, co daje 36 kombinacji. Każda wartość jest wtedy liczona wielokrotnie. Dodatkowo dla Auberonu `SUM(mo.ilosc)` to NULL, więc cały bilans byłby NULL.
- **Alternatywa bez ryzyka powielenia:** dwa podzapytania skalarne.
  ```sql
  SELECT p.nazwa,
         (SELECT COALESCE(SUM(m.ilosc), 0) FROM rejs r JOIN manifest m ON m.rejs = r.numer WHERE r.dokad = p.nazwa)
       - (SELECT COALESCE(SUM(m.ilosc), 0) FROM rejs r JOIN manifest m ON m.rejs = r.numer WHERE r.skad  = p.nazwa) AS bilans
  FROM port p
  ORDER BY bilans DESC;
  ```

---

## Zadanie 3. Statki, które w co najmniej połowie rejsów wykorzystały co najwyżej połowę ładowności

**Pomysł:** agregacja **na dwóch poziomach**. Najpierw liczymy masę **każdego rejsu**, potem dla **każdego statku** liczymy, ile rejsów było „słabo załadowanych”.

```sql
WITH ladunek AS (
    SELECT r.numer, r.statek, COALESCE(SUM(m.ilosc), 0) AS masa
    FROM rejs r
    LEFT JOIN manifest m ON m.rejs = r.numer
    GROUP BY r.numer, r.statek
)
SELECT s.nazwa
FROM statek s
JOIN ladunek l ON l.statek = s.nazwa
GROUP BY s.nazwa, s.ladownosc
HAVING 2 * COUNT(CASE WHEN 2 * l.masa <= s.ladownosc THEN 1 END) >= COUNT(*)
ORDER BY SUM(l.masa) DESC;
```

**Wynik:**

| NAZWA |
|---|
| Eight Tenants of Bushido |
| Malaclypse |

**Analiza:**

| Statek | Ładowność | Rejsy (masa) | ≤ połowy | Spełnia? | Łączna masa |
|---|---:|---|---:|---|---:|
| Eight Tenants of Bushido | 400 | 111 (400), 333 (**200**) | 1 z 2 | ✔ | 600 |
| Malaclypse | 200 | 100 (**0**), 113 (200) | 1 z 2 | ✔ | 200 |
| Weeping Somnambulist | 100 | 110 (95), 220 (100), 440 (100) | 0 z 3 | ✘ | 295 |
| Perishable Harvest | 100 | 112, 222, 444 (po 100) | 0 z 3 | ✘ | 300 |

**Wyjaśnienie i wnioski:**
- **Najważniejsza pułapka: rejs bez manifestu.** Malaclypse przeszedł **tylko dzięki pustemu rejsowi 100** (masa 0 ≤ 100). Przy zwykłym `JOIN manifest` w CTE rejs 100 znika, Malaclypse ma wtedy jeden rejs (113, pełny) i odpada. Wynik zawiera wtedy tylko Eight Tenants of Bushido. Dlatego jest `LEFT JOIN` + `COALESCE(…, 0)`.
- **Dlaczego dwa poziomy?** Złączenie `statek – rejs – manifest` z jednym `GROUP BY statek` sprawiłoby, że `COUNT(*)` liczy **wiersze manifestu**, a nie rejsy. Rejs 110 z 9 towarami liczyłby się 9 razy. Masę trzeba najpierw zsumować per rejs.
- **Granice warunków:** rejs 333 ma masę **dokładnie** połowy ładowności (200 z 400) i „co najwyżej połowa” go obejmuje (`<=`). Podobnie 1 z 2 rejsów to „co najmniej połowa” (`>=`).
- **Porównania bez dzielenia:** `2 * masa <= ladownosc` zamiast `masa <= ladownosc / 2` i `2 * liczba_ok >= liczba_wszystkich` zamiast porównywania ułamków. To czytelne i odporne na problemy z dzieleniem całkowitym w innych bazach.
- **„Pomiń statki bez rejsów”** realizuje zwykły `JOIN` z `ladunek`. Gdyby wyjść od `statek LEFT JOIN ladunek`, statek bez rejsów miałby 0 ≥ 0, czyli **błędnie spełniałby warunek**.
- **Sortowanie po wyrażeniu, którego nie wypisujemy:** `ORDER BY SUM(l.masa) DESC` jest dozwolone w zapytaniu z `GROUP BY`, bo `ORDER BY` jest wykonywany po grupowaniu.
- Liczenie warunkowe przez `COUNT(CASE WHEN … THEN 1 END)`: `CASE` bez `ELSE` daje NULL, a `COUNT` pomija NULL-e.

---

## Zadanie 4. Rejsy, w których 3 najcięższe towary to co najwyżej połowa masy

**Pomysł:** w każdym rejsie numerujemy towary od najcięższego (`ROW_NUMBER`), obok liczymy masę całkowitą rejsu (`SUM … OVER`), a potem porównujemy sumę pierwszych trzech z połową całości.

```sql
WITH towary AS (                       -- scalenie ewentualnych powtórzeń towaru w rejsie
    SELECT rejs, towar, SUM(ilosc) AS masa
    FROM manifest
    GROUP BY rejs, towar
),
ranking AS (
    SELECT rejs, masa,
           ROW_NUMBER() OVER (PARTITION BY rejs ORDER BY masa DESC) AS nr,
           SUM(masa)    OVER (PARTITION BY rejs)                    AS calosc
    FROM towary
)
SELECT COUNT(*) AS liczba_rejsow
FROM (
    SELECT rejs
    FROM ranking
    WHERE nr <= 3
    GROUP BY rejs, calosc
    HAVING 2 * SUM(masa) <= calosc
);
```

**Wynik: 1** (rejs 110).

**Analiza:**
- Rejs 110: masy 20, 10, 10, 10, 10, 10, 10, 10, 5, czyli razem **95**. Trzy największe to 20 + 10 + 10 = **40**, a 40 ≤ 47,5, więc ✔.
- Pozostałe rejsy przewożą **jeden** towar. „Trzy największe” to wtedy cały ładunek, a 100% > 50%, więc ✘.

**Wyjaśnienie i wnioski:**
- **`ROW_NUMBER`, a nie `RANK` ani `DENSE_RANK`!** W rejsie 110 aż 7 towarów ma masę 10.
  - `ROW_NUMBER` numeruje 1, 2, 3, 4, …, więc bierze dokładnie 3 towary. Które dwie „dziesiątki” wybierze, jest nieokreślone, ale **suma jest zawsze ta sama** (40), więc wynik jest deterministyczny.
  - `RANK` dałby 20 → 1, a wszystkim dziesiątkom → 2. Warunek `nr <= 3` objąłby wtedy **8 towarów** o sumie 90 > 47,5 i rejs by odpadł. **Wynik byłby 0, czyli błędny.**
  - `DENSE_RANK` jest jeszcze gorszy: 20 → 1, 10 → 2, 5 → 3, więc `nr <= 3` obejmuje **wszystkie 9 towarów** (95 z 95).
- **`WHERE nr <= 3` w zapytaniu zewnętrznym:** `nr` to wynik funkcji okienkowej, więc filtr musi być poziom wyżej. `calosc` liczymy w tym samym kroku co `nr`, czyli **przed** odfiltrowaniem. Dlatego jest to masa wszystkich towarów, a nie tylko trzech.
- **`calosc` w `GROUP BY`:** jest stała w obrębie rejsu, a dzięki temu można jej użyć w `HAVING`.
- **Scalanie powtórzeń (`towary`):** `manifest` nie ma klucza, więc „ziemniaki 10” i „ziemniaki 10” w dwóch wierszach to jeden towar o masie 20. Na tych danych nic to nie zmienia, ale chroni przed błędem.
- **Przypadki brzegowe do skomentowania na kolokwium:**
  - Rejs 100 (bez manifestu) nie występuje w `manifest`, więc się nie liczy. Gdyby wyjść od `rejs LEFT JOIN`, dostałby 0 ≤ 0 i wynik wyniósłby 2. Rejs bez towarów nie ma jednak „3 towarów”, więc pominięcie jest rozsądne.
  - Rejs z 1–2 towarami nie spełni warunku (chyba że masy są zerowe). Jeśli chcemy wymagać co najmniej 3 towarów, wystarczy dodać `HAVING … AND COUNT(*) = 3`. Wynik dalej wynosi 1.

---

## Zadanie 5. Rozprzestrzenianie się wirusa z rejsu 111

**Reguły:**
- zainfekowany rejs infekuje **port docelowy** w chwili `koniec`,
- zainfekowany port infekuje rejsy wyruszające z niego **ściśle później** (`poczatek > czas_infekcji_portu`).

**Pomysł:** rekurencja po rejsach. Zaczynamy od rejsu 111, a w każdym kroku dokładamy rejsy, które ruszają z portu docelowego zainfekowanego rejsu po jego przybyciu. Czas infekcji portu to **najwcześniejsze** przybycie zainfekowanego rejsu.

```sql
WITH inf (numer, dokad, koniec) AS (
    SELECT numer, dokad, koniec
    FROM rejs
    WHERE numer = 111
  UNION ALL
    SELECT r.numer, r.dokad, r.koniec
    FROM rejs r
    JOIN inf ON r.skad = inf.dokad AND r.poczatek > inf.koniec
)
SELECT dokad AS port, MIN(koniec) AS zainfekowany
FROM inf
GROUP BY dokad
ORDER BY zainfekowany;
```

Ta sama logika przez `CONNECT BY`:
```sql
SELECT dokad AS port, MIN(koniec) AS zainfekowany
FROM rejs
START WITH numer = 111
CONNECT BY PRIOR dokad = skad AND poczatek > PRIOR koniec
GROUP BY dokad
ORDER BY zainfekowany;
```

**Wynik:**

| PORT | ZAINFEKOWANY |
|---|---:|
| Kronos    | 2000 |
| Bara Gaon | 2101 |
| Laconia   | 2200 |
| Auberon   | 2202 |

**Przebieg epidemii:**
1. Rejs **111** (Laconia → Kronos) dociera do **Kronos w chwili 2000**.
2. Z Kronos ruszają później niż 2000: **333** (2002) i **222** (2010). Rejs 220 ruszył w 1995, czyli **przed** infekcją, więc jest bezpieczny. Dzięki temu bezpieczne są też Ceres i rejs 440.
3. **222** dociera do **Bara Gaon w chwili 2101**. Stamtąd rusza **444** (2110 > 2101), a rejsy 100 i 112 ruszyły dawno wcześniej.
4. **444** dociera do **Laconii w chwili 2200**, a **333** do **Auberonu w chwili 2202**.
5. Z Laconii i Auberonu nic już później nie rusza. Koniec.

Porty niezainfekowane: **Ceres, Ganymede**.

**Wyjaśnienie i wnioski:**
- **Laconia nie jest zainfekowana w chwili 1900**, choć rejs 111 z niej wyrusza. Pojemnik rozszczelnił się *w czasie* rejsu, a infekcja trafia tylko do portu **docelowego**. Laconia zaraża się dopiero w 2200 przez rejs 444.
- **Dlaczego rekurencja się kończy (bez klauzuli `CYCLE`)?** W każdym kroku czas rośnie ściśle: `r.koniec > r.poczatek > inf.koniec`. Łańcuch rejsów nie może więc wrócić do tego samego rejsu i wiersz nigdy nie powtórzy przodka.
- **Dlaczego `MIN` poza rekurencją?** W części rekurencyjnej nie wolno agregować, więc nie da się tam utrzymywać „najwcześniejszego czasu portu”. Wyliczamy **wszystkie** łańcuchy zainfekowanych rejsów, a minimum bierzemy na końcu. Działa to, bo port jest zainfekowany w chwili najwcześniejszego przybycia jakiegokolwiek zainfekowanego rejsu, a rejs jest zainfekowany, jeśli rusza po **jakimkolwiek** takim przybyciu.
- **Duplikaty:** ten sam rejs może być osiągnięty kilkoma łańcuchami. Na wynik to nie wpływa (`MIN`), ale w dużym grafie liczba łańcuchów może rosnąć bardzo szybko.
- **Ostre nierówności mają znaczenie:** gdyby rejs 220 ruszał w chwili 2000 (równo z przybyciem 111), to według reguły „ściśle późniejsze” nadal byłby bezpieczny.

---

## Zadanie 6 (*). Który rejs mógł być źródłem epidemii?

**Fakty:**
- Zakażenia wykryto w rejsach **222** (przybycie do Bara Gaon o 2101), **333** (do Auberonu o 2202) i **444** (do Laconii o 2200).
- W tych trzech portach kontroluje się **każdą** przybywającą załogę i **wcześniej nie wykryto** przypadków. Żaden zainfekowany rejs nie mógł więc dotrzeć do tych portów przed wykrytymi rejsami.
- Źródło to jeden rejs, a epidemia rozwija się według reguł z zadania 5.

**Warunki dla kandydata na źródło S:** po puszczeniu epidemii z S (jak w zadaniu 5):
1. rejsy 222, 333 i 444 **są zainfekowane**,
2. **żaden** zainfekowany rejs nie dociera do Bara Gaon, Auberonu ani Laconii **wcześniej** niż wykryty rejs do tego samego portu.

**Pomysł:** puszczamy rekurencję **jednocześnie ze wszystkich rejsów**, niosąc numer źródła, a potem sprawdzamy oba warunki dla każdego źródła.

```sql
WITH inf (zrodlo, numer, dokad, koniec) AS (
    SELECT numer, numer, dokad, koniec          -- każdy rejs jest potencjalnym źródłem
    FROM rejs
  UNION ALL
    SELECT inf.zrodlo, r.numer, r.dokad, r.koniec
    FROM rejs r
    JOIN inf ON r.skad = inf.dokad AND r.poczatek > inf.koniec
),
zarazone AS (
    SELECT DISTINCT zrodlo, numer, dokad, koniec FROM inf
),
wykryte AS (
    SELECT numer, dokad, koniec FROM rejs WHERE numer IN (222, 333, 444)
)
SELECT r.numer AS mozliwe_zrodlo
FROM rejs r
WHERE -- warunek 1: wszystkie trzy wykryte rejsy są zainfekowane
      (SELECT COUNT(*) FROM zarazone z
        WHERE z.zrodlo = r.numer AND z.numer IN (222, 333, 444)) = 3
  -- warunek 2: nikt zainfekowany nie dotarł do kontrolowanego portu wcześniej
  AND NOT EXISTS (SELECT 1
                  FROM zarazone z
                  JOIN wykryte w ON z.dokad = w.dokad AND z.koniec < w.koniec
                  WHERE z.zrodlo = r.numer)
ORDER BY r.numer;
```

Wersja z `CONNECT BY` dla części rekurencyjnej (brak `START WITH` oznacza, że każdy rejs jest korzeniem):
```sql
SELECT DISTINCT CONNECT_BY_ROOT numer AS zrodlo, numer, dokad, koniec
FROM rejs
CONNECT BY PRIOR dokad = skad AND poczatek > PRIOR koniec;
```

**Wynik: rejsy 111 i 112.**

**Analiza: zasięg epidemii z każdego rejsu:**

| Źródło | Zainfekowane rejsy | 222, 333, 444? | Wcześniejsze przybycie do portu kontrolowanego? | Wynik |
|---:|---|---|---|---|
| 100 | 100 | ✘ | (100 dociera do Auberonu o 1700) | ✘ |
| 110 | 110, 220, 222, 333, 440, 444 | ✔ | **440 → Auberon o 2199 < 2202** | ✘ |
| **111** | 111, 222, 333, 444 | ✔ | brak | **✔** |
| **112** | 112, 222, 333, 444 | ✔ | brak | **✔** |
| 113 | 113, 222, 444 | ✘ (brak 333) | – | ✘ |
| 220 | 220, 440 | ✘ | – | ✘ |
| 222 | 222, 444 | ✘ | – | ✘ |
| 333 | 333 | ✘ | – | ✘ |
| 440 | 440 | ✘ | – | ✘ |
| 444 | 444 | ✘ | – | ✘ |

**Rozumowanie „na piechotę” (dobre do uzasadnienia na kolokwium):**
- Rejsy 333 i 222 wyruszają z **Kronos** o 2002 i 2010. Żeby oba były zainfekowane, Kronos musi zostać zarażony **przed 2002**. Do Kronos przed 2002 docierają tylko rejsy **110** (1990), **111** (2000) i **112** (2001). Rejs **113** przybywa o 2003, czyli za późno dla 333, i dlatego odpada.
- 444 wyrusza z Bara Gaon o 2110, a Bara Gaon zaraża się przez 222 o 2101. Ten warunek spełnia się sam.
- Rejsy 110, 111 i 112 wyruszają z Ganymede, Laconii i Bara Gaon przed 1910. Do tych portów nic wcześniej nie przybywa, więc **nie da się ich zarazić pośrednio**. Źródłem musi być jeden z nich bezpośrednio.
- **110 odpada przez kontrolę sanitarną.** Kronos zaraża się wtedy już o 1990, więc zaraża też rejs **220** (rusza o 1995). Ten zaraża Ceres (2100), a z Ceres rusza **440** (2101), który dociera do **Auberonu o 2199**, czyli **przed** wykrytym rejsem 333 (2202). Przypadek zostałby wykryty wcześniej, co jest sprzeczne z treścią zadania.
- **111 i 112** docierają do Kronos o 2000 i 2001, czyli **po** odpłynięciu rejsu 220 (1995). Epidemia omija więc Ceres i rejs 440, a do kontrolowanych portów docierają tylko 222, 333 i 444.

**Wyjaśnienie i wnioski:**
- **Wiele źródeł naraz:** zamiast uruchamiać rekurencję osobno dla każdego kandydata, startujemy ze wszystkich rejsów i **niesiemy kolumnę `zrodlo`**. To odpowiednik `CONNECT_BY_ROOT`, a ten sam wzorzec był w lekcji 4 przy sumach pensji poddrzew.
- **Kluczowy jest warunek 2 (kontrola sanitarna)**, a nie tylko to, czy rejsy są zainfekowane. Bez niego rejs 110 też byłby w wyniku.
- **Interpretacja „wcześniej”:** porównujemy z czasem wykrycia **w tym samym porcie** (`z.dokad = w.dokad AND z.koniec < w.koniec`). Ostrzejsza interpretacja, że do kontrolowanych portów nie dotarł żaden zainfekowany rejs poza 222, 333 i 444, daje **ten sam wynik**. W scenariuszu 110 rejs 440 łamie obie wersje.
- **`DISTINCT` w `zarazone`** usuwa powtórzenia z różnych łańcuchów. W części rekurencyjnej `DISTINCT` jest niedozwolony, ale w zwykłym CTE już tak.
- **Ostre nierówności ponownie decydują:** różnica 2001 vs 2002 (112 vs 333) przesądza o tym, że 112 jest kandydatem, a różnica 2003 vs 2002 (113 vs 333) o tym, że 113 nie jest.

---

## Najważniejsze wnioski z kolokwium

1. **Sprawdź dane przed pisaniem zapytań.** Rejs bez manifestu (100) zmienia wynik zadania 3, a 7 równych mas w rejsie 110 zmienia wynik zadania 4 przy złej funkcji rankingowej.
2. **`LEFT JOIN` + `COALESCE`, gdy „brak” ma znaczyć 0** (porty bez ruchu, rejsy bez ładunku). Zwykły `JOIN` po cichu gubi wiersze.
3. **Najpierw agreguj na właściwym poziomie, potem łącz lub agreguj dalej.** Złączenie kilku relacji „jeden do wielu” naraz mnoży wiersze (zadania 2 i 3).
4. **Dwie role tej samej kolumny (skąd / dokąd) zapisuj przez `UNION ALL` ze znakiem**, a nie przez dwa złączenia naraz.
5. **„Poprzedni / następny w obrębie grupy” to `LAG`/`LEAD` z `PARTITION BY`.** Bez funkcji okienkowych potrzebny jest self-join z `NOT EXISTS` („nic pomiędzy”).
6. **„Top N w grupie” to `ROW_NUMBER`.** `RANK`/`DENSE_RANK` przy remisach biorą więcej niż N wierszy.
7. **Funkcje okienkowe filtruje się w zapytaniu zewnętrznym.** Wartości z `OVER` (np. `calosc`) są liczone przed tym filtrem.
8. **Porównania „połowa” zapisuj przez mnożenie** (`2 * x <= y`) i pilnuj granic (`<=` / `>=`).
9. **Rekurencja w czasie kończy się sama, jeśli czas ściśle rośnie.** Nie trzeba wtedy `CYCLE` ani licznika kroków.
10. **Agregacji (np. `MIN`) nie ma w części rekurencyjnej.** Wyliczamy wszystkie ścieżki, a agregujemy na końcu.
11. **Rekurencja z wielu źródeł:** wystartuj ze wszystkich wierszy i nieś identyfikator źródła (`zrodlo` / `CONNECT_BY_ROOT`).
12. **Zadania „detektywistyczne” (6) rozbijaj na jawne warunki** („musi być zainfekowane”, „nie może być wcześniejszego przypadku”) i każdy zapisuj osobno: `COUNT(...) = 3`, `NOT EXISTS (...)`.
13. **Ostre nierówności (`>` vs `>=`) przy czasach bardzo blisko siebie (2000–2003) decydują o wyniku.** Warto je sprawdzić na konkretnych liczbach.
