# Gracjan

Inżynieria danych w Pythonie, SQL i AWS, na danych spółek z warszawskiej giełdy.<br>
Studia: rachunkowość i finanse, z programem ACCA.

## [GPW Pulse](https://github.com/gracjan20022002-prog/GPW---pulse)

Codzienny potok danych w chmurze AWS. Kursy trzech spółek z GPW przechodzą przez Kafkę do data lake na Amazon S3, Athena i pandas liczą z nich zmiany cen i ranking, a na końcu skrypt kontrolny sprawdza wynik. Gdy coś się nie zgadza, przychodzi mail.

[![Strona pokazowa GPW Pulse z wymyślonymi danymi](https://raw.githubusercontent.com/gracjan20022002-prog/GPW---pulse/main/grafiki/strona-start.png)](https://gracjan20022002-prog.github.io/GPW---pulse/)

- Ponad 830 sesji na spółkę od sierpnia 2023, bez żadnej brakującej.
- 226 cen porównanych z archiwum GPW, wszystkie zgodne co do grosza.
- Testy uruchamiane automatycznie po każdej zmianie w kodzie.

**[Strona pokazowa](https://gracjan20022002-prog.github.io/GPW---pulse/)** (ceny i spółki wymyślone) · **[Kod i opis projektu](https://github.com/gracjan20022002-prog/GPW---pulse)**

Python · pandas · Apache Kafka · AWS (EC2, S3, Athena) · Parquet · pytest · GitHub Actions

## [Hurtownia danych spółek z GPW](https://github.com/gracjan20022002-prog/sql-scoring-model-project)

Wyniki finansowe i ceny akcji 10 spółek z lat 2022–2025, kwartał po kwartale, w hurtowni danych na SQL Serverze. Dane przechodzą przez warstwy bronze, silver i gold i trafiają do dwóch raportów w Power BI: o wynikach finansowych oraz o cenach i ryzyku.

SQL Server (T-SQL) · Power BI
