---
title: Data Engineering Course - roadmapa i narzedzia
author: Course intro
date: 2026-07-12
---

# Programmer -> Data Engineer

## Roadmapa, sposob pracy i narzedzia

Cel pierwszego spotkania: zobaczyc cala mape, zanim zaczniemy pisac SQL.

<!-- end_slide -->

# Zanim zobaczysz mape

Nie musisz znac tych pojec perfekcyjnie. Masz miec intuicje, zeby slajdy nie byly lista obcych slow.

```text
Production DB = baza aplikacji, np. zamowienia i platnosci
Data lake = tanie miejsce na pliki i surowe dane
Warehouse = miejsce pod szybkie SQL, raporty i analityke
Lakehouse = data lake + tabele + transakcje + SQL
ETL = czyscimy dane przed zaladowaniem
ELT = ladujemy dane najpierw, czyscimy pozniej w warehouse/lakehouse
Bronze = dane blisko zrodla
Silver = dane wyczyszczone
Gold = dane gotowe pod metryke, dashboard albo raport
```

Jesli nie rozumiesz slowa, zatrzymaj slajd i dopisz pytanie.

<!-- end_slide -->

# Po co ten kurs?

Nie uczymy listy narzedzi.

Uczymy sie budowac zaufany przeplyw danych:

- skad dane przychodza,
- co oznacza jeden rekord,
- jak dane sa czyszczone,
- kto ich uzywa,
- jak sprawdzamy, ze wynik jest poprawny,
- co robimy, gdy pipeline padnie.

<!-- end_slide -->

# Nowoczesny Data Engineer

Co robi DE na co dzien:

```text
BUILD    projektuje i buduje pipeline: source -> Bronze -> Silver -> Gold
TRUST    sprawdza ze dane sa kompletne, poprawne i na czas
FIX      debuguje co padlo, szuka pierwotnej przyczyny, naprawia
SHIP     wersjonuje, testuje, dokumentuje jak software engineer
EXPLAIN  tlumniczy analitykowi i biznesowi co w danych i czemu
```

Co musi umiec:

- SQL: CTE, window functions, EXPLAIN, grain, kardynalnosc
- Python: ekstrakcja, walidacja, orchestracja (Airflow DAG)
- model danych: relacje, klucze, typy, NULL semantics
- pisac idempotentne pipeline — run N razy = ten sam wynik
- data quality checks — blad widoczny natychmiast, nie ukryty w raporcie
- git + PR + code review jak software engineer
- czytac logi i debugowac bez paniki o 3 w nocy
- tlumaczyc trade-off: batch vs stream, lake vs warehouse, cost vs latency

<!-- end_slide -->

# Docelowa umiejetnosc

Po kursie umiesz zbudowac, wyslac i wyjasnic produkcyjny pipeline od zera.

**SQL**
- pisac zapytania z JOINami, CTE, funkcjami okienkowymi
- definiowac grain i udowodnic, ze go nie lamiesz
- debugowac duplikaty i NULL-e bez podpowiedzi
- czytac `EXPLAIN` i powiedziec, gdzie jest bottleneck

**Pipeline i architektura**
- zaprojektowac Medallion: Bronze → Silver → Gold z uzasadnieniem
- napisac idempotentny krok ETL (uruchom dwa razy, wynik ten sam)
- dodac data quality check, ktory zatrzyma pipeline przy zlych danych
- zaplanowac zadanie w Airflow (DAG, task, dependency, retry)

**Modelowanie**
- opisac model wymiaru i model faktow (star schema)
- dobrac typ join i uzasadnic decyzje
- przetransformowac surowy flat-file w analytical mart

**Narzedzia**
- pisac kod SQL w SQLite, DuckDB, Postgres (te same wzorce)
- korzystac z dbt: model, test, dokumentacja
- wersjonowac pipeline w git (branch, PR, review)
- czytac logi i naprawic failing task samodzielnie

**Komunikacja i interview**
- wyjasnic swoj pipeline niedevcowi w 2 minuty
- napisac README i runbook dla on-call
- opowiedziec o kompromisie technicznym (np. batch vs stream)
- odpowiedziec na pytanie: "co by sie stalo, gdyby to zadanie padlo o 3 w nocy?"

<!-- end_slide -->

# Najwazniejsza zmiana mindsetu

```text
Backend:
  request -> service -> database -> response

Data Engineering:
  source -> ingestion -> transform -> model -> validate -> serve
```

Backend pyta: czy request dziala teraz?

Data Engineer pyta: czy wynik jest poprawny, powtarzalny i zrozumialy jutro?

<!-- end_slide -->

