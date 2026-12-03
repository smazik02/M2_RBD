# Przygotowanie środowiska

## 23

```yaml
server:
  workers: 2
service:
  type: LoadBalancer
  port: 5435
coordinator:
  jvm:
    maxHeapSize: "2G"
worker:
  jvm:
    maxHeapSize: "2G"
catalogs:
  tpch: |
    connector.name=tpch
    tpch.splits-per-node=4
  pgsql-rbd1: |
    connector.name=postgresql
    connection-url=jdbc:postgresql://pgsql-rbd1-lb:5432/postgres
    connection-user=postgres
    connection-password=rbd1
  pgsql-rbd2: |
    connector.name=postgresql
    connection-url=jdbc:postgresql://pgsql-rbd2-lb:5432/postgres
    connection-user=postgres
    connection-password=rbd2
  mysql-rbd1: |
    connector.name=mysql
    connection-url=jdbc:mysql://mysql-rbd1-lb:3306
    connection-user=root
    connection-password=rbd1
```

```
trino> SHOW CATALOGS;
  Catalog
------------
 mysql-rbd1
 pgsql-rbd1
 pgsql-rbd2
 system
 tpcds
 tpch
(6 rows)

Query 20261126_203102_00000_3s8i8, FINISHED, 2 nodes
Splits: 36 total, 36 done (100.00%)
0.81 [0 rows, 224B] [0 rows/s, 276B/s]
```

# Federacja heterogenicznych baz danych

## 4

Trino
```
trino> DESCRIBE tpch.tiny.customer;
   Column   |     Type     | Extra | Comment
------------+--------------+-------+---------
 custkey    | bigint       |       |
 name       | varchar(25)  |       |
 address    | varchar(40)  |       |
 nationkey  | bigint       |       |
 phone      | varchar(15)  |       |
 acctbal    | double       |       |
 mktsegment | varchar(10)  |       |
 comment    | varchar(117) |       |
(8 rows)

trino> DESCRIBE "mysql-rbd1".rbd.customer;
   Column   |     Type     | Extra | Comment
------------+--------------+-------+---------
 custkey    | bigint       |       |
 name       | varchar(255) |       |
 address    | varchar(255) |       |
 nationkey  | bigint       |       |
 phone      | varchar(255) |       |
 acctbal    | double       |       |
 mktsegment | varchar(255) |       |
 comment    | varchar(255) |       |
(8 rows)
```

MySQL
```
mysql> DESCRIBE customer;
+------------+----------+------+-----+---------+-------+
| Field      | Type     | Null | Key | Default | Extra |
+------------+----------+------+-----+---------+-------+
| custkey    | bigint   | YES  |     | NULL    |       |
| name       | tinytext | YES  |     | NULL    |       |
| address    | tinytext | YES  |     | NULL    |       |
| nationkey  | bigint   | YES  |     | NULL    |       |
| phone      | tinytext | YES  |     | NULL    |       |
| acctbal    | double   | YES  |     | NULL    |       |
| mktsegment | tinytext | YES  |     | NULL    |       |
| comment    | tinytext | YES  |     | NULL    |       |
+------------+----------+------+-----+---------+-------+
8 rows in set (0.01 sec)
```

Trino
```
trino> DESCRIBE tpch.tiny.nation;
  Column   |     Type     | Extra | Comment
-----------+--------------+-------+---------
 nationkey | bigint       |       |
 name      | varchar(25)  |       |
 regionkey | bigint       |       |
 comment   | varchar(152) |       |
(4 rows)

trino> DESCRIBE "pgsql-rbd1".public.nation;
  Column   |     Type     | Extra | Comment
-----------+--------------+-------+---------
 nationkey | bigint       |       |
 name      | varchar(25)  |       |
 regionkey | bigint       |       |
 comment   | varchar(152) |       |
(4 rows)
```

Postgres
```
postgres=# \d nation
                        Table "public.nation"
  Column   |          Type          | Collation | Nullable | Default
-----------+------------------------+-----------+----------+---------
 nationkey | bigint                 |           |          |
 name      | character varying(25)  |           |          |
 regionkey | bigint                 |           |          |
 comment   | character varying(152) |           |          |
 ```

W przypadku Postgresa dane są odzworowane 1:1 bezstratnie a Trino widzi je identycznie jak w źródle.

W przypadku MySQL jednak typy znakowe zostały poszerzone z określonej długości do typu tinytext który ma ograniczoną długość do 255 znaków (co pokazuje Trino w `DESCRIBE "mysql-rbd1".rbd.customer;`)

Odwzorowanie typów jest istotnym problemem w systemach wielobazowych. Wynika to z tego że każda baza danych oferuje różne rodzaje typów z różną długością, precyzją, reprezentacją czy semantyką. Może to powodować problemy z wydajnością (np. gdy jeden typ da się indeksować a inny nie), konwersją (gdy typ jednej bazy danych nie da się łatwo skonwertować do typu innej bazy danych, albo konwersja prowadzi do utraty danych czy ograniczeń), itp.

## 6

```sql
SELECT
    n.name as name,
    SUM(o.totalprice) as total_price
FROM "pgsql-rbd1".public.nation n
JOIN "mysql-rbd1".rbd.customer c ON n.nationkey = c.nationkey
JOIN "mysql-rbd1".rbd.orders o ON c.custkey = o.custkey
GROUP BY n.name
ORDER BY total_price DESC;
```

```
name      |     total_price
----------------+----------------------
CANADA         |  1.096180392599999E8
EGYPT          | 1.0641012037999997E8
IRAN           | 1.0423794776000004E8
BRAZIL         |  9.820285418999998E7
ALGERIA        |        9.742127473E7
SAUDI ARABIA   |  9.443601178999996E7
ROMANIA        |   9.32535082099998E7
INDONESIA      |  9.252017931999998E7
JAPAN          |  9.186598715999998E7
UNITED KINGDOM |  9.028128200000015E7
MOROCCO        |  9.013037661999997E7
MOZAMBIQUE     |  8.999072392999996E7
VIETNAM        |  8.802961299000001E7
KENYA          |  8.429489533999994E7
ETHIOPIA       |        8.329939984E7
JORDAN         |  8.285502058000003E7
IRAQ           |        8.139912673E7
GERMANY        |  7.762028428000003E7
INDIA          |  7.543803921000002E7
ARGENTINA      |  7.481880293999992E7
RUSSIA         |  7.132220541999999E7
PERU           | 6.5949541129999995E7
CHINA          |        6.516384589E7
UNITED STATES  | 6.5148808560000025E7
FRANCE         |  5.368894176000002E7
(25 rows)
```

# Przezroczystość fragmentacji

## 6

```
trino> EXPLAIN SELECT name FROM memory.rbd.customer_vp WHERE nationkey = 20;
                                                             Query Plan
-------------------------------------------------------------------------------------------------------------------------------------
 Trino version: 484
 Fragment 0 [SOURCE]
     Output layout: [name_14]
     Output partitioning: SINGLE []
     Output[columnNames = [name]]
     │   Layout: [name_14:varchar(255)]
     │   Estimates: {rows: ? (?), cpu: 0, memory: 0B, network: 0B}
     │   name := name_14
     └─ TableScan[table = mysql-rbd1:rbd.customer_f2 rbd.customer_f2 constraint on [nationkey] columns=[name:varchar(255):TINYTEXT]]
            Layout: [name_14:varchar(255)]
            Estimates: {rows: ? (?), cpu: ?, memory: 0B, network: 0B}
            name_14 := name:varchar(255):TINYTEXT


(1 row)
```

Zapytanie wymaga teraz tylko jednego fragmentu. Wynika to z tego że Trino zna predykat definiujący podział danych we fragmentach, więc wie do którego kierować zapytanie. Robi to poprzez wprowadzenie warunku zapytania do obu gałęzi operatora `UNION ALL`. Tam gdzie jest sprzeczność fragment jest pomijany, a tam gdzie jej nie ma warunki są upraszczane i przekazane bezpośrednio. Etap ten nazywa się lokalizacją danych (lub też eliminacja fragmentów gdy mówimy o konkretnym mechanizmie).

## 7

