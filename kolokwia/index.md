---
title: Kolokwia
nav_order: 6
has_children: true
has_toc: false
---

# Kolokwia

Rozwiązane kolokwia z wynikami, wyjaśnieniami i omówieniem pułapek. Każde łączy materiał z kilku lekcji. Kolokwia z lat 2011/12–2019/20 pochodzą ze [strony kursu](https://www.mimuw.edu.pl/~fmurlak/bd/); rozwiązania zostały sprawdzone przez wykonanie zapytań (w PostgreSQL, zapisane w składni Oracle) i zawierają uwagi do rozwiązań wzorcowych.

| Kolokwium | Zakres |
|---|---|
| [Rejsy](rejsy.html) | `LAG`, `UNION ALL` + `GROUP BY`, agregacja dwupoziomowa, `ROW_NUMBER`, rekurencja w czasie, rekurencja z wielu źródeł |
| [2019/20 A: Harmonogram](2019-a-harmonogram.html) | `LEFT JOIN` + `COUNT(kol)`, `GROUP BY`/`HAVING` na datach, nakładające się przedziały (`SUM … OVER`), `NOT EXISTS` + liczenie warunkowe, domknięcie przechodnie (`WITH` / `CONNECT BY`), najdłuższa ścieżka |
| [2019/20 B: Zbiorniki i przepływy](2019-b-hydro.html) | `LEFT JOIN` + `COUNT(DISTINCT)`, arytmetyka dat w `HAVING`, maksimum nachodzących przedziałów (`SUM … OVER`), „wyłącznie” przez `NOT EXISTS`, domknięcie przechodnie z `CYCLE` / `NOCYCLE`, najdłuższa ścieżka ważona |
| [2018/19 A: Zoo](2018-a-zoo.html) | `EXISTS` vs `ALL`, `DISTINCT` na tabeli bez klucza, podział „po równo” (`COUNT(*) OVER`), liczenie warunkowe, `HAVING COUNT(DISTINCT …) = 1`, warunek w `ON`, top-N w grupie (`ROW_NUMBER`), `ADD_MONTHS` |
| [2018/19 B: Kontrakty](2018-b-kontrakty.html) | złączenie po (kraj, towar) + `COUNT(DISTINCT)`, self-join „w obie strony”, `LEFT JOIN` z warunkiem w `ON` + `COALESCE`, maksimum z remisami (`RANK` / `MAX`), „następny na liście”, `UNION ALL` ze znakiem |
| [2017/18: Fokarium](2017-fokarium.html) | `NVL(SUM(…), 0)`, `LEFT JOIN` + `GROUP BY`/`HAVING`, agregacja dwupoziomowa, maksimum przez `MAX`/`RANK`/`>= ALL`, `SUM … OVER`, anti-join, równość zbiorów przez `MINUS` |
| [2016/17 A: Dieta](2016-a-dieta.html) | `SUM(a*b)` + `GROUP BY`, `LEFT JOIN` z warunkiem w `ON` + `COALESCE`, self-join z `a < b` + `HAVING`, argmin/argmax (`MIN`/`MAX`, `RANK() OVER`), `EXISTS`, agregacja dwupoziomowa |
| [2016/17 B: Producenci](2016-b-producenci.html) | anti-join (`NOT EXISTS` / `MINUS`), `UNION ALL` + `GROUP BY`, równość zbiorów (podwójne `NOT EXISTS`), self-join na CTE, „dla każdego” przez `NOT EXISTS`, porównanie ilorazów bez dzielenia |
| [2015/16: Wybory](2015-wybory.html) | `COUNT(DISTINCT)`, `LEFT JOIN` + `NVL(SUM)`, brakujące pary (`NOT EXISTS` / `MINUS`), agregacja dwupoziomowa, `SUM … OVER` + `NULLIF`, `RANK()` |
| [2014/15: Szachy](2014-szachy.html) | `LEFT JOIN` z `OR` w `ON`, `CASE` zwycięzca/pokonany, `AVG` w `HAVING`, `NOT EXISTS`, top N z remisami (`RANK`, `FETCH FIRST … WITH TIES`, pułapka `ROWNUM`), `CONNECT BY LEVEL` dla pustych miesięcy |
| [2013/14 B: Targ](2013-b-targ.html) | `LEFT JOIN` + `COALESCE`, `COUNT(DISTINCT)` w `HAVING`, `UNION ALL` dwóch ról + `GROUP BY`, dzielenie relacyjne (podwójne `NOT EXISTS`), ranking `CUME_DIST`/`RANK` z remisami |
| [2012/13: Naukowcy](2012-naukowcy.html) | self-join `LEFT JOIN` + `AVG`/`SUM`/`NVL`, `COUNT(kol)` vs `COUNT(*)`, `NOT EXISTS` („wszyscy”), `WHERE` vs `HAVING`, `COUNT(CASE …)`, `ROW_NUMBER()` |
| [2011/12: Rodzice](2011-rodzice.html) | self-join z `LEFT JOIN` i `NULLS LAST`, podwójny self-join + `GREATEST`, `NOT EXISTS` (pułapka `NOT IN`), `MIN`/`MAX` z remisami, `ROW_NUMBER` w partycjach, „najbliższy poprzedni” |