# Dwie sciezki danych

```text
SCIEZKA 1: batch / transakcje         SCIEZKA 2: stream / eventy

  App / Service                          App / Service
       |                                      |
       | transakcje (INSERT)                  | emituje eventy
       v                                      v
  Production DB (OLTP)               Kafka / PubSub
       |                                      |
       | snapshot / CDC                       | consumer
       |                                      |
       +-----------------+--------------------+
                         |
                         v
                  +--------------+
                  | Bronze (raw) |  <- surowe, niezmienione
                  +--------------+
                         |
                         v
                  +--------------+
                  | Silver       |  <- zwalidowane, oczyszczone
                  +--------------+
                         |
                         v
                  +--------------+
                  | Gold (marts) |  <- agregaty, metryki
                  +--------------+
                    |         |
             Dashboards    ML / Alerts
```

Event = fakt ze cos sie stalo: order_created, payment_failed, page_view.
Obie sciezki laduja do tych samych warstw Medallion.

<!-- end_slide -->

# Wizualnie: trusted data flow

```text
  +------------+   +---------------+   +------------+
  | Source DB  |   | API / Files   |   | Kafka/CDC  |
  +------------+   +---------------+   +------------+
        |                  |                  |
        +------------------+------------------+
                           |
                  [ ingestion / extraction ]
                           |
                           v
             +-----------------------------+
             |  BRONZE             raw     |
             |  surowe, niezmienione dane  |
             |  ladowane z datestamp       |
             +-----------------------------+
                           |
                  [ SQL / dbt transforms ]
                           |
                           v
             +-----------------------------+
             |  SILVER            clean    |
             |  zwalidowane, sklejone      |
             |  bez duplikatow, typowane   |
             +-----------------------------+
                           |
                  [ data quality checks ]
                           |
                           v
             +-----------------------------+
             |  GOLD               mart    |
             |  agregaty gotowe            |
             |  do analizy i raportowania  |
             +-----------------------------+
                     |             |
               Dashboards      ML / Reports
```

Ten slajd jest mapa rozmowy: source, ingestion, Bronze, Silver, Gold, quality i odbiorcy.

<!-- end_slide -->

# Pelniejsza mapa architektury

```text
+--------------------------------------------------------------+
|  SOURCE LAYER                                                |
|  App DB       SaaS API       CSV/JSON       Event stream     |
+--------------------------------------------------------------+
       |            |               |               |
       +------------+---------------+---------------+
                              |
                   [ Airflow: schedules, retry, alert ]
                              |
              +---------------+---------------+
              |                               |
          batch copy                   CDC / streaming
              |                               |
              +---------------+---------------+
                              |
+--------------------------------------------------------------+
|  DATA LAKE / WAREHOUSE                                       |
|                                                              |
|  BRONZE              SILVER               GOLD               |
|  surowe pliki        joins + dedup        metryki, agregaty  |
|  bez transformacji   typy, NULL, schema   gotowe do analizy  |
+--------------------------------------------------------------+
                              |
                   [ dbt tests / Great Expectations ]
                              |
+--------------------------------------------------------------+
|  SERVING LAYER                                               |
|  BI tools    Notebooks    ML models    REST API    Alerts    |
+--------------------------------------------------------------+
```

To jest mapa, ktora trzymamy w glowie przez caly pierwszy miesiac kursu.

<!-- end_slide -->

# Ten sam flow jako model mentalny

Diagram warto umiec przerysowac prosto:

```text
Application
  | writes transactions
  v
Production DB  -- daily snapshots / CDC -->  Data Lake / Bronze

Application
  | emits events
  v
Kafka / PubSub --------------------------->  Data Lake / Bronze

Data Lake / Bronze
  -> Silver / master data
  -> Gold marts / OLAP cubes
  -> Metrics / dashboards / decisions
```

Najwazniejsze: aplikacja tworzy dane, ale metryka powstaje dopiero po przeplywie, czyszczeniu i modelowaniu.

<!-- end_slide -->

# ETL vs ELT

Roznica jest w miejscu transformacji:

```text
ETL:
Extract -> Transform -> Load
dane czyscimy/przeksztalcamy przed zaladowaniem do docelowej warstwy

ELT:
Extract -> Load -> Transform
dane najpierw ladujemy do lake/warehouse, potem transformujemy SQL/dbt/Spark
```

W kursie:

- miesiac 1: rozumiemy roznice i vocabulary,
- miesiac 2: budujemy maly Python ETL,
- miesiac 4: budujemy ELT/dbt i orchestration.