```sql
CREATE TABLE "pgsql-rbd2".public.customer_v1
    AS SELECT custkey, name, nationkey FROM tpch.tiny.customer;

CREATE TABLE "mysql-rbd1".rbd.customer_v2
    AS SELECT custkey, address, phone, acctbal FROM tpch.tiny.customer;

CREATE VIEW memory.rbd.customer_vt AS
SELECT
    c1.custkey as custkey,
    c1.name as name,
    c2.address as address,
    c1.nationkey as nationkey,
    c2.phone as phone,
    c2.acctbal as acctbal
FROM "pgsql-rbd2".public.customer_v1 c1
JOIN "mysql-rbd1".rbd.customer_v2 c2 ON c1.custkey = c2.custkey;
```

```
trino> EXPLAIN SELECT name, nationkey FROM memory.rbd.customer_vt;
                                                                     Query Plan
----------------------------------------------------------------------------------------------------------------------------------------------------
 Trino version: 484
 Fragment 0 [SOURCE]
     Output layout: [name, nationkey]
     Output partitioning: SINGLE []
     Output[columnNames = [name, nationkey]]
     │   Layout: [name:varchar(25), nationkey:bigint]
     │   Estimates: {rows: ? (?), cpu: 0, memory: 0B, network: 0B}
     └─ InnerJoin[criteria = (custkey = custkey_0), distribution = REPLICATED]
        │   Layout: [name:varchar(25), nationkey:bigint]
        │   Estimates: {rows: ? (?), cpu: ?, memory: 26.37kB, network: 0B}
        │   Distribution: REPLICATED
        │   dynamicFilterAssignments = {custkey_0 -> #df_204}
        ├─ ScanFilter[table = pgsql-rbd2:public.customer_v1 postgres.public.customer_v1, dynamicFilters = {custkey = #df_204}]
        │      Layout: [custkey:bigint, name:varchar(25), nationkey:bigint]
        │      Estimates: {rows: 1500 (61.52kB), cpu: 61.52k, memory: 0B, network: 0B}/{rows: 1500 (61.52kB), cpu: 61.52k, memory: 0B, network: 0B}
        │      custkey := custkey:bigint:int8
        │      name := name:varchar(25):varchar
        │      nationkey := nationkey:bigint:int8
        └─ LocalExchange[partitioning = SINGLE]
           │   Layout: [custkey_0:bigint]
           │   Estimates: {rows: 1500 (13.18kB), cpu: 0, memory: 0B, network: 0B}
           └─ RemoteSource[sourceFragmentIds = [1]]
                  Layout: [custkey_0:bigint]

 Fragment 1 [SOURCE]
     Output layout: [custkey_0]
     Output partitioning: BROADCAST []
     TableScan[table = mysql-rbd1:rbd.customer_v2 rbd.customer_v2 columns=[custkey:bigint:BIGINT]]
         Layout: [custkey_0:bigint]
         Estimates: {rows: 1500 (13.18kB), cpu: 13.18k, memory: 0B, network: 0B}
         custkey_0 := custkey:bigint:BIGINT


(1 row)
```

Mimo że żądanie kolumn name i nationkay znajduje się tylko w bazie `rbd2`, zapytanie musi odwołać się do obu, stąd 2 fragmenty. Wynika to z tego, że perspektywa `customer_vt` łączy oba fragmenty za pomocą `INNER JOIN` po `custkey`. Trino nie może wyeliminować tego złączenia w zapytaniach, bo nie ma żadnego wymuszania spójności danych więzami (`PRIMARY KEY`/`FOREIGN KEY`), więc nie ma gwarancji że każdy rekord z `rbd2` ma odpowiednik w `mysql` (a `INNER JOIN` musi odfiltrować te bez odpowiednika).

# Przepychanie operacji do źródeł danych

## 6

```
trino> EXPLAIN SELECT nationkey, name FROM "pgsql-rbd1".public.nation ORDER BY nationkey LIMIT 5;
                                                                                          Query Plan
----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
 Trino version: 484
 Fragment 0 [SOURCE]
     Output layout: [nationkey, name]
     Output partitioning: SINGLE []
     Output[columnNames = [nationkey, name]]
     │   Layout: [nationkey:bigint, name:varchar(25)]
     │   Estimates: {rows: 5 (320B), cpu: 0, memory: 0B, network: 0B}
     └─ TableScan[table = pgsql-rbd1:public.nation postgres.public.nation sortOrder=[nationkey:bigint:int8 ASC NULLS LAST] limit=5 columns=[nationkey:bigint:int8, name:varchar(25):varchar]]
            Layout: [nationkey:bigint, name:varchar(25)]
            Estimates: {rows: 5 (320B), cpu: 320, memory: 0B, network: 0B}
            name := name:varchar(25):varchar
            nationkey := nationkey:bigint:int8


(1 row)
```

```
2026-12-03 19:12:42.250 UTC [250] LOG:  execute <unnamed>/C_1: SELECT "nationkey", "name" FROM "postgres"."public"."nation" ORDER BY "nationkey"  ASC NULLS LAST LIMIT 5
```

Operacja sortowania z ograniczeniem też jest przepychana do bazy Postgres.

# Statystyki i przepychanie połączeń

## 4

Trino wybrało tabelę customer w bazie MySQL jako stronę budującą, mimo że jest to większa tabela (ok. 1480 wierszy), za to mniejsza przefiltrowana tabela nation trafiła na stronę próbkującą. Wynika to z tego że Trino nie ma aktualnych statystyk dla tej tabeli w bazie Postgres i optymalizator nie zna szacowanej liczby wierszy zarówno przed jak i po przefiltrowaniu, w związku z czym podjął suboptymalną decyzję o kolejności złączenia.

## 6

```
trino> EXPLAIN SELECT count(*)
    -> FROM "pgsql-rbd1".public.nation n JOIN "mysql-rbd1".rbd.customer c
    ->     ON n.nationkey = c.nationkey
    -> WHERE n.name = 'FRANCE';
                                                                     Query Plan
----------------------------------------------------------------------------------------------------------------------------------------------------
 Trino version: 484
 Fragment 0 [SINGLE]
     Output layout: [count]
     Output partitioning: SINGLE []
     Output[columnNames = [_col0]]
     │   Layout: [count:bigint]
     │   Estimates: {rows: 1 (9B), cpu: 0, memory: 0B, network: 0B}
     │   _col0 := count
     └─ Aggregate[type = FINAL]
        │   Layout: [count:bigint]
        │   Estimates: {rows: 1 (9B), cpu: ?, memory: 9B, network: 0B}
        │   count := count(count_3)
        └─ LocalExchange[partitioning = SINGLE]
           │   Layout: [count_3:bigint]
           │   Estimates: {rows: ? (?), cpu: 0, memory: 0B, network: 0B}
           └─ RemoteSource[sourceFragmentIds = [1]]
                  Layout: [count_3:bigint]

 Fragment 1 [SOURCE]
     Output layout: [count_3]
     Output partitioning: SINGLE []
     Aggregate[type = PARTIAL]
     │   Layout: [count_3:bigint]
     │   count_3 := count(*)
     └─ InnerJoin[criteria = (nationkey_1 = nationkey), distribution = REPLICATED]
        │   Layout: []
        │   Estimates: {rows: ? (0B), cpu: 13.03k, memory: 18B, network: 0B}
        │   Distribution: REPLICATED
        │   dynamicFilterAssignments = {nationkey -> #df_294}
        ├─ ScanFilter[table = mysql-rbd1:rbd.customer rbd.customer columns=[nationkey:bigint:BIGINT], dynamicFilters = {nationkey_1 = #df_294}]
        │      Layout: [nationkey_1:bigint]
        │      Estimates: {rows: 1480 (13.01kB), cpu: 13.01k, memory: 0B, network: 0B}/{rows: 1480 (13.01kB), cpu: 13.01k, memory: 0B, network: 0B}
        │      nationkey_1 := nationkey:bigint:BIGINT
        └─ LocalExchange[partitioning = SINGLE]
           │   Layout: [nationkey:bigint]
           │   Estimates: {rows: 1 (9B), cpu: 0, memory: 0B, network: 0B}
           └─ RemoteSource[sourceFragmentIds = [2]]
                  Layout: [nationkey:bigint]

 Fragment 2 [SOURCE]
     Output layout: [nationkey]
     Output partitioning: BROADCAST []
     TableScan[table = pgsql-rbd1:public.nation postgres.public.nation constraint on [name] columns=[nationkey:bigint:int8]]
         Layout: [nationkey:bigint]
         Estimates: {rows: 1 (9B), cpu: 9, memory: 0B, network: 0B}
         nationkey := nationkey:bigint:int8


(1 row)
```

Teraz mając statystyki tabeli nation (`Estimates: {rows: 1 (9B)}`), optymalizator odwrócił kolejność złączenia, bo wie że to tabela nation jest mniejsza (1 wiersz po przefiltrowaniu) i została stroną budującą, a większa tabela customer została stroną próbkującą. Wynikiem jest znaczna redukcja zużycia pamięci na tablicę haszową operatora InnerJoin, a filtr po NationKey może być przekazany bezpośrednio do bazy MySQL.

## 8

Włączone przepychanie
```
2026-12-03 19:27:20.392 UTC [296] LOG:  execute <unnamed>/C_1: SELECT "totalprice_1", "name_3" FROM (SELECT "custkey_0", "totalprice_1", "custkey_2", "name_3" FROM (SELECT "custkey" AS "custkey_0", "totalprice" AS "totalprice_1" FROM (SELECT "custkey", "totalprice" FROM "postgres"."public"."orders") l) l INNER JOIN (SELECT "custkey" AS "custkey_2", "name" AS "name_3" FROM (SELECT "custkey", "name" FROM "postgres"."public"."customer" WHERE "nationkey" = $1) r) r ON (("custkey_0") = ("custkey_2"))) o
```

Wyłączone przepychanie
```
-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
 Trino version: 484
 Fragment 0 [SOURCE]
     Output layout: [name, totalprice]
     Output partitioning: SINGLE []
     Output[columnNames = [name, totalprice]]
     │   Layout: [name:varchar(25), totalprice:double]
     │   Estimates: {rows: 900 (29.00kB), cpu: 0, memory: 0B, network: 0B}
     └─ InnerJoin[criteria = (custkey_0 = custkey), distribution = REPLICATED]
        │   Layout: [totalprice:double, name:varchar(25)]
        │   Estimates: {rows: 900 (29.00kB), cpu: 298.48k, memory: 3.87kB, network: 0B}
        │   Distribution: REPLICATED
        │   dynamicFilterAssignments = {custkey -> #df_244}
        ├─ ScanFilter[table = pgsql-rbd1:public.orders postgres.public.orders columns=[custkey:bigint:int8, totalprice:double:float8], dynamicFilters = {custkey_0 = #df_244}]
        │      Layout: [custkey_0:bigint, totalprice:double]
        │      Estimates: {rows: 15000 (263.67kB), cpu: 263.67k, memory: 0B, network: 0B}/{rows: 15000 (263.67kB), cpu: 263.67k, memory: 0B, network: 0B}
        │      custkey_0 := custkey:bigint:int8
        │      totalprice := totalprice:double:float8
        └─ LocalExchange[partitioning = SINGLE]
           │   Layout: [custkey:bigint, name:varchar(25)]
           │   Estimates: {rows: 60 (1.93kB), cpu: 0, memory: 0B, network: 0B}
           └─ RemoteSource[sourceFragmentIds = [1]]
                  Layout: [custkey:bigint, name:varchar(25)]

 Fragment 1 [SOURCE]
     Output layout: [custkey, name]
     Output partitioning: BROADCAST []
     TableScan[table = pgsql-rbd1:public.customer postgres.public.customer constraint on [nationkey] columns=[custkey:bigint:int8, name:varchar(25):varchar]]
         Layout: [custkey:bigint, name:varchar(25)]
         Estimates: {rows: 60 (1.93kB), cpu: 1.93k, memory: 0B, network: 0B}
         custkey := custkey:bigint:int8
         name := name:varchar(25):varchar


(1 row)
```

```
2026-12-03 19:29:39.940 UTC [307] LOG:  execute <unnamed>/C_1: SELECT "custkey", "name" FROM "postgres"."public"."customer" WHERE "nationkey" = $1

2026-12-03 19:29:39.978 UTC [308] LOG:  execute <unnamed>/C_1: SELECT "custkey", "totalprice" FROM "postgres"."public"."orders" WHERE "custkey" IN ($1,$2,$3,$4,$5,$6,$7,$8,$9,$10,$11,$12,$13,$14,$15,$16,$17,$18,$19,$20,$21,$22,$23,$24,$25,$26,$27,$28,$29,$30,$31,$32,$33,$34,$35,$36)
```

Po wyłączeniu przepychania połączanie jest wykonywane przez Trino, które najpierw zapytuje bazę o customerów o danym nationkey, potem o zamówienia złożone przez klientów z pierwszego zapytania, a następnie sam dokonuje połączenia wyniku obydwu zapytań.

Mniejszą ilość danych przez sieć przesyła wariant z włączonym przepychaniem połączeń. Wynika to z tego że złączenie jest wykonywane lokalnie w bazie Postgres, więc przez sieć przesyłany jest wyłącznie gotowy wynik końcowy. Przy wyłączonym przepychaniu oprócz dopasowanych zamówień przez sieć muszą zostać dodatkowo przesłane wszystkie przefiltrowane rekordy z `customers` oraz nadmiarowe klucze `custkey` potrzebne do dopasowania wierszy na węzłach Trino.

## 9

W pierwszym zapytaniu połączenie nie zostało zepchnięte. Widać to ze względu na obecność dwóch zapytań (dla `customer` i `orders`) oraz operatora InnerJoin złączającego lokalnie na węzłach Trino.

```
trino> EXPLAIN SELECT c.name, o.totalprice
    -> FROM "mysql-rbd1".rbd.customer c JOIN "mysql-rbd1".rbd.orders o
    ->     ON c.custkey = o.custkey
    -> WHERE c.nationkey = 6;
                                                                                           Query Plan
------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
 Trino version: 484
 Fragment 0 [SOURCE]
     Output layout: [name, totalprice]
     Output partitioning: SINGLE []
     Output[columnNames = [name, totalprice]]
     │   Layout: [name:varchar(255), totalprice:double]
     │   Estimates: {rows: ? (?), cpu: 0, memory: 0B, network: 0B}
     └─ InnerJoin[criteria = (custkey = custkey_0), distribution = REPLICATED]
        │   Layout: [name:varchar(255), totalprice:double]
        │   Estimates: {rows: ? (?), cpu: ?, memory: 527.84kB, network: 0B}
        │   Distribution: REPLICATED
        │   dynamicFilterAssignments = {custkey_0 -> #df_240}
        ├─ ScanFilter[table = mysql-rbd1:rbd.customer rbd.customer constraint on [nationkey] columns=[custkey:bigint:BIGINT, name:varchar(255):TINYTEXT], dynamicFilters = {custkey = #df_240}]
        │      Layout: [custkey:bigint, name:varchar(255)]
        │      Estimates: {rows: ? (?), cpu: ?, memory: 0B, network: 0B}/{rows: ? (?), cpu: ?, memory: 0B, network: 0B}
        │      custkey := custkey:bigint:BIGINT
        │      name := name:varchar(255):TINYTEXT
        └─ LocalExchange[partitioning = SINGLE]
           │   Layout: [custkey_0:bigint, totalprice:double]
           │   Estimates: {rows: 15014 (263.92kB), cpu: 0, memory: 0B, network: 0B}
           └─ RemoteSource[sourceFragmentIds = [1]]
                  Layout: [custkey_0:bigint, totalprice:double]

 Fragment 1 [SOURCE]
     Output layout: [custkey_0, totalprice]
     Output partitioning: BROADCAST []
     TableScan[table = mysql-rbd1:rbd.orders rbd.orders columns=[custkey:bigint:BIGINT, totalprice:double:DOUBLE]]
         Layout: [custkey_0:bigint, totalprice:double]
         Estimates: {rows: 15014 (263.92kB), cpu: 263.92k, memory: 0B, network: 0B}
         custkey_0 := custkey:bigint:BIGINT
         totalprice := totalprice:double:DOUBLE


(1 row)
```

Wynika to ze statystyk i domyślnej strategii `AUTOMATIC`.