> **Pytanie:** masz API ktore zwraca JSON orders. Dane sa brudne — NULL-e, duplikaty. Kiedy czyscisz: przed czy po zaladowaniu? Co sie stanie jesli wybierzesz zle?

<!-- end_slide -->

# Architektura 1: Data Warehouse

**Jednym zdaniem:** osobny system/baza do analityki — nie baza aplikacji.

Najprosciej:

```text
Production DB  = baza aplikacji: szybkie zapisy pojedynczych zamowien
Data Warehouse = baza analityczna: szybkie SQL po wielu rekordach naraz
```

To nie jest "skupisko baz danych".
To zwykle jeden docelowy system analityczny, do ktorego kopiujemy i porzadkujemy dane z wielu zrodel.

Analogia: biblioteka z katalogiem — wiesz dokladnie gdzie co szukac, ale zanim cos wlozysz, musisz to najpierw opisac i skatalogowac.

```text
Historia:
  lata 90.    Teradata, IBM DB2     on-premise, osobny serwer, ogromne koszty
  2011        Google BigQuery       serverless cloud, pay per query
  2012        Amazon Redshift       cloud + kolumnowy storage, szybkie agregaty
  2014        Snowflake             compute oddzielony od storage, autoscaling
  dzisiaj     Azure Synapse, Databricks SQL, ClickHouse
```

Kiedy: ustrukturyzowane dane, duzo zapytan BI, stabilny schemat, szybkie agregaty.

Ryzyko: drogi na surowe dane, zmiana schematu bolesna, nie nadaje sie na logi i pliki binarne.

<!-- end_slide -->

# Architektura 2: Data Lake

**Jednym zdaniem:** tanie miejsce na pliki — surowe, nieprzetworzone, w kazdym formacie.

Analogia: tani magazyn — wrzucasz wszystko celowo (zebys mogl przetworzyc pozniej), ale bez organizacji nikt nie wie co tam jest.

```text
Historia:
  2010-2015  Hadoop / HDFS     pierwszy lake na commodity hardware, trudny w operacji
  2015+      Amazon S3         object storage zastapil HDFS, tanie i nieograniczone
             Google GCS, Azure Data Lake Storage (ADLS)

Format ewolucja: CSV -> JSON -> Avro -> Parquet (kolumnowy, 10x szybszy, 5x mniejszy)
```

Technologie: S3 + Parquet + Spark (AWS), GCS + BigQuery External, ADLS + Databricks

Kiedy: ogromne wolumeny, surowe dane do ML, logi, historia, tanie przechowywanie.

Ryzyko: bez governance zamienia sie w data swamp — nikt nie wie co jest, kto jest wlascicielem, czy dane sa swieie.

> **Pytanie:** lake ma surowe logi z 3 lat. Jak znajdziesz gdzie jest event `order_created` jesli nikt nie zapisal schematu ani wlasciciela?

<!-- end_slide -->

# Architektura 3: Lakehouse

**Jednym zdaniem:** data lake z gwarancjami SQL — ACID, schemat, time travel na zwyklych plikach Parquet.

Analogia: magazyn, ktory dostaje system polkow, katalog i reguly — nadal tani storage, ale teraz mozna w nim pracowac jak w bibliotece.

```text
Historia:
  Problem: lake byl tani ale bez ACID, bez schematu, bez wersjonowania
  2019  Databricks paper "Lakehouse: A New Generation of Open Platforms"
        koniec debaty lake vs warehouse

Table formats — co dodaja ON TOP OF Parquet:
  Delta Lake  (Databricks, open source)  ACID, time travel, schema evolution
  Apache Iceberg  (Netflix -> open source) hidden partitioning, snapshot isolation
  Apache Hudi  (Uber -> open source)       upserts, incremental pull, CDC
```

Technologie: Databricks + Delta Lake, Snowflake (ewoluuje do lakehouse), Apache Iceberg + Trino/Spark

Kiedy: chcesz taniego storage lake + SQL jak warehouse + dostep dla ML.

Ryzyko: bardziej zlozony setup i operacje niz czysty warehouse.

> **Pytanie:** co daje "time travel" na tabeli Iceberg, czego nie ma w zwyklym katalogu plikow Parquet?

<!-- end_slide -->

# Architektura 4: Batch vs Streaming

**Jednym zdaniem:** batch = przetwarzaj dane paczkami w oknach czasu; streaming = przetwarzaj zdarzenia natychmiast gdy przychodza.

```text
BATCH                                 STREAMING
-----                                 ---------
co wiemy po oknie czasu?              co dzieje sie teraz?
daily/hourly job                      sub-sekunda latency
Airflow + Spark + SQL                 Kafka + Flink / Spark Streaming
latwiejszy debug i replay             trudniejszy debug (kolejnosc, late data)
wiekszosc DE pracy dzisiaj            alerting, fraud detection, real-time ML
```