```
trino> SHOW STATS FOR "mysql-rbd1".rbd.customer;
 column_name | data_size | distinct_values_count | nulls_fraction | row_count | low_value | high_value
-------------+-----------+-----------------------+----------------+-----------+-----------+------------
 custkey     |      NULL |                  NULL |           NULL |      NULL | NULL      | NULL
 name        |      NULL |                  NULL |           NULL |      NULL | NULL      | NULL
 address     |      NULL |                  NULL |           NULL |      NULL | NULL      | NULL
 nationkey   |      NULL |                  NULL |           NULL |      NULL | NULL      | NULL
 phone       |      NULL |                  NULL |           NULL |      NULL | NULL      | NULL
 acctbal     |      NULL |                  NULL |           NULL |      NULL | NULL      | NULL
 mktsegment  |      NULL |                  NULL |           NULL |      NULL | NULL      | NULL
 comment     |      NULL |                  NULL |           NULL |      NULL | NULL      | NULL
 NULL        |      NULL |                  NULL |           NULL |    1480.0 | NULL      | NULL
(9 rows)

trino> SHOW STATS FOR "mysql-rbd1".rbd.orders;
  column_name  | data_size | distinct_values_count | nulls_fraction | row_count | low_value | high_value
---------------+-----------+-----------------------+----------------+-----------+-----------+------------
 orderkey      |      NULL |                  NULL |           NULL |      NULL | NULL      | NULL
 custkey       |      NULL |                  NULL |           NULL |      NULL | NULL      | NULL
 orderstatus   |      NULL |                  NULL |           NULL |      NULL | NULL      | NULL
 totalprice    |      NULL |                  NULL |           NULL |      NULL | NULL      | NULL
 orderdate     |      NULL |                  NULL |           NULL |      NULL | NULL      | NULL
 orderpriority |      NULL |                  NULL |           NULL |      NULL | NULL      | NULL
 clerk         |      NULL |                  NULL |           NULL |      NULL | NULL      | NULL
 shippriority  |      NULL |                  NULL |           NULL |      NULL | NULL      | NULL
 comment       |      NULL |                  NULL |           NULL |      NULL | NULL      | NULL
 NULL          |      NULL |                  NULL |           NULL |   15014.0 | NULL      | NULL
(10 rows)

trino> SHOW SESSION LIKE 'mysql-rbd1.join%';
                            Name                             |   Value   |  Default  |  Type   |                          Description
-------------------------------------------------------------+-----------+-----------+---------+------------------------------------------------------------
// ...
mysql-rbd1.join_pushdown_strategy                           | AUTOMATIC | AUTOMATIC | varchar | Join pushdown strategy. Possible values: [EAGER, AUTOMATIC]
(4 rows)
```

W strategii `AUTOMATIC` optymalizator kosztowy Trino przepycha złączenie do bazy źródłowej tylko, gdy statystyki wskazują, że wynik połączenia nie będzie większy od sumy rozmiarów łączonych tabel. Jako że statystyki wszystkich kolumn obu tabel są puste, optymalizator nie zna liczby unikalnych wartości w kolumnach łączących i filtrującej, wobec czego nie jest w stanie obliczyć selektywności złączenia i z ostrożności rezygnuje z zepchnięcia JOINa do MySQL.

W strategii `EAGER` Trino zawsze przepycha obsługiwane operacje JOIN do źródła danych niezależnie od dostępności czy wartości statystyk (o ile jest to możliwe). W efekcie całe zapytanie zostało zapisane wewnątrz pojedynczego operatora TableScan i w całości wykonane na bazie MySQL.

```
trino> SET SESSION "mysql-rbd1".join_pushdown_strategy = 'EAGER';
SET SESSION
trino> EXPLAIN SELECT c.name, o.totalprice
    -> FROM "mysql-rbd1".rbd.customer c JOIN "mysql-rbd1".rbd.orders o
    ->     ON c.custkey = o.custkey
    -> WHERE c.nationkey = 6;
                                                                                                                                                                                                                                            Query Plan
---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
 Trino version: 484
 Fragment 0 [SOURCE]
     Output layout: [name, totalprice]
     Output partitioning: SINGLE []
     Output[columnNames = [name, totalprice]]
     │   Layout: [name:varchar(255), totalprice:double]
     │   Estimates: {rows: ? (?), cpu: 0, memory: 0B, network: 0B}
     └─ TableScan[table = mysql-rbd1:Query[SELECT `custkey_0`, `name_1`, `custkey_2`, `totalprice_3` FROM (SELECT `custkey` AS `custkey_0`, `name` AS `name_1` FROM (SELECT `custkey`, `name` FROM `rbd`.`customer` WHERE `nationkey` = ?) l) l INNER JOIN (SELECT `custkey` AS `custkey_2`, `totalprice` AS `totalprice_3` FROM (SELECT `custkey`, `totalprice` FROM `rbd`.`orders`) r) r ON ((`custkey_0`) = (`custkey_2`))] columns=[name_1:varchar(255):TINYTEXT, totalprice_3:double:DOUBLE]]
            Layout: [name:varchar(255), totalprice:double]
            Estimates: {rows: ? (?), cpu: ?, memory: 0B, network: 0B}
            totalprice := totalprice_3:double:DOUBLE
            name := name_1:varchar(255):TINYTEXT


(1 row)
```

```
trino> RESET SESSION "mysql-rbd1".join_pushdown_strategy;
```

# Strategie realizacji połączeń rozproszonych

## 2

```
Query Plan
----------------------------------------------------------------------------------------------------------------------------------------------
Trino version: 484
Fragment 0 [SINGLE]
Output layout: [count]
Output partitioning: SINGLE []
Output[columnNames = [_col0]]
│   Layout: [count:bigint]
│   Estimates: {rows: 1 (9B), cpu: 0, memory: 0B, network: 0B}
│   _col0 := count
└─ Aggregate[type = FINAL]
│   Layout: [count:bigint]
│   Estimates: {rows: 1 (9B), cpu: ?, memory: 9B, network: 0B}
│   count := count(count_3)
└─ LocalExchange[partitioning = SINGLE]
│   Layout: [count_3:bigint]
│   Estimates: {rows: ? (?), cpu: 0, memory: 0B, network: 0B}
└─ RemoteSource[sourceFragmentIds = [1]]
Layout: [count_3:bigint]

Fragment 1 [HASH]
Output layout: [count_3]
Output partitioning: SINGLE []
Aggregate[type = PARTIAL]
│   Layout: [count_3:bigint]
│   count_3 := count(*)
└─ InnerJoin[criteria = (nationkey_1 = nationkey), distribution = PARTITIONED]
│   Layout: []
│   Estimates: {rows: ? (0B), cpu: 13.02k, memory: 9B, network: 0B}
│   Distribution: PARTITIONED
│   dynamicFilterAssignments = {nationkey -> #df_299}
├─ RemoteSource[sourceFragmentIds = [2]]
│      Layout: [nationkey_1:bigint]
└─ LocalExchange[partitioning = SINGLE]
│   Layout: [nationkey:bigint]
│   Estimates: {rows: 1 (9B), cpu: 0, memory: 0B, network: 0B}
└─ RemoteSource[sourceFragmentIds = [3]]
Layout: [nationkey:bigint]

Fragment 2 [SOURCE]
Output layout: [nationkey_1]
Output partitioning: HASH [nationkey_1]
ScanFilter[table = mysql-rbd1:rbd.customer rbd.customer columns=[nationkey:bigint:BIGINT], dynamicFilters = {nationkey_1 = #df_299}]
Layout: [nationkey_1:bigint]
Estimates: {rows: 1480 (13.01kB), cpu: 13.01k, memory: 0B, network: 0B}/{rows: 1480 (13.01kB), cpu: 13.01k, memory: 0B, network: 0B}
nationkey_1 := nationkey:bigint:BIGINT

Fragment 3 [SOURCE]
Output layout: [nationkey]
Output partitioning: HASH [nationkey]
TableScan[table = pgsql-rbd1:public.nation postgres.public.nation constraint on [name] columns=[nationkey:bigint:int8]]
Layout: [nationkey:bigint]
Estimates: {rows: 1 (9B), cpu: 9, memory: 0B, network: 0B}
nationkey := nationkey:bigint:int8


(1 row)
```

Plan zawiera teraz 4 fragmenty, o 1 więcej bo odczyt tabeli `customer` został wydzielony do osobnego fragmentu żeby umożliwić redystrybucję po sieci. Fragment realizujący złączenie ma tryb HASH a nie SOURCE. Sposobem partycjonowania obydwu fragmentów jest HASH. Oba fragmenty źródłowe dzielą swoje dane za pomocą tej samej funkcji haszującej po kluczu złączenia, dzięki czemu pasujące do siebie rekordy z obu tabel trafiają dokładnie na ten sam węzeł roboczy wykonujący Fragment 1 [HASH].

## 3

```
trino> RESET SESSION join_distribution_type;
RESET SESSION
```

```
trino> EXPLAIN ANALYZE SELECT count(*)
    -> FROM "pgsql-rbd1".public.nation n JOIN "mysql-rbd1".rbd.customer c
    ->     ON n.nationkey = c.nationkey
    -> WHERE n.name = 'FRANCE';
                                                                                Query Plan
---------------------------------------------------------------------------------------------------------------------------------------------------------------------------
 Trino version: 484
 Queued: 887.13us, Analysis: 49.65ms, Planning: 23.21ms, Execution: 161.92ms, Finishing: 0.00ns
 Fragment 1 [SINGLE]
     CPU: 1.57ms, Scheduled: 2.36ms, Blocked 1.83s (Input: 1.72s, Output: 0.00ns), Input: 1 row (9B); per task: avg.: 1.00 std.dev.: 0.00, Output: 1 row (9B)
     Peak Memory: 96B, Tasks count: 1; per task: max: 96B
     Output layout: [count]
     Output partitioning: SINGLE []
     Aggregate[type = FINAL]
     │   Layout: [count:bigint]
     │   Estimates: {rows: 1 (9B), cpu: ?, memory: 9B, network: 0B}
     │   CPU: 0.00ns (0.00%), Scheduled: 0.00ns (0.00%), Blocked: 0.00ns (0.00%), Output: 1 row (9B)
     │   Input avg.: 1.00 rows, Input std.dev.: 0.00%
     │   count := count(count_3)
     └─ LocalExchange[partitioning = SINGLE]
        │   Layout: [count_3:bigint]
        │   Estimates: {rows: ? (?), cpu: 0, memory: 0B, network: 0B}
        │   CPU: 0.00ns (0.00%), Scheduled: 0.00ns (0.00%), Blocked: 106.00ms (4.42%), Output: 1 row (9B)
        │   Input avg.: 0.06 rows, Input std.dev.: 387.30%
        └─ RemoteSource[sourceFragmentIds = [2]]
               Layout: [count_3:bigint]
               CPU: 0.00ns (0.00%), Scheduled: 0.00ns (0.00%), Blocked: 1.72s (71.76%), Output: 1 row (9B)
               Input avg.: 0.06 rows, Input std.dev.: 387.30%

 Fragment 2 [SOURCE]
     CPU: 25.53ms, Scheduled: 31.17ms, Blocked 691.17ms (Input: 474.66ms, Output: 0.00ns), Input: 37 rows (333B); per task: avg.: 37.00 std.dev.: 0.00, Output: 1 row (9B)
     Peak Memory: 128kB, Tasks count: 1; per task: max: 128kB
     Output layout: [count_3]
     Output partitioning: SINGLE []
     Aggregate[type = PARTIAL]
     │   Layout: [count_3:bigint]
     │   CPU: 0.00ns (0.00%), Scheduled: 0.00ns (0.00%), Blocked: 0.00ns (0.00%), Output: 1 row (9B)
     │   Input avg.: 36.00 rows, Input std.dev.: 0.00%
     │   count_3 := count(*)
     └─ InnerJoin[criteria = (nationkey_1 = nationkey), distribution = REPLICATED]
        │   Layout: []
        │   Estimates: {rows: ? (0B), cpu: 13.03k, memory: 18B, network: 0B}
        │   CPU: 4.00ms (13.79%), Scheduled: 5.00ms (10.87%), Blocked: 63.00ms (2.63%), Output: 36 rows (0B)
        │   Left (probe) Input avg.: 36.00 rows, Input std.dev.: 0.00%
        │   Right (build) Input avg.: 1.00 rows, Input std.dev.: 0.00%
        │   Distribution: REPLICATED
        │   dynamicFilterAssignments = {nationkey -> #df_336}
        ├─ ScanFilter[table = mysql-rbd1:rbd.customer rbd.customer columns=[nationkey:bigint:BIGINT], dynamicFilters = {nationkey_1 = #df_336}]
        │      Layout: [nationkey_1:bigint]
        │      Estimates: {rows: 1480 (13.01kB), cpu: 13.01k, memory: 0B, network: 0B}/{rows: 1480 (13.01kB), cpu: 13.01k, memory: 0B, network: 0B}
        │      CPU: 18.00ms (62.07%), Scheduled: 22.00ms (47.83%), Blocked: 11.00ms (0.46%), Output: 36 rows (324B)
        │      Input avg.: 36.00 rows, Input std.dev.: 0.00%
        │      nationkey_1 := nationkey:bigint:BIGINT
        │      Input: 36 rows (324B), Filtered: 0.00%, Physical input time: 11.34ms, Splits: 1, Splits generation wait time: 55.81ms
        │      Dynamic filters:
        │          - df_336, [ SortedRangeSet[type=bigint, ranges=1, {[6]}] ], collection time=61.78ms
        └─ LocalExchange[partitioning = SINGLE]
           │   Layout: [nationkey:bigint]
           │   Estimates: {rows: 1 (9B), cpu: 0, memory: 0B, network: 0B}
           │   CPU: 0.00ns (0.00%), Scheduled: 0.00ns (0.00%), Blocked: 33.00ms (1.38%), Output: 1 row (9B)
           │   Input avg.: 0.06 rows, Input std.dev.: 387.30%
           └─ RemoteSource[sourceFragmentIds = [3]]
                  Layout: [nationkey:bigint]
                  CPU: 0.00ns (0.00%), Scheduled: 0.00ns (0.00%), Blocked: 463.00ms (19.32%), Output: 1 row (9B)
                  Input avg.: 0.06 rows, Input std.dev.: 387.30%

 Fragment 3 [SOURCE]
     CPU: 7.93ms, Scheduled: 20.20ms, Blocked 1.48ms (Input: 1.47ms, Output: 0.00ns), Input: 1 row (9B); per task: avg.: 1.00 std.dev.: 0.00, Output: 1 row (9B)
     Peak Memory: 96B, Tasks count: 1; per task: max: 96B
     Output layout: [nationkey]
     Output partitioning: BROADCAST []
     TableScan[table = pgsql-rbd1:public.nation postgres.public.nation constraint on [name] columns=[nationkey:bigint:int8]]
         Layout: [nationkey:bigint]
         Estimates: {rows: 1 (9B), cpu: 9, memory: 0B, network: 0B}
         CPU: 7.00ms (24.14%), Scheduled: 19.00ms (41.30%), Blocked: 1.00ms (0.04%), Output: 1 row (9B)
         Input avg.: 1.00 rows, Input std.dev.: 0.00%
         nationkey := nationkey:bigint:int8
         Input: 1 row (9B), Physical input time: 1.26ms, Splits: 1, Splits generation wait time: 0.01ms


(1 row)
```