Dlaczego uczymy batch jako pierwsze: latwiej kontrolowac grain, joiny, walidacje i retry. Streaming dodaje zlozonosc (late data, ordering, exactly-once) — warto znac batch najpierw.

> **Pytanie:** klient chce "real-time dashboard" z revenue. Czy naprawde potrzebuje streaming, czy wystarczy batch co 5 minut? Co zmienia odpowiedz?

<!-- end_slide -->

# Dlaczego produkcyjna baza nie wystarczy?

Production DB jest dla aplikacji:

- szybki zapis jednego zamowienia,
- aktualny stan systemu,
- relacje pod transakcje,
- minimalna duplikacja.

Analytics potrzebuje czego innego:

- historia,
- agregaty,
- stabilne metryki,
- tanie skany wielu rekordow,
- dane z wielu systemow.

<!-- end_slide -->

# Slownik na start

| Pojecie | Najprosciej |
|---|---|
| OLTP | baza aplikacji, szybkie transakcje |
| OLAP | analityka, agregaty, raporty |
| Data lake | tanie miejsce na pliki i surowe dane |
| Warehouse | miejsce do szybkiego SQL/analityki |
| Lakehouse | lake + transakcje + metadata + SQL |
| Medallion | Bronze/Silver/Gold jako warstwy jakosci |

<!-- end_slide -->

# Medallion bez magii

```text
Bronze
  dane blisko zrodla, mozna odtworzyc pipeline

Silver
  dane wyczyszczone, ujednolicone, z jasnym grain

Gold
  dane pod konkretny use case: dashboard, metryka, raport
```

Bronze trzyma surowe dane blisko zrodla — mozesz odtworzyc caly pipeline jesli cos sie zepsuje.
Gold musi miec jasno opisany grain, definicje metryki i zwalidowane dane — odbiorca nie powinien zgadywac co oznacza jeden rekord.

<!-- end_slide -->

# Co to znaczy grain?

Grain = odpowiedz na pytanie:

```text
Co oznacza jeden rekord w tej tabeli?
```

Przyklad:

- `customers`: jeden rekord = jeden klient,
- `orders`: jeden rekord = jedno zamowienie,
- `order_items`: jeden rekord = jedna pozycja zamowienia,
- `daily_sales`: jeden rekord = jeden dzien sprzedazy.

<!-- end_slide -->

# Czego uzywamy na zajeciach?

Minimalny toolchain:

- Git + GitHub/GitLab style PR thinking,
- VS Code,
- terminal Linux albo WSL Ubuntu,
- SQL client,
- SQLite na pierwsze SQL basics,
- DuckDB po fundamentach SQL,
- Python 3.11+,
- pytest,
- Docker,
- dbt,
- Airflow lokalnie,
- Markdown docs.

<!-- end_slide -->

# Dlaczego SQLite teraz, DuckDB potem?

SQLite:

- dobry do absolutnych podstaw SQL,
- zero server setup,
- idealny na maly kontrolowany schema/seed,
- pomaga skupic sie na grain, joinach, agregacji i walidacji.

DuckDB:

- wchodzi po fundamentach,
- szybki lokalny OLAP,
- czyta CSV/Parquet bez serwera,
- pasuje do labow data engineering bez ciezkiej infrastruktury.

Najpierw rozumiemy maly model danych.
Potem bierzemy wieksze pliki i DuckDB.

<!-- end_slide -->

# Czego NIE robi Postgres w tej sciezce?

Postgres nie jest finalnym OLAP celem kursu.

Jest dobry jako:

- baza aplikacyjna,
- system zrodlowy OLTP,
- przyklad snapshot/CDC source,
- kontekst integracji w pozniejszych modulach.

Analityczny lokalny tor: DuckDB + CSV/Parquet.

<!-- end_slide -->

# Jak pracujemy co tydzien?

```text
1. First principles: jaki problem rozwiazujemy?
2. Minimalny przyklad.
3. Live lab.
4. Artefakt w repo.
5. Review checklist.
6. Krotka odpowiedz interview.
```

Kazda lekcja zostawia slad w repo.

<!-- end_slide -->

# Artefakt per lesson

Materialy lekcji maja taki uklad:

```text
lesson_XX/
└── student/
    ├── README.md               <- startuj tutaj, otwierasz jako pierwsze
    ├── teoria.md               <- teoria, wzorce, pytania sprawdzajace
    ├── slides.presenterm.md    <- slajdy z zajec (do obejrzenia po)
    └── lab/
        └── ...                 <- aktywne cwiczenia do utrwalenia
```