```
trino> SET SESSION join_distribution_type = 'PARTITIONED';
SET SESSION
trino> EXPLAIN ANALYZE SELECT count(*)
    -> FROM "pgsql-rbd1".public.nation n JOIN "mysql-rbd1".rbd.customer c
    ->     ON n.nationkey = c.nationkey
    -> WHERE n.name = 'FRANCE';
                                                                                Query Plan
---------------------------------------------------------------------------------------------------------------------------------------------------------------------------
 Trino version: 484
 Queued: 2.36ms, Analysis: 40.76ms, Planning: 25.34ms, Execution: 276.95ms, Finishing: 0.00ns
 Fragment 1 [SINGLE]
     CPU: 3.97ms, Scheduled: 13.75ms, Blocked 1.94s (Input: 1.77s, Output: 0.00ns), Input: 32 rows (288B); per task: avg.: 32.00 std.dev.: 0.00, Output: 1 row (9B)
     Peak Memory: 96B, Tasks count: 1; per task: max: 96B
     Output layout: [count]
     Output partitioning: SINGLE []
     Aggregate[type = FINAL]
     │   Layout: [count:bigint]
     │   Estimates: {rows: 1 (9B), cpu: ?, memory: 9B, network: 0B}
     │   CPU: 0.00ns (0.00%), Scheduled: 0.00ns (0.00%), Blocked: 0.00ns (0.00%), Output: 1 row (9B)
     │   Input avg.: 32.00 rows, Input std.dev.: 0.00%
     │   count := count(count_3)
     └─ LocalExchange[partitioning = SINGLE]
        │   Layout: [count_3:bigint]
        │   Estimates: {rows: ? (?), cpu: 0, memory: 0B, network: 0B}
        │   CPU: 0.00ns (0.00%), Scheduled: 0.00ns (0.00%), Blocked: 104.00ms (1.75%), Output: 32 rows (288B)
        │   Input avg.: 2.00 rows, Input std.dev.: 141.42%
        └─ RemoteSource[sourceFragmentIds = [2]]
               Layout: [count_3:bigint]
               CPU: 1.00ms (3.45%), Scheduled: 5.00ms (7.14%), Blocked: 1.77s (29.78%), Output: 32 rows (288B)
               Input avg.: 2.00 rows, Input std.dev.: 141.42%

 Fragment 2 [HASH]
     CPU: 15.80ms, Scheduled: 56.94ms, Blocked 4.63s (Input: 3.87s, Output: 0.00ns), Input: 37 rows (333B); per task: avg.: 18.50 std.dev.: 18.50, Output: 32 rows (288B)
     Peak Memory: 256kB, Tasks count: 2; per task: max: 1.13MB
     Amount of input data processed by the workers for this stage might be skewed
     Output layout: [count_3]
     Output partitioning: SINGLE []
     Aggregate[type = PARTIAL]
     │   Layout: [count_3:bigint]
     │   CPU: 3.00ms (10.34%), Scheduled: 12.00ms (17.14%), Blocked: 0.00ns (0.00%), Output: 32 rows (288B)
     │   Input avg.: 1.13 rows, Input std.dev.: 556.78%
     │   count_3 := count(*)
     └─ InnerJoin[criteria = (nationkey_1 = nationkey), distribution = PARTITIONED]
        │   Layout: []
        │   Estimates: {rows: ? (0B), cpu: 13.02k, memory: 9B, network: 0B}
        │   CPU: 6.00ms (20.69%), Scheduled: 17.00ms (24.29%), Blocked: 129.00ms (2.17%), Output: 36 rows (0B)
        │   Left (probe) Input avg.: 1.13 rows, Input std.dev.: 556.78%
        │   Right (build) Input avg.: 0.50 rows, Input std.dev.: 100.00%
        │   Distribution: PARTITIONED
        │   dynamicFilterAssignments = {nationkey -> #df_341}
        ├─ RemoteSource[sourceFragmentIds = [3]]
        │      Layout: [nationkey_1:bigint]
        │      CPU: 0.00ns (0.00%), Scheduled: 0.00ns (0.00%), Blocked: 3.19s (53.67%), Output: 36 rows (324B)
        │      Input avg.: 1.13 rows, Input std.dev.: 556.78%
        └─ LocalExchange[partitioning = SINGLE]
           │   Layout: [nationkey:bigint]
           │   Estimates: {rows: 1 (9B), cpu: 0, memory: 0B, network: 0B}
           │   CPU: 0.00ns (0.00%), Scheduled: 1.00ms (1.43%), Blocked: 70.00ms (1.18%), Output: 1 row (9B)
           │   Input avg.: 0.03 rows, Input std.dev.: 556.78%
           └─ RemoteSource[sourceFragmentIds = [4]]
                  Layout: [nationkey:bigint]
                  CPU: 0.00ns (0.00%), Scheduled: 0.00ns (0.00%), Blocked: 678.00ms (11.41%), Output: 1 row (9B)
                  Input avg.: 0.03 rows, Input std.dev.: 556.78%

 Fragment 3 [SOURCE]
     CPU: 12.72ms, Scheduled: 18.18ms, Blocked 1.36ms (Input: 1.36ms, Output: 0.00ns), Input: 36 rows (324B); per task: avg.: 36.00 std.dev.: 0.00, Output: 36 rows (324B)
     Peak Memory: 456B, Tasks count: 1; per task: max: 456B
     Output layout: [nationkey_1]
     Output partitioning: HASH [nationkey_1]
     ScanFilter[table = mysql-rbd1:rbd.customer rbd.customer columns=[nationkey:bigint:BIGINT], dynamicFilters = {nationkey_1 = #df_341}]
         Layout: [nationkey_1:bigint]
         Estimates: {rows: 1480 (13.01kB), cpu: 13.01k, memory: 0B, network: 0B}/{rows: 1480 (13.01kB), cpu: 13.01k, memory: 0B, network: 0B}
         CPU: 12.00ms (41.38%), Scheduled: 18.00ms (25.71%), Blocked: 1.00ms (0.02%), Output: 36 rows (324B)
         Input avg.: 36.00 rows, Input std.dev.: 0.00%
         nationkey_1 := nationkey:bigint:BIGINT
         Input: 36 rows (324B), Filtered: 0.00%, Physical input time: 1.25ms, Splits: 1, Splits generation wait time: 63.64ms
         Dynamic filters:
             - df_341, [ SortedRangeSet[type=bigint, ranges=1, {[6]}] ], collection time=72.41ms

 Fragment 4 [SOURCE]
     CPU: 7.70ms, Scheduled: 17.82ms, Blocked 2.19ms (Input: 2.17ms, Output: 0.00ns), Input: 1 row (9B); per task: avg.: 1.00 std.dev.: 0.00, Output: 1 row (9B)
     Peak Memory: 96B, Tasks count: 1; per task: max: 96B
     Output layout: [nationkey]
     Output partitioning: HASH [nationkey]
     TableScan[table = pgsql-rbd1:public.nation postgres.public.nation constraint on [name] columns=[nationkey:bigint:int8]]
         Layout: [nationkey:bigint]
         Estimates: {rows: 1 (9B), cpu: 9, memory: 0B, network: 0B}
         CPU: 7.00ms (24.14%), Scheduled: 17.00ms (24.29%), Blocked: 2.00ms (0.03%), Output: 1 row (9B)
         Input avg.: 1.00 rows, Input std.dev.: 0.00%
         nationkey := nationkey:bigint:int8
         Input: 1 row (9B), Physical input time: 1.70ms, Splits: 1, Splits generation wait time: 0.01ms


(1 row)
```

Korzystniejsza jest strategia replikacji (REPLICATED). Złączenie odbywa się bezpośrednio we fragmencie źródłowym odczytującym tabelę `customer`, więc jej 36 wierszy nie musi być serializowanych, haszowanych i przesyłanych przez sieć do osobnego etapu, co powoduje szybsze wykonanie i mniejsze zużycie zasobów.

Stategia replikacji staje się niekorzystna gdy relacja po stronie budującej jest duża, a klaster ma wiele węzłów roboczych. Wówczas cała tabela strony budującej musiałaby zostać w całości skopiowana do pamięci RAM każdego węzła roboczego przetwarzającego fragmenty strony próbkującej, co przy dużych tabelach może doprowadzić do wyczerpania pamięci oraz powoduje duży narzut sieciowy rozgłaszania danych strony budującej do wszystkich węzłów. Przy strategii partycjonowania każda krotka przesyłana jest przez sieć tylko raz do konkretnego węzła wyznaczonego przez funkcję haszującą (a nie N razy), a obciążenie procesora i pamięci jest rozłożone równomiernie na wszystkich węzłach klastra.

# Redukcja danych za pomocą półpołączeń

# 2

```
...

Fragment 2 [SOURCE]
CPU: 15.94ms, Scheduled: 22.82ms, Blocked 191.27ms (Input: 164.55ms, Output: 0.00ns), Input: 1501 rows (13.19kB); per task: avg.: 1501.00 std.dev.: 0.00, Output: 1 row (9B)
Peak Memory: 96B, Tasks count: 1; per task: max: 96B
Output layout: [count_3]
Output partitioning: SINGLE []
Aggregate[type = PARTIAL]
│   Layout: [count_3:bigint]
│   CPU: 0.00ns (0.00%), Scheduled: 0.00ns (0.00%), Blocked: 0.00ns (0.00%), Output: 1 row (9B)
│   Input avg.: 36.00 rows, Input std.dev.: 0.00%
│   count_3 := count(*)
└─ InnerJoin[criteria = (nationkey_1 = nationkey), distribution = REPLICATED]
│   Layout: []
│   Estimates: {rows: ? (0B), cpu: 13.03k, memory: 18B, network: 0B}
│   CPU: 2.00ms (11.11%), Scheduled: 3.00ms (11.54%), Blocked: 11.00ms (1.68%), Output: 36 rows (0B)
│   Left (probe) Input avg.: 1500.00 rows, Input std.dev.: 0.00%
│   Right (build) Input avg.: 1.00 rows, Input std.dev.: 0.00%
│   Distribution: REPLICATED
├─ TableScan[table = mysql-rbd1:rbd.customer rbd.customer columns=[nationkey:bigint:BIGINT]]
│      Layout: [nationkey_1:bigint]
│      Estimates: {rows: 1480 (13.01kB), cpu: 13.01k, memory: 0B, network: 0B}
│      CPU: 12.00ms (66.67%), Scheduled: 17.00ms (65.38%), Blocked: 2.00ms (0.31%), Output: 1500 rows (13.18kB)
│      Input avg.: 1500.00 rows, Input std.dev.: 0.00%
│      nationkey_1 := nationkey:bigint:BIGINT
│      Input: 1500 rows (13.18kB), Physical input time: 1.33ms, Splits: 1, Splits generation wait time: 0.00ms
└─ LocalExchange[partitioning = SINGLE]
│   Layout: [nationkey:bigint]
│   Estimates: {rows: 1 (9B), cpu: 0, memory: 0B, network: 0B}
│   CPU: 0.00ns (0.00%), Scheduled: 0.00ns (0.00%), Blocked: 8.00ms (1.22%), Output: 1 row (9B)
│   Input avg.: 0.06 rows, Input std.dev.: 387.30%
└─ RemoteSource[sourceFragmentIds = [3]]
Layout: [nationkey:bigint]
CPU: 0.00ns (0.00%), Scheduled: 0.00ns (0.00%), Blocked: 163.00ms (24.92%), Output: 1 row (9B)
Input avg.: 0.06 rows, Input std.dev.: 387.30%
```

Z wyłączonym filtrowaniem dynamicznym z tabeli customer zostało odczytanych i przesłanych wszystkie 1500 wierszy. Operator ScanFilter został zastąpiony pełnym skanowaniem tabeli (TableScan), a odrzucenie niepasujących wierszy nastąpiło dopiero w węźle roboczym Trino na etapie operatora InnerJoin.

## 5

Przed zebraniem statystyk:

```
2026-12-03 20:21:06.529 UTC [423] LOG:  execute <unnamed>/C_1: SELECT "custkey", "totalprice" FROM "postgres"."public"."orders"
```

```
Fragment 1 [SOURCE]
    Output layout: [count_2, sum_3]
    Output partitioning: SINGLE []
    Aggregate[type = PARTIAL]
    │   Layout: [count_2:bigint, sum_3:double]
    │   count_2 := count(*)
    │   sum_3 := sum(totalprice)
    └─ InnerJoin[criteria = (custkey_0 = custkey), distribution = REPLICATED]
       │   Layout: [totalprice:double]
       │   Estimates: {rows: ? (?), cpu: ?, memory: 527.34kB, network: 0B}
       │   Distribution: REPLICATED
       │   dynamicFilterAssignments = {custkey -> #df_340}
       ├─ ScanFilterProject[table = mysql-rbd1:rbd.customer rbd.customer constraint on [name] columns=[custkey:bigint:BIGINT, name:varchar(255):TINYTEXT], filterPredicate = (name = varchar(255) 'Customer#000000001'), dynamicFilters = {custkey_0 = #df_340}]
       │      Layout: [custkey_0:bigint]
       │      Estimates: {rows: ? (?), cpu: ?, memory: 0B, network: 0B}/{rows: ? (?), cpu: ?, memory: 0B, network: 0B}/{rows: ? (?), cpu: ?, memory: 0B, network: 0B}
       │      custkey_0 := custkey:bigint:BIGINT
       │      name := name:varchar(255):TINYTEXT
       └─ LocalExchange[partitioning = SINGLE]
          │   Layout: [custkey:bigint, totalprice:double]
          │   Estimates: {rows: 15000 (263.67kB), cpu: 0, memory: 0B, network: 0B}
          └─ RemoteSource[sourceFragmentIds = [2]]
                 Layout: [custkey:bigint, totalprice:double]
```

Po zebraniu statystyk:

```
trino> SHOW STATS FOR "mysql-rbd1".rbd.customer;
 column_name | data_size | distinct_values_count | nulls_fraction | row_count | low_value | high_value
-------------+-----------+-----------------------+----------------+-----------+-----------+------------
 custkey     |      NULL |                1500.0 |            0.0 |      NULL | NULL      | NULL
 name        |      NULL |                1500.0 |            0.0 |      NULL | NULL      | NULL
 address     |      NULL |                  NULL |           NULL |      NULL | NULL      | NULL
 nationkey   |      NULL |                  25.0 |            0.0 |      NULL | NULL      | NULL
 phone       |      NULL |                  NULL |           NULL |      NULL | NULL      | NULL
 acctbal     |      NULL |                  NULL |           NULL |      NULL | NULL      | NULL
 mktsegment  |      NULL |                  NULL |           NULL |      NULL | NULL      | NULL
 comment     |      NULL |                  NULL |           NULL |      NULL | NULL      | NULL
 NULL        |      NULL |                  NULL |           NULL |    1500.0 | NULL      | NULL
(9 rows)
```

```
 Fragment 1 [SOURCE]
     Output layout: [count_2, sum_3]
     Output partitioning: SINGLE []
     Aggregate[type = PARTIAL]
     │   Layout: [count_2:bigint, sum_3:double]
     │   Estimates: {rows: 15 (270B), cpu: ?, memory: ?, network: ?}
     │   count_2 := count(*)
     │   sum_3 := sum(totalprice)
     └─ InnerJoin[criteria = (custkey = custkey_0), distribution = REPLICATED]
        │   Layout: [totalprice:double]
        │   Estimates: {rows: 15 (135B), cpu: 263.83k, memory: 18B, network: 0B}
        │   Distribution: REPLICATED
        │   dynamicFilterAssignments = {custkey_0 -> #df_344}
        ├─ ScanFilter[table = pgsql-rbd1:public.orders postgres.public.orders columns=[custkey:bigint:int8, totalprice:double:float8], dynamicFilters = {custkey = #df_344}]
        │      Layout: [custkey:bigint, totalprice:double]
        │      Estimates: {rows: 15000 (263.67kB), cpu: 263.67k, memory: 0B, network: 0B}/{rows: 15000 (263.67kB), cpu: 263.67k, memory: 0B, network: 0B}
        │      custkey := custkey:bigint:int8
        │      totalprice := totalprice:double:float8
        └─ LocalExchange[partitioning = SINGLE]
           │   Layout: [custkey_0:bigint]
           │   Estimates: {rows: 1 (9B), cpu: 0, memory: 0B, network: 0B}
           └─ RemoteSource[sourceFragmentIds = [2]]
                  Layout: [custkey_0:bigint]
```

```
2026-12-03 20:24:11.745 UTC [434] LOG:  execute <unnamed>/C_1: SELECT "custkey", "totalprice" FROM "postgres"."public"."orders" WHERE "custkey" = $1
```

Dzięki zebraniu statystyk optymalizator Trino wie, że warunek `WHERE c.name = 'Customer#000000001'` zwróci dokładnie jeden wiersz, w związku z czym mógł odwrócić kolejność wejść złączenia w operatorze InnerJoin, umieszczając mniejszą relację `customer` po stronie budującej. Ponieważ `customer` jest teraz po stronie budującej, Trino jest w stanie zebrać z niego identyfikator klienta i przekazać go operatora ScanFilter w Postgres.