Lekcja 00 ma dodatkowo `setup.md` i lab `data_flow_workshop.md`.

Od Lesson 01 dochodzi osobny homework SQL.

> **Check:** przed kazdymi zajecia otwierasz `student/README.md` jako pierwsze.

<!-- end_slide -->

# Miesiac 1

## SQL i modelowanie danych

- Praca z terminalem i Git: lokalne repo, commit, branch, push, PR thinking
- SQL od podstaw do zaawansowanego: grain, JOIN, agregacje, CTE, window functions
- Modelowanie danych: Medallion, Kimball, OBT, data contracts
- Pierwsze artefakty: query z walidacja, grain map, data product brief, PR do review

Cel: umiesz napisac i wyjasnic zapytanie SQL od grain po metryke oraz obronic model danych.

<!-- end_slide -->

# Miesiac 2

## Programowanie i ekosystem analityczny

- Programowanie od podstaw: typy, funkcje, petle, wyjatki, czysty kod
- Python i wizualizacja: pandas, polars, podstawowe wykresy jako narzedzie diagnostyki danych
- Srodowisko developera: Linux, Docker, repozytoria, virtualenv, debugger
- Projekt: maly ETL jako projekt inzynierski — extract, transform, validate, load, testy, CLI

Cel: umiesz napisac ETL jak projekt, nie jednorazowy skrypt. Twoj kod jest czytelny, testowalny i uruchamialny w powtarzalnym srodowisku.

<!-- end_slide -->

# Miesiac 3

## Big Data i chmura

- Przetwarzanie rozproszone: Spark/PySpark foundations, partycje, shuffle, plan wykonania
- Chmura: podstawy GCP/Azure, storage, compute, uprawnienia, koszty
- Platforma danych w stylu lakehouse: Delta/Iceberg, table formats, schemat, time travel
- Projekt: lokalny pipeline skaluje sie do chmury

Cel: rozumiesz jak lokalny ETL staje sie pipeline produkcyjnym na duzych danych.

<!-- end_slide -->

# Miesiac 4

## Produkcyjne systemy danych

- Orkiestracja: Airflow — DAG, task, dependency, retry, alert, idempotency
- Warstwa transformacji i jakosci: dbt modele, testy, dokumentacja, lineage
- Streaming i architektura zdarzeniowa: Kafka basics, consumer/producer, late data, event schema
- Data quality i observability: Great Expectations, alerty, SLA

Cel: twoj pipeline jest zaplanowany, obserwowalny i ma runbook na wypadek bledu o 3 w nocy.

<!-- end_slide -->

# Miesiac 5

## Projekt koncowy i portfolio

- End-to-end system danych zbliżony do produkcyjnego: od zrodla przez transformacje po monitoring
- Infrastruktura jako kod: podstawy IaC, reproducible setup
- Obrona projektu: tłumaczysz decyzje techniczne, trade-offy, co by sie stalo przy N=10x danych
- Przygotowanie portfolio: README, architektura, runbook, mock interview

```text
source -> Bronze -> Silver -> Gold -> dbt -> Airflow -> monitoring -> README
```

Cel: masz projekt ktory mozesz pokazac na rozmowie i bronic kazdej decyzji.

<!-- end_slide -->

# Czego nie robimy na start?

Nie wchodzimy gleboko w:

- Spark internals,
- administracje Kafka,
- Terraform,
- Unity Catalog,
- pelny Iceberg lab,
- Data Vault jako osobny blok.

Te tematy maja sens dopiero, gdy rozumiemy data flow, grain i reliable batch.

<!-- end_slide -->

# Dzisiaj ma zostac w glowie

```text
Data Engineer nie buduje tylko tabel.

Buduje przeplyw danych, ktoremu mozna zaufac.
```

Jesli nie wiesz, co oznacza jeden rekord, nie wiesz jeszcze, co liczysz.

<!-- end_slide -->

# Mini-zadanie przed zamknieciem laptopa

Narysuj diagram data flow w Excalidraw:

```text
https://excalidraw.com
```

Na diagramie umies wszystkie etapy:

```text
Application  ->  Production DB  ->  Bronze  ->  Silver  ->  Gold  ->  Metrics
```

Dla kazdego etapu dodaj notke:

- kto zapisuje dane,
- kto czyta dane,
- co moze pojsc zle,
- jak sprawdzisz poprawnosc.

Wpisz odpowiedzi w `student/lab/data_flow_workshop.md`. Jesli robisz diagram w Excalidraw, dodaj link albo screenshot obok odpowiedzi.