Przed utworzeniem histogramów przesłano wszystkie 15000 krotek z tabeli `orders`. Po utworzeniu przesłano wyłącznie te zamówienia należące do konkretnego klienta - wg. szacunków optymalizatora zaledwie 15 krotek.

# Równoległe przetwarzanie zapytań

## 2

Do odczytu tej tabeli wykorzystano 2 zadania i 8 podziałów. Wynika to z konfiguracji Trino: 2 węzły robocze, 4 podziały na węzeł (`tpch.splits-per-node=4`). Każdy z 2 węzłów otrzymuje 4 niezależne splity.

Dwuetapowa agregacja powoduje, że każde zadanie odczytujące dane wykonuje wstępną agregację danych lokalnie (PARTIAL). Dzięki temu unikamy konieczności przesyłania przez sieć wszystkich przefiltrowanych wierszy, musimy przesyłać jedynie stan pośredni zanim ten zostanie złożony globalnie. Dzięki temu zamiast 6 milionów wierszy, między fragmentem 4 i 3 wysyłamy zaledwie 32.

## 4

W planach wykonania tabel relacyjnych wartość Splits zawsze wynosiła 1, co oznacza że całą tabelę (lub wynik zapytania) odczytuje pojedyncze zadanie na jednym węźle roboczym, korzystając z jednego połączenia JDBC.

Wynika to z tego, że standardowe relacyjne bazy danych nie udostępniają przez JDBC mechanizmu równoległego pobierania rozłącznych blokó∑ tabeli bez znajomości rozkładu kluczy lub partycji, w wyniku czego JDBC generuje domyślnie 1 podział dla całego zapytania źródłowego. W związku z tym całe zadanie odczytu z bazy danych pozostaje przypisane do jednego wątku na jednym węźle roboczym. W przypadku tradycyjnej bazy danych która zazwyczaj stoi na jednym serwerze jest to jednak akceptowalne, bo nawet przy wielu równoległych połączeniach, zasoby dyskowe i procesor serwera bazodanowego stają się dość szybko ograniczeniem.


## 5

1 węzeł - 0.78s
2 węzły - 0.58s
3 węzły - 0.57s

Przyspieszenie nie jest proporcjonalne. Wynika to z tego że wszystkie węzły klastra Trino są uruchomione jako kontenery na tej samej maszynie wirtualne i współdzielą tą samą pulę rdzeni procesora Już przy 2 węzłach roboczych 8 równoległych podziałów wysyciło dostępne rdzenie CPU maszyny wirtualnej. Dodanie trzeciego nie zwiększa mocy obliczeniowej, jedynie dzieli ten sam czas procesora na więcej kontenerów.

# Odporność na awarie węzłów

## 5

Bez awarii
```
trino> SELECT returnflag, linestatus, sum(quantity),
    ->     avg(extendedprice), count(*)
    -> FROM tpch.sf1.lineitem
    -> WHERE shipdate <= DATE '1998-09-02'
    -> GROUP BY returnflag, linestatus
    -> ORDER BY returnflag, linestatus;
 returnflag | linestatus |    _col2    |       _col3       |  _col4
------------+------------+-------------+-------------------+---------
 A          | F          | 3.7734107E7 | 38273.12973462178 | 1478493
 N          | F          |    991417.0 | 38284.46776084828 |   38854
 N          | O          |  7.447604E7 |  38249.1179889082 | 2920374
 R          | F          | 3.7719753E7 | 38250.85462609968 | 1478870
(4 rows)

Query 20261203_205510_00002_q32qm, FINISHED, 2 nodes
Splits: 107 total, 107 done (100.00%)
0.49 [6M rows, 4.73KiB] [12.4M rows/s, 9.75KiB/s]
```

Z awarią
```
trino> SELECT returnflag, linestatus, sum(quantity),
    ->     avg(extendedprice), count(*)
    -> FROM tpch.sf1.lineitem
    -> WHERE shipdate <= DATE '1998-09-02'
    -> GROUP BY returnflag, linestatus
    -> ORDER BY returnflag, linestatus;
 returnflag | linestatus |    _col2    |       _col3       |  _col4
------------+------------+-------------+-------------------+---------
 A          | F          | 3.7734107E7 | 38273.12973462178 | 1478493
 N          | F          |    991417.0 | 38284.46776084828 |   38854
 N          | O          |  7.447604E7 |  38249.1179889082 | 2920374
 R          | F          | 3.7719753E7 | 38250.85462609967 | 1478870
(4 rows)

Query 20261203_205516_00003_q32qm, FINISHED, 3 nodes
Splits: 214 total, 155 done (72.43%)
1:13 [9M rows, 5.53KiB] [124K rows/s, 78B/s]
```

Wadą tego trybu jest duży narzut czasowy i obliczeniowy, wynikający z tego że awaria jednego węzła pod koniec długiego zapytania powoduje utratę całej dotychczasowej pracy i konieczność rozpoczęcia od nowa, oraz ryzyko duplikacji czy niespójności danych przy zapisie (w sytuacji gdy ponawiamy zadania lub zapytania modyfikujące dane). W trybie TASK dodatkowo potrzeba zewnętrznego mechanizmu wymiany danych, co zwiększa opóźnienie każdego zapytania nawet gdy nie dochodzi do żadnej awarii.

W klastrze Trino pojedynczym punktem awarii zawsze pozostaje węzeł koordynatora. Żaden mechanizm nie chroni przed jego awarią.

# Rozproszone transakcje

## 2

```
trino> START TRANSACTION;
START TRANSACTION

trino> INSERT INTO "pgsql-rbd1".public.nation VALUES (25, 'ATLANTIS', 0, 'zaginiony kontynent');
Query 20261203_210108_00009_q32qm failed: Catalog only supports writes using autocommit: pgsql-rbd1

trino> INSERT INTO "pgsql-rbd1".public.nation VALUES (26, 'ATLANTIS2', 0, 'zaginiony kontynent2');
Query 20261203_210114_00010_q32qm failed: Current transaction is aborted, commands ignored until end of transaction block
```

Nie można, nawet gdy modyfikujemy tą samą tabelę w pojedynczej bazie danych.

## 3

Z powodu mechanizmu autocommit, pierwsze polecenie wykonało się i nie zostało przywrócone pomimo że drugie polecenie (do innej bazy danych) zakończyło się błędem niezgodności typów.

Konsekwencją braku obsługi rozproszonych transakcji jest utrata atomowości i możliwość częściowego zatwierdzenia operacji, jeśli te są wykonywane na tabelach w dwóch różnych bazach danych, niespójność referencyjna między tabelami w 2 różnych bazach, brak izolacji współbieżnych odczytów, oraz konieczność ręcznego wycofywania zmian.

Aby oba polecenia stanowiły atomową całość spełniającą właściwość ACID, potrzebny jest protokół atomowego zatwierdzania rozproszonego, np. protokół dwufazowy 2PC. Zapewnienie takiego mechanizmu w heterogenicznym systemie wielobazowym jest jednak trudne. Różne systemy bazodanowe są niezależnymi bytami zarządzanymi własnymi mechanizmami, stosują odmienne modele współbieżności, identyfikatory transakcji i semantyki błędów (co utrudnia ich ujednolicenie w ramach jednego menadżera transakcji). Dodatkowo wprowadzenie protokołu zatwierdzania powoduje koszt wydajnościowy (konieczność utrzymywania blokad na zmodyfikowanych wierszach przez cały czas trwania komunikacji sieciowej od fazy Prepare do Commit) oraz ryzyko zblokowania systemu w razie awarii koordynatora.

## 5

```
postgres=# \dt tmp_trino*
Did not find any tables named "tmp_trino*".
```

Nie pozostały.

Gdyby równoległe zadania zapisujące wstawiały swoje porcje danych bezpośrednio do tabeli docelowej w osobnych lokalnych transakcjach, doszłoby do utraty atomowości pojedynczego zapytania. W razie awarii jednego zadania pomimo niepowodzenia zapytania część danych zostałaby wstawiona do tabeli, a poprawne ponowienie zadań lub wycofanie ich efektów byłoby bardzo trudne lub wręcz niemożliwe.